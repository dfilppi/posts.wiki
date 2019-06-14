## Introduction
Cloudify and ONAP have a long history and a relationship that continues.  Cloudify is a founding member of ONAP and continues contributions on several fronts.  This post describes the current uses and integrations of Cloudify in ONAP.

## DCAE 
The [DCAE](https://wiki.onap.org/display/DW/Data+Collection+Analytics+and+Events+Project) project concerns itself with service metrics and event collection, and analytics.  Cloudify serves both to orchestrate DCAE platform components, as well as per service components to support instrumentation and analytics.  
DCAE platform bootstrap is performed by Cloudify (Docker container), after itself being bootstrap by Helm.  The Cloudify manager starts platform components such as [Holmes](https://wiki.onap.org/pages/viewpage.action?pageId=5734499) and [TCA](https://wiki.onap.org/display/DW/TCA+application)(analytics), [VES](https://docs.onap.org/en/casablanca/submodules/dcaegen2.git/docs/sections/services/ves-http/)(metrics streaming), [SNMP trap collection](https://docs.onap.org/en/casablanca/submodules/dcaegen2.git/docs/sections/services/snmptrap/), and [others](https://onap.readthedocs.io/en/latest/submodules/dcaegen2.git/docs/sections/architecture.html).
<< DIAGRAM >>
DCAE service level orchestration is also provided by Cloudify.  Data collection must be initiated by the DCAE on demand from [CLAMP](https://wiki.onap.org/display/DW/CLAMP+Project)(closed loop automation), or the DCAE's deployment API.  

## SO

## OOM

## ??