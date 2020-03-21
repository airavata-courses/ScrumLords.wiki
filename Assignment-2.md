# Welcome to the ScrumLords wiki!


## Firing Up The Project

First, make sure you have cloned the project are in the `ScrumLords` directory. Now, we will start the project setup sequentially.

### 1. Create Kubernetes Cluster

1. Open a new terminal tab in `ScrumLords` directory and run the following command

`gcloud beta container --project "<YOUR_PROJECT_ID>" clusters create "weather-forecast-cluster" --zone "us-central1-c" --no-enable-basic-auth --cluster-version "1.14.10-gke.17" --machine-type "n1-standard-2" --image-type "COS" --disk-type "pd-standard" --disk-size "100" --metadata disable-legacy-endpoints=true --scopes "https://www.googleapis.com/auth/cloud-platform" --num-nodes "3" --enable-stackdriver-kubernetes --enable-ip-alias --network "projects/<YOUR_PROJECT_ID>/global/networks/default" --subnetwork "projects/<YOUR_PROJECT_ID>/regions/us-central1/subnetworks/default" --default-max-pods-per-node "110" --enable-autoscaling --min-nodes "3" --max-nodes "5" --addons HorizontalPodAutoscaling,HttpLoadBalancing --enable-autoupgrade --enable-autorepair && gcloud container clusters get-credentials weather-forecast-cluster --zone us-central1-c --project <YOUR_PROJECT_ID>`

### 2. Setup [Helm](https://helm.sh/docs/intro/install/) (v3 recommended)
`brew install helm` for Mac users. For other os, look [here](https://helm.sh/docs/intro/install/).

`helm repo add stable https://kubernetes-charts.storage.googleapis.com/`

### 3. Setup Redis

a. Add bitnami repo to your helm:

`helm repo add bitnami https://charts.bitnami.com/bitnami`

b. Install the redis chart:

`helm install scrumlords-weather bitnami/redis`

c. Get Redis Password:

`export REDIS_PASSWORD=$(kubectl get secret --namespace default scrumlords-weather-redis -o jsonpath="{.data.redis-password}" | base64 --decode)`

d. In each service, there's a _production_jinja.json_ file in the deployment folder. Services that have `REDIS_HOST` environment variable need to be updated with the password obtained from the previous step. The host name is structured like this:

`redis://:<REDIS_PASSWORD>@scrumlords-weather-redis-master.default.svc.cluster.local:6379`

Replace the REDIS_PASSWORD with your password.

### 4. Since Google's Load Balancer doesn't _natively_ support https load balancing, we'll use nginx. To setup nginx configuration, run:

`kubectl apply -f services/manager/deployment/nginx-setup.yaml`

### 5. Deploy Load Balancer

`kubectl apply -f services/manager/deployment/nginx-ingress-load-balancer-service.yaml`

### 6. Deploy all services

`zsh deploy_init.sh`

### 7. Setup Cert-Manager

    `kubectl create namespace cert-manager`

    `kubectl apply --validate=false -f services/manager/deployment/cert-manager.yaml`

### 8. Get Ingress IP

    `kubectl get svc --namespace=ingress-nginx`

### 9. Create A records on your Domain Management Service

### 10. Create LetsEncrypt Prod Issuer

    `kubectl create -f services/manager/deployment/production-issuer.yaml`

### 11. Create Ingress Resource

    `kubectl apply -f services/manager/deployment/nginx-ingress-resource.yaml`

***

## Load Testing Results

### 1 Replica
**Graph**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/1rep-Graph%20Results.png)
**Summary Report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/1rep-Summary%20Report.png)
### 3 Replicas
**Graph**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/3rep-graph.png)

**Summary report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/3rep-summary%20report.png)

**Aggregate report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/3rep-aggregate%20report.png)

### 5 Replicas
**Graph**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-graph.png)

**Summary report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-summary%20report.png)

**Aggregate Report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-aggregate%20report.png)

### 5 Replicas - Breaking Point
**Graph**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-break-graph.png)

**Summary report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-break-summary%20report.png)

**Aggregate Report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-break-aggregate%20report.png)

**System Status Report**
![](https://github.com/airavata-courses/ScrumLords/blob/master/diagrams/5rep-break%20example.png)
