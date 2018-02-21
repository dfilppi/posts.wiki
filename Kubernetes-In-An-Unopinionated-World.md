Outline:
* Intro: first of a series of explorations into integrating Kubernetes with external systems.
* Containers why: Why does Google love containers.  Slice of OS rather than virtual OS; another refinement of time slicing
* Containers at scale: the need for orchestration.  Enter Kubernetes
* Kubernetes "extension points" (provider, even scheduler, service broker, external apis )
* Review of Cloudify provider.
* Service broker project.

------------------------
Kubernetes is famously known for having an opinionated architecture; most notably container orientation, networking idioms, and declarative orchestration.  As Kubernetes development has progressed, an increasing number of features have been added to accommodate and integrate with the very unopinionated (or at least diversely opioniated) world that surrounds it. 