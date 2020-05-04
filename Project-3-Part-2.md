# Final Report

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

### Methodology

As part of our previous milestone, we carried out pretty extensive load testing, using JMeter, to understand the breaking point of our system (results in Project 2 wiki). However, we lacked the traffic management and monitoring tools to understand which service was the bottleneck. This lack of specific breaking point can be a real problem in distributed system architectures since every service has its own individual capacity to handle users. With proper monitoring tools, we can understand specific breaking points and then can work on improving these breaking points. 

Furthermore, we lacked an observability tool to visualize our system architecture. In a distributed system, since we usually use a lot of microservices, our own as well as 3rd party, it is important to be able to see the entire graph of our system in a simple visualization. This enables teams to think about the architecture in a visual manner. Moreover, it is also important to see this visualization in real-time as traffic goes through our system. This feature is something that was lacking in our architecture and we wanted to implement it.

The lack of such tools led us to implement a Service Mesh on top of our system since a service mesh provides more control and monitoring of individual services and pods.


### Implementation
**Initial Setup**

1. Install Istio. There are two main ways to install Istio. We first install using Helm charts and work with it. But, it leads to some issues with Grafana and Kiali due to version incompatibility problems. Hence, we remove that and use istioctl cmd tool to install Istio into our project.

**Service Mesh Integration**

1. Enable Sidecar injection into our system and inject a sidecar (envoy proxy) into every microservice pod. There are two main ways to do it: manual and automatic. We choose to use automatic sidecar injection because we didn’t need any custom sidecar configuration for the system and the default configuration is good enough.
2. Create a Gateway for the system using the istio-gateway.yaml file. We open up the gateway to all hosts. This gateway creates the istio-ingress gateway of our system and is of type LoadBalancer.
3. Create virtual services for all our microservices using istio-virtualservice.yaml and connect every virtual service to the gateway.


**Integrating Observability Tools**

1. Enable grafana using helm charts.
2. Issue: grafana works on localhost but not on publicIP.
3. Change grafana from ClusterIP to NodePort. Issue still not fixed
4. Create telemetry gateway, virtual service and destinationrule.
5. Create grafana gateway, virtualservice, and destinationrule.
6. Change grafana from NodePort to ClusterIP again.
7. Remove telemetry gateway, virtualservice, and destinationrule.
8. Grafana enabled on public IP.
9. Enable Kiali using helm charts.
10. Issue: Kiali works on localhost but not on public IP.
11. Change kiali from ClusterIP to NodePort.
12. Create kiali gateway, virtual service and destination rule.
13. Change Kiali from NodePort to LoadBalancer
14. Remove kiali custom gateway, virtualservice and destinationrule.
15. Kiali works on its own publicIP.
16. Issue: Kiali service mesh architecture graph faulty.
17. Change kiali from loadbalancer to clusterIP.
18. Issue: Can't access app through istio-ingressgateway public IP.
19. Remove helm installation of Istio completely and install using istioctl.
20. Add firewall rules to GCP for Istio
21. Fixes the issue in point 18. And we are able to access the app using the public IP of the istio-ingress gateway.
22. We create the gateway and virtual services again.

### Evaluation

### Conclusions and Outcomes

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

#### Yashvardhan Jain

 - Integrate Istio into existing system.
 - Set up grafana monitoring tool.
 - Set up kiali observability tool.
 - Set up istio gateway and virtual services.
 - Experiment with making kiali and grafana available over public IP.
 - Debugging istio proxy and grafana/kiali failure on system.
 - Testing load on individual services using JMeter and Grafana.
 - Experimenting with opensource Istio vs GKE's Istio offering.