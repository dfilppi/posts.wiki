## Introduction [WHAT IS MEANT BY DECLARATIVE AND WHY IS IT IMPORTANT]
Orchestration can be viewed as part of an automation continuum.  Of course, all software is automation.  That's the essence of it.  Long after switch based programming was replaced by assemblers, then compilers and interpreters, the actual management of those applications remained, and to a large degree remains, manual.  The endpoint of orchestration is the endpoint of automation, fully autonomous systems.  This article asserts that the path forward leads inexorably through declarative systems, and intelligent actors.

## History/Complex Systems Design and Management
Human progress in data processing is built on towering stacks of abstractions.  From the earliest languages

## Declarative Programming
Declarative programming provides yet another layer of abstraction where the initial state of a system is specified, and the implementation is not.  By "implementation", traditional procedural/imperative logic is meant.  This is hardly remarkable in computing, after all any function you might call in a programming language implies an action (add 2 numbers, for example), without specifying the implementation (which ultimately is done by applying voltages to logic circuits).  You won't find "if" statements or loops in declarative languages, since those are imperative in nature.  The typically presented examples of declarative programming such as SQL, HTML, even Kubernetes, have a domain limitation.  In other words, they aren't general purpose programming languages; they are targeted at a particular problem domain such as relational databases, user interfaces, or the Kubernetes platform.  Without such limitations/assumptions, the declarative language would lose it's power.  It's an old lesson from the industrial revolution: constraining a problem space to a limited set up components enables unheard of levels of productivity and then affluence.  The key lesson is parts standardization, which in the software era can be finely tailored to each use case.

>
> The enemy of art is the absence of limitations - Orson Welles
>

So why is that important?  Declarative languages can bridge the gap between programmers and non-programmers, which can make system design more accessible and understandable.  The "declaration" (sometimes called model or intent) of the designer is interpreted by an imperative engine specific to the problem domain.  In the case of SQL, a query planner evaluates SQL and produces a database specific set of commands.  In the case HTML, the browser engine produces a series of drawing commands.  Likewise, Kubernetes resource descriptors are interpreted by controllers (e.g. the scheduler) to perform complex operations in the Kubernetes environment.

Declarative languages shine in organizations where a "designer" role, tied to a platform with a limited number of options, are paired.  The declarative vocabulary of the target environment can be tailored for the particular technology stack and business case.  In these kinds of environments, the palette of options can be constrained, and the repetitive work of service orchestration can be automated.  A concrete use case is telecom service provider, which has a defined technology stack, and must perform service onboarding on a regular basis.  So how is this symbolic vocabulary defined?

## TOSCA As A Declarative Meta Language
TOSCA<sup><a href="#fn2" id="ref2">2</a></sup> is an OASIS project that aspires to "enhance the portability and operation of applications".  TOSCA defines a "blueprint" resource that describes a topology in the application orchestration domain.  The blueprint is the container for a model that describes the application to be orchestrated.  The model is supplied to an "orchestrator", which is not defined by TOSCA.  The blueprint itself specifies the orchestrated elements and their relationships using an extensible language that is object oriented in nature.  This language is far more general purpose than application modeling.

A blueprint/model in TOSCA represents application elements (aka nodes) as "types", although the correct way to think of TOSCA types is as "classes" from the object oriented programming world.  Types have properties and methods/operations.  The methods are callbacks that the orchestrator calls via "workflows".  You could think of operations as serving the same need as Javascript in a web page.  Operations are grouped into "interfaces".  Workflows typically look for nodes that implement interfaces that they are aware of, and call the related operations in an order dependent on the workflow purpose.  For example, the "install" workflow in Cloudify looks for the "cloudify.interfaces.lifecycle" interface on node instances and calls methods 

## Conclusion

<hr>
<sup id="fn2">2. <a href="https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=tosca">OASIS TOSCA</a><a href="#ref2" title="Jump back to footnote 2 in the text.">↵</a></sup>