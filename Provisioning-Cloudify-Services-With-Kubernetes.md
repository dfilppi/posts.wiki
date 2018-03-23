This post is a continuation of my previous [post](https://cloudify.co/2018/03/07/kubernetes-from-the-inside-out/) about integrating Cloudify via the Kubernetes service broker extension. That post laid out a plan to essentially proxy Cloudify blueprints from Kubernetes using the service brokerage mechanism.  Some progress has been made since that time, and while not a complete implementation, the fundamental tasks of service catalog listing and service provisioning are working and worth a look.  I'll summarize the progress first, and dig into the details later for those interested.

## System Configuration And Operation

The first step in any service broker implementation is to provide the ability to list services (and plans) via REST API per the [Open Service Broker API Spec](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md).  This request to list services returns data from a configured Cloudify server.  I used Cloudify 4.2 for this effort.  In order to provide reasonable performance I do not proxy directly to Cloudify REST API calls, but instead access a small local database.  Details later.  In any case, when Kubernetes comes calling looking for a list of services, the contents of this local database are returned.  

<image depicting list flow>

On the Kubernetes side, the first step is the creation of a service broker resource.  The one I made looks like this:

```yaml
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ClusterServiceBroker
metadata:
  name: cloudify-broker
spec:
  url: http://192.168.33.10:5000
```

This associates the URL of my rest API with a service broker called `cloudify-broker`.  In Kubernetes, running `kubectl create -f broker.yaml` is sufficient to hook up the broker.  I can see what K8S thinks of it by running `kubectl get clusterservicebrokers cloudify-broker -o yaml`.  The output looks like this:

```yaml
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ClusterServiceBroker
metadata:
  creationTimestamp: 2018-03-22T14:48:22Z
  finalizers:
  - kubernetes-incubator/service-catalog
  generation: 1
  name: cloudify-broker
  resourceVersion: "1609"
  selfLink: /apis/servicecatalog.k8s.io/v1beta1/clusterservicebrokers/cloudify-broker
  uid: 11ae3bc6-2de0-11e8-936d-2ea0451a3d4c
spec:
  relistBehavior: Duration
  relistDuration: 15m0s
  relistRequests: 0
  url: http://192.168.33.10:5000
status:
  conditions:
  - lastTransitionTime: 2018-03-22T21:54:21Z
    message: Successfully fetched catalog entries from broker.
    reason: FetchedCatalog
    status: "True"
    type: Ready
  lastCatalogRetrievalTime: 2018-03-22T21:54:21Z
  reconciledGeneration: 1
```

Now Kubernetes has the list of blueprints on my targeted server.  I can see what's available on Kubernetes by running `kubectl get clusterserviceclasses -o=custom-columns=NAME:.metadata.name,EXTERNAL\ NAME:.spec.externalName` and I get:

```yaml
NAME      EXTERNAL NAME
1         drupal
2         mariadb
3         nodecellar
```

I use simple integers for service ids because it makes less of a mess for this exercise, and in my little broker, even the lowly integer will be unique without resorting to UUIDs.  Now that I have my list of services, I'd like to provision one.   If you recall, one of the concepts in the broker API is one of 'plans'.  Plans represent fixed configurations of services, or perhaps classes of services.  I ignore plans for now and just provide a default one.

To trigger a service provisioning on K8S, a service resource is created.  I described mine in a file with these contents:

```yaml
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ServiceInstance
metadata:
  name: nodecellar-instance
  namespace: test-ns
spec:
  clusterServiceClassExternalName: nodecellar
  clusterServicePlanExternalName: default
```
This file indicates I want a service instance called `nodecellar-instance` that is based on the `nodecellar` service from the catalog listing.  Note that even not depicted here, it is possible have a section that describes parameters to pass to the blueprint on the Cloudify side.  To provision the service, you just run `kubectl create -f nodecellar.yaml`, and Kubernetes instructs the service broker to create the instance.  This results in the broker activating the Cloudify REST API and calling `create deployment` and `start execution`.  This is an asynchronous call, and the broker returns a success indicator that the process of service creation has started.  Then K8S polls a REST endpoint periodically until the broker indicates success or failure.  Since the Cloudify server has no way to distinguish separate service instances (deployments in Cloudfy-speak), the broker creates a deployment name that is a UUID, and associates it with the execution and blueprint in it's local database.  On the Cloudify side, it looks like this:

<img src="https://github.com/dfilppi/posts/blob/master/images/servicebroker2/deployment.png" width="720px" align="center"/>

Note the UUID deployment name.  While this is coming up, K8S is pinging the broker to check if it's done.  When it's running, we can fetch the status of the instance with `kubectl get serviceinstances -n test-ns nodecellar-instance -o yaml`, yielding:

```yaml
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ServiceInstance
metadata:
  creationTimestamp: 2018-03-22T22:36:18Z
  finalizers:
  - kubernetes-incubator/service-catalog
  generation: 1
  name: nodecellar-instance12
  namespace: test-ns
  resourceVersion: "1707"
  selfLink: /apis/servicecatalog.k8s.io/v1beta1/namespaces/test-ns/serviceinstances/nodecellar-instance12
  uid: 6febf2ce-2e21-11e8-936d-2ea0451a3d4c
spec:
  clusterServiceClassExternalName: nodecellar
  clusterServiceClassRef:
    name: "3"
  clusterServicePlanExternalName: default
  clusterServicePlanRef:
    name: "3"
  externalID: 5c9ee825-bee8-4fd0-93b1-b6dfecf6dfee
  updateRequests: 0
status:
  asyncOpInProgress: false
  conditions:
  - lastTransitionTime: 2018-03-22T22:40:46Z
    message: The instance was provisioned successfully
    reason: ProvisionedSuccessfully
    status: "True"
    type: Ready
  deprovisionStatus: Required
  externalProperties:
    clusterServicePlanExternalID: "3"
    clusterServicePlanExternalName: default
  orphanMitigationInProgress: false
  reconciledGeneration: 1
```
At this point the service is up and running in Cloudify.  I haven't gotten to _binding_ yet, so I can't really interact with it, but that is left for another day.

## Some Details

### Architecture

Even though this is not intended for production, I wanted reasonable performance.  That means not having the K8S service broker REST API coupled to the service broker to Cloudify REST calls.  Also recall that service/blueprint metadata in Cloudify does not match up with what a service broker must provide.  This means I need another data store that contains information from Cloudify, plus information that the service broker needs.  I opted for [Sqlite](https://www.sqlite.org/index.html) via the [SQL Alchemy](https://www.sqlalchemy.org/) library.  Another basic requirement is to provide a REST API to K8S, and so I used [Flask](http://flask.pocoo.org/).  To decouple Cloudify from K8S, I spawn a background thread that syncs Cloudify with my local database, and serve read requests from the Sqlite database.

<img src="https://github.com/dfilppi/posts/blob/master/images/servicebroker2/broker-arch.png" width="480px" align="center"/>

There are 3 source files
* `db.py` - A class that represents the database
* `cfysync.py` - The thread that sync a Cloudify server with the database
* `sbroker.py` - The REST server and main driver

### REST Server

At this point, the REST server only implements 3 REST endpoints
* `/v2/catalog` - GET delivers the service catalog to K8S
  * This path is called when the service broker resource is created.  The URL is also called periodically by the broker controller to get updates, or recover from broker communication failures.
* `/v2/service_instances/<instance_id>` - PUT requests an instance creation
  * This path is called when a service instance resource is created in Kubernetes.  The resource config uses the service name from the results of the `/v2/catalog` call.
* `/v2/service_instances/<instance_id>/last_operation` - GET is how K8S checks instance status
  * This path is called by Kubernetes while waiting for the completion of service provisioning.  Note that this is an optional operational mode for service brokers.  The service creation call receives a URL parameter that indicates whether the broker controller supports asynchronous operation.  The `cloudify-broker` mandates this parameter and will return the specified error code `422` if async isn't supported.

There is a bit of a dance between the Cloudify sync thread and the polling of Kubernetes.  The sync thread examines all executions running on Cloudify and updates their status (e.g. `started`, `terminated`, `failed` etc..), while the polling thread from K8S runs queries on the database and returns the results.  Visually:

<sequence diagram of provision>

### Operation

If you want to attempt setting this up yourself, you can grab the latest code on Github: https://github.com/dfilppi/service-broker


