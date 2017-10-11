The ONAP (Open Network Automation Platform) represents the merger of the Open-O and Open-ECOMP projects with the goal of enabling the creation and management of NFV services.  The unified architecture decomposes platform services into several projects, including the Service Orchestrator (SO) which is responsible for the highest level of orchestration to deliver services.

## Declarative Or Imperative

Software IS automation by definition.  So when considering a high level automation task like orchestration, the natural inclination is to approach it as a traditional software engineering task.  Since the early days of operations automation, scripting has been the workhorse.  This approach, writing a sequence of instructions tailored to an automation objective, is the *imperative* approach.

The *declarative*, or model-driven approach to automation does not do away with imperative programming, but rather seeks to make explicit the underlying objective of the programming in the form of a model.  By expressing the end goal of the automation as a model, the objective of the automation becomes far more comprehensible than reverse engineering code.  Another essential ingredient of the declarative approach is an orchestrator.  The orchestrator interprets models, and automates the execution of imperative code sequences based on the model structure.  The orchestrator can be focused on a particular model and automation target, for example Openstack [HOT/HEAT](https://wiki.openstack.org/wiki/Heat), or it can be very generic and extensible both in terms of model and target automation platform, for example [TOSCA/ARIA](http://ariatosca.incubator.apache.org/).

## TOSCA Modeling

[Topology and Orchestration Specification for Cloud Applications](http://docs.oasis-open.org/tosca/TOSCA-Simple-Profile-YAML/v1.0/os/TOSCA-Simple-Profile-YAML-v1.0-os.html) (TOSCA) is focused on defining highly generic models who's geometry can be interpreted by a TOSCA Orchestrator to perform orchestration tasks.  The geometry of a TOSCA model depicts the desired initial state of a desired application topology.  The "Cloud" in the specification title, the modeling language is far more generalized, and can model any application architecture, virtual or otherwise.

TOSCA takes an object oriented approach to modeling, including concepts such as types, interfaces, and inheritance.  As in object oriented programming, inheritance is useful for describing 'kind-of' relationships between types.  A type can have static, modeling-time, properties as well as dynamic run-time properties (known as attributes).  Types can also implement interfaces, which describe a set of operations.  Operations can be implemented by imperative user code.  TOSCA provides simple base types from which user defined types can be derived.  A simple example of a type definition:

```yaml
my.server.type:
  derived_from: tosca.nodes.Compute
  properties:
    config_parm1:
      type: string
    config_parm2:
      type: integer
  attributes:
    runtime_prop1:
      type: string
  interfaces:
    Standard:
      create: scripts/create-instance.sh
      configure: scripts/configure-configure-instance.sh
      start: scripts/start.sh
```
