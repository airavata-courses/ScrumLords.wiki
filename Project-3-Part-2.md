# Final Report

### Final Problem Statement

Up until assignment 2, our weather application lacked a service mesh layer on top of the Kubernetes architecture. While GCP provides a wealth of benefits for the organizations and teams (us included) that use them, there’s no denying that adopting the cloud can put strains on DevOps teams. Us developers must use microservices to architect for portability, meanwhile operators are managing extremely large hybrid and multi-cloud deployments. We figured Istio would let us connect, secure, control, and observe these services. 

At an abstract level, Istio would help us reduce the complexity of these deployments, and ease the strain on our development team. It is a completely open source _service mesh_ that layers transparently onto existing distributed applications. We'd say that it is also a platform, including APIs that let it integrate into any logging platform, or telemetry or policy system. Istio’s diverse feature set would let us successfully, and efficiently, run a distributed microservice architecture, and provides a uniform way to secure, connect, and monitor our microservices. *And it is what was promised and more!*

As denoted in our Project 3 Part 1, we planned on integrating an Istio service mesh into our current system architecture and add features such as service authorization, security, canary deployment, better monitoring and improved metrics observability.