# Deploy-Microservices-app-in-KLE-cluster-w-Production-Security-Best-Practices
Create K8s manifests using helm for Deployments and Services for all microservices of an online shop application Deploy microservices to Linode’s managed Kubernetes cluster\
Deployed microservices app to Linode managed kubernetes cluster

Original Github Link of Demo Project by Google
(https://github.com/googlecloudplatform/microservices-demo)

## Technologies Used:
- Kubernetes
- Redis
- Linux
- Linode LKE

## Overview of the Boutique Microservices Application

<p align="center">
<img width="700" height="400" alt="image" src="https://github.com/techworld-with-nana/microservices-demo/blob/main/src/frontend/static/icons/Hipster_HeroLogoMaroon.svg" />
</p>

![Continuous Integration](https://github.com/GoogleCloudPlatform/microservices-demo/workflows/Continuous%20Integration%20-%20Main/Release/badge.svg)

**Online Boutique** is a cloud-first microservices demo application.
Online Boutique consists of an 11-tier microservices application. The application is a
web-based e-commerce app where users can browse items,
add them to the cart, and purchase them.

Google uses this application to demonstrate the use of technologies like
Kubernetes, GKE, Istio, Stackdriver, and gRPC. This application
works on any Kubernetes cluster, like Google
Kubernetes Engine (GKE). It’s **easy to deploy with little to no configuration**.

## Screenshots


| Home Page | Checkout Screen |
| :--- | :--- |
| [![Screenshot of store homepage](https://github.com/user-attachments/assets/63b6c656-cb7a-4629-8c72-0a377086415d)](https://github.com/user-attachments/assets/63b6c656-cb7a-4629-8c72-0a377086415d) | [![Screenshot of checkout screen](https://github.com/user-attachments/assets/6045768d-5265-4414-b8b2-e625e2d24968)](https://github.com/user-attachments/assets/6045768d-5265-4414-b8b2-e625e2d24968) |



- Before we start building our cluster we need to understand we are the required components and services for our cluster.

- As devops engineers we don't necessarily need to know what the specific code means, but we do need certain information to be able to construct our cluster:
  
| # | Question | Details |
| :--- | :--- | :--- |
| **1** | What microservices are we deploying? | 11 microservices |
| **2** | How are they connected and which ports?| Microservices diagram |
| **3** | We need to know the images needed and also the ENV variables | Provided by Dev Team |
| **4** | Do they need any 3rd party services or databases? | Redis |
| **5** | Which microservice needs to be accessible from the internet? | Frontend Service |
| **6** | The microservice app will deployed in one namespace | create "microservices" namespace |

- First we need to created the deployment configuration files for each of the microservices.
- Second we need to created the corresponding service configuration files for each deployment.
- Third we can create our script and define our deployments and services in one single config.yaml file. 
  
<img width="1056" height="831" alt="image" src="https://github.com/user-attachments/assets/235ac333-1ed1-4816-a233-c6ff6c853be4" />

- We create the deployment configuration for each microservice, specifying the pod name, linking the corresponding image. In this case the images for each microservices are being pull from the Google Container Registry.
- The ENV names for the microservices are specify in the application code. Make Note it has to be the exactly as described.
- We need to specify each container port and its service port as well ENV NAME variables to be able to connect to the corresponding microservice.
- The image for the redis microservices will be pulled from the Docker Hub Registry.
- For the Redis microservice we need provide a "emptyDir" Volume to persist information in memory temporarily. 

<img width="1474" height="833" alt="image" src="https://github.com/user-attachments/assets/b78c7424-ba3d-4673-a133-eb12595675a3" />

NOTE: the front end microservice will not have a internal clusterIP service configuration but rather a load balancer since it will be exposed to the internet. 

Now we can create our cluster in Linode LKE : we can created a three node cluster.
<img width="1324" height="769" alt="image" src="https://github.com/user-attachments/assets/b8a62ef5-b364-44d6-8253-18a55791bf31" />
- Once your cluster is up, download and kubeconfig.yaml file and add it to add to your local machine. this will be the pointer so you can access your LKE linode cluster from your local machine.
- Make sure to change the permissions to the current user only then EXPORT the kubeconfig.yaml file to set the connection to your cluster for the current terminal session. 
  <img width="955" height="51" alt="image" src="https://github.com/user-attachments/assets/cc336106-d6fe-45c6-831a-2d7babca088c" />
- check the nodes in your cluster from your local machine
  <img width="743" height="82" alt="image" src="https://github.com/user-attachments/assets/a7f69005-a1b9-4f09-9445-2f66964844d8" />

Create a microservices namespace for your deployment
Now run the kubectl apply -f config.yaml script to send the instructions to the LKE control plane for it to construct your cluster components:

```bash
$ export KUBECONFIG=kubeconfig.yaml
$ kubectl create namespace microservices
$ kubectl apply -f config.yaml -n microservices
$ kubectl get svc -n microservices
```

<img width="703" height="405" alt="image" src="https://github.com/user-attachments/assets/af77c919-30c0-4b81-9df3-a4e3adff52f1" />

Check the components and services created in the cluster. 

<img width="753" height="227" alt="image" src="https://github.com/user-attachments/assets/8739b1ed-18a2-4531-8cea-b4909cafc9a6" />

Now we can access our Online Microservices Store via our load balancer external ip using port: 80 

<img width="753" height="379" alt="image" src="https://github.com/user-attachments/assets/dcce1de7-2b69-41d4-979e-8ec3a9de9c08" />







