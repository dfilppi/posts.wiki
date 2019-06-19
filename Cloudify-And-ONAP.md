## Introduction
Cloudify and ONAP have a long history and a relationship that continues.  Cloudify is a founding member of ONAP and continues contributions on several fronts.  This post describes the current uses and integrations of Cloudify in ONAP.

## DCAE - Data Collection, Analytics, and Events
The [DCAE](https://wiki.onap.org/display/DW/Data+Collection+Analytics+and+Events+Project) project concerns itself with service metrics and event collection, and analytics.  Platform components of DCAE, including the Cloudify Manager, are deployed via Helm as defined in the OOM project in the [dcaegen2](https://gerrit.onap.org/r/gitweb?p=oom.git;a=tree;f=kubernetes/dcaegen2;hb=HEAD) chart.  For more details see the [documentation](https://onap.readthedocs.io/en/dublin/submodules/dcaegen2.git/docs/sections/installation_oom.html).
<p align="center">
<img src="https://github.com/dfilppi/posts/blob/master/images/onap-cloudify/dcae2.png">
</p>
DCAE service level orchestration is provided by Cloudify, which manages the full data collection and eventing infrastructure lifecycle.  Data collection must be initiated by the DCAE on demand from [CLAMP](https://wiki.onap.org/display/DW/CLAMP+Project)(closed loop automation), or DCAE's deployment API on a per service basis.  Required Cloudify blueprints are parameterized by JSON inputs during SDC model definition, and deployed via Cloudify to initiate data collection, analytics and events as specified.  Services include [Holmes](https://wiki.onap.org/pages/viewpage.action?pageId=5734499), [TCA](https://wiki.onap.org/display/DW/TCA+application)(analytics), [VES](https://docs.onap.org/en/casablanca/submodules/dcaegen2.git/docs/sections/services/ves-http/)(metrics streaming), [SNMP trap collection](https://docs.onap.org/en/casablanca/submodules/dcaegen2.git/docs/sections/services/snmptrap/) and [others](https://onap.readthedocs.io/en/latest/submodules/dcaegen2.git/docs/sections/architecture.html).

## SO - Service Orchestration
The [SO](https://wiki.onap.org/pages/viewpage.action?pageId=4719246) project concerns itself with top level orchestration of network services in ONAP.  The SO conceptually breaks down network functions into "VDUs" (VNF deployment units).  The VDU concept was invented to permit individual VNFs to span multiple compute instances.  Initially the only downstream orchestrator for VDUs was Openstack [HEAT](https://wiki.openstack.org/wiki/Heat).  To enable for more flexibility, the concept of a VDU plugin was introduced with Cloudify being an implementation (along with HEAT).  This enables the greater flexibility of TOSCA and Cloudify plugins, far beyond Openstack, to be brought to bear on the infrastructure orchestration domain.  While most of the code for this integration has been part of recent releases, work continues to finalize the integration in the near future.

<p align="center">
<img src="https://github.com/dfilppi/posts/blob/master/images/onap-cloudify/so-cloudify.png">
</p>
Also, recent contributions to the SO to introduce an ETSI VNFM adapter will provide another avenue for Cloudify to plug into ONAP via it's own ETSI native API integration (coming later this year) as a VNFM (both vendor specific and generic).

## CCSDK
The [CCSDK](https://wiki.onap.org/display/DW/Common+Controller+SDK+Project+Proposal) project holds shared libraries and artifacts that are used across ONAP.  Cloudify has a couple of utilities available in CCSDK: the platform base installation, the [DMaaP](https://wiki.onap.org/pages/viewpage.action?pageId=3247130) Cloudify plugin, and the [Helm](https://github.com/helm/helm) Cloudify plugin.
### Platform base installation
The platform base installation starts a VM in Openstack and installs a Cloudify manager on it.  The new manager in turn starts three VMs running [Consul](https://www.consul.io/) in high availability mode.  This served as the part of the DCAE platform install through the Casablanca release.

### DMaaP plugin
The [DMaaP Cloudify plugin](https://gerrit.onap.org/r/gitweb?p=ccsdk/platform/plugins.git;a=blob;f=dmaap/dmaap.yaml;h=36a32e51a48d75c4d40b0c4922dfba096c8d5a13;hb=refs/heads/master) is a Cloudify plugin that defines TOSCA types and relationships that automate the interoperation with DMaaP subsystem.  For example, lifecycle management of DMaaP message router topics and feeds, connection to existing topics and feeds, establish feed bridges, etc.  

### Helm plugin
The [Helm plugin](https://gerrit.onap.org/r/gitweb?p=ccsdk/platform/plugins.git;a=tree;f=helm;h=945eb3159f61071a348791b1f00d1cf4c3c97e7d;hb=refs/heads/dublin). The helm plugin was intended to support deployment scenario of stand-alone application similar to capability offered under OOM.  With this plugin integration, any charts packaged under ONAP OOM can be deployed through DCAE platform in ONAP. This provides an opportunity for operators  to use a single orchestration through Cloudify for deploying both Helm and TOSCA work flows if required. 

<hr/>
<h3> References </h3>
<ul>
<li><b>DCAE project</b> - [https://wiki.onap.org/display/DW/Data+Collection+Analytics+and+Events+Project](https://wiki.onap.org/display/DW/Data+Collection+Analytics+and+Events+Project)
<li><b>CLAMP project</b> - [https://wiki.onap.org/display/DW/CLAMP+Project](https://wiki.onap.org/display/DW/CLAMP+Project)
<li><b>SO project</b> - [https://wiki.onap.org/pages/viewpage.action?pageId=4719246](https://wiki.onap.org/pages/viewpage.action?pageId=4719246)
<li><b>CCSDK project</b> - [https://wiki.onap.org/display/DW/Common+Controller+SDK+Project+Proposal](https://wiki.onap.org/display/DW/Common+Controller+SDK+Project+Proposal)
</ul>