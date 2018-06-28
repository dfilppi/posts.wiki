This is the third post in a series about exploring the integration of Cloudify with Kubernetes via the [Service Catalog](https://kubernetes.io/docs/concepts/extend-kubernetes/service-catalog/) feature.  The [first post](https://cloudify.co/2018/03/07/kubernetes-from-the-inside-out/) explored the foundational concepts and set the stage for a [project](https://github.com/dfilppi/service-broker) to develop a service broker for Cloudify.  The [second post](https://cloudify.co/2018/04/17/provisioning-cloudify-services-with-kubernetes/) described the architecture of the project, and provided a basic capability to list and provision services from and to a Cloudify server.  The last major missing feature in the project was service binding.  Service binding is the process of providing connection information for services that require it, which most do.  Starting and connecting to a database service is a common example.  This post describes the details of service binding and the implementation of it in the service broker project.

### Service Binding Concepts
<img src="https://github.com/dfilppi/posts/blob/master/images/servicebroker3/bindingflow.png" width="512px" align="center"/>

Well that seems simple enough.  Create a resource file in Kubernetes and it gets sent to the service broker.  The service broker get's the credentials for the underlying service and returns them.  After that, the binding requester on Kubernetes can use the credentials to connect.  Note that the binding doesn't actually create a connection, it just returns whatever information is necessary (e.g. credentials, a connection URL, etc...) back to Kubernetes.  That binding request can be quite simple:

```yaml
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ServiceBinding
metadata:
  name: maria-binding
  namespace: test-ns
spec:
  instanceRef:
    name: mariadb-instance
  secretName: mariadb-credentials
```

The section of interest here is the `spec