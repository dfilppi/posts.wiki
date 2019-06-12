## Introduction [WHAT IS MEANT BY DECLARATIVE AND WHY IS IT IMPORTANT]
Orchestration can be viewed as part of an automation continuum.  Of course, all software is automation.  That's the essence of it.  Long after switch based programming was replaced by assemblers, then compilers and interpreters, the actual management of those applications remained, and to a large degree remains, manual.  The endpoint of orchestration is the endpoint of automation, fully autonomous systems.  This article asserts that the path forward leads inexorably through declarative systems, and intelligent actors.

## History/Complex Systems Design and Management
Human progress in data processing is built on towering stacks of abstractions.  From the earliest languages

## Declarative Programming
Declarative programming provides yet another layer of abstraction where the initial state of a system is specified, and the implementation is not.  By "implementation", traditional procedural/imperative logic is meant.  This is hardly remarkable in computing, after all any function you might call in a programming languages implies an action (add 2 numbers, for example), without specifying the implementation (which ultimately is done by applying voltages to logic circuits).  The typically presented examples of declarative programming such as SQL, HTML, even Kubernetes, have a domain limitation.  In other words, they aren't general purpose programming languages; they are targeted at a particular problem domain such as relational databases.  Without such limitations/assumptions, the declarative language would lose it's power.  Domain specific languages seek to exploit such assumptions, but are not necessarily declarative and usually provide program logic statements.

So why is that important?  Declarative languages can bridge the gap between programmers and non-programmers, which can make system design more accessible and understandable.  The "declaration" (sometimes called model or intent) of the designer is interpreted by an imperative engine specific to the problem domain.  In the case of SQL, a query planner evaluates SQL an produces a database specific set of commands.  In the case HTML, the browser engine produces a series of drawing commands.  Likewise, Kubernetes resource descriptors are interpreted by controllers (e.g. the scheduler) to perform complex operations in the Kubernetes environment.  

## TOSCA As A Declarative Meta Language
TOSCA<sup><a href="#fn2" id="ref2">2</a></sup>
## Conclusion

<hr>
<sup id="fn2">2. <a href="https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=tosca">OASIS TOSCA</a><a href="#ref2" title="Jump back to footnote 2 in the text.">↵</a></sup>