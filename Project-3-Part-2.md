# Report

### Final Problem Statement

Up until assignment 2, our weather application lacked a service mesh layer on top of the Kubernetes architecture. While GCP provides a wealth of benefits for the organizations and teams (us included) that use them, there’s no denying that adopting the cloud can put strains on DevOps teams. Us developers must use microservices to architect for portability, meanwhile operators are managing extremely large hybrid and multi-cloud deployments. We figured Istio would let us connect, secure, control, and observe these services. 

At an abstract level, Istio would help us reduce the complexity of these deployments, and ease the strain on our development team. It is a completely open source *service mesh* that layers transparently onto existing distributed applications. We'd say that it is also like a platform, including APIs that let it integrate into any logging platform, or telemetry or policy system. Istio’s diverse feature set would let us successfully, and efficiently, run a distributed microservice architecture, and provides a uniform way to secure, connect, and monitor our microservices. *And it is what was promised and more!*

As denoted in our Project 3 Part 1, we planned on integrating an Istio service mesh into our current system architecture and add features such as service authorization, security, canary deployment, better monitoring and improved metrics observability. We also aimed at comparing the results of what we could complete in the timeframe with GCP's own internal service mesh (eg. Anthos) that helps us provision TLS certificates (for instance) and provide better logging/monitoring on StackDriver. To throw a cherry on top, we planned to monitor error logs in each service by sending a notification to a dedicated slack channel with the error trace log using *Sentry*.

### Changes to Initial Problem Statement

As it turns out, we were able to add most features that we targeted to add to our architecture, except a few, thanks to Istio 1.5 still being in beta version for GKE nodes. 

Canary deployments for instance, sounded much better on paper and pragmatic. But due to some limitations and/or lack of support, we went with the traditional rollout deployments, and added horizontal pod autoscaling instead. This seemed like the correct way to handle the problem since canary deployments would require a significant user-base for our weather prediction system to test upon.

Using Istio, although we did inject each deployment with its own sidecar, they lacked a certain level of standard security. So we manually added mTLS certificates to take care of security handshakes on the NodePorts. On the other side, we used cert-manager with LetsEncrypt staging (and production) servers to provision HTTPs certificates to handle the same issue. Then we compared the results below.

We also configured Sentry into all the services and tested the notification to slack channel feature. However, since it's 21 day demo expired, we decided to keep that feature in the code but not in practice for monetary reasons.

### Problem Statement Development
#### Links to Github issues:

 - [Slack channel for reporting error logs](https://github.com/airavata-courses/ScrumLords/issues/147)
 - [Provision production server for lets-encrypt](https://github.com/airavata-courses/ScrumLords/issues/150)
 - [Add TLS certificates using cert-manager](https://github.com/airavata-courses/ScrumLords/issues/148)
 - [Add sentry to all services](https://github.com/airavata-courses/ScrumLords/issues/146)
 - [Investigate stackdriver logs](https://github.com/airavata-courses/ScrumLords/issues/151)
 - [Provision staging server for lets-encrypt](https://github.com/airavata-courses/ScrumLords/issues/149)


### Team Member Contributions

#### Bobby Rathore

 - Add horizontal pod autoscaling to all services.
 - Add automatic node scaling for GKE worker nodes.
 - Integrate all microservices with Sentry monitoring tool.
 - Add stackdriver monitoring to kubernetes cluster.
 - Implement Anthos security mesh (internal GCP) to compare results with Istio's.
 - Provision TLS certificates for all services using cert-manager.
 - Register the certificates on Lets-Encrypt staging and production servers for individual service authorization (HTTPs).
 - Debugging and tracing deployment failures on Istio sidecars.

#### Dhruv Yadwadkar

 - Contribution #1
 - Contribution #2

#### Yash Jain

 - Contribution #1
 - Contribution #2