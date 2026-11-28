# Deploy-Microservices-app-in-KLE-cluster-w-Production-Security-Best-Practices
Create K8s manifests using helm for Deployments and Services for all microservices of an online shop application Deploy microservices to Linode’s managed Kubernetes cluster\
Deployed microservices app to Linode managed kubernetes cluster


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

| Home Page                                                                                                         | Checkout Screen                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [![Screenshot of store homepage](/docs/img/online-boutique-frontend-1.png)](/docs/img/online-boutique-frontend-1.png) | [![Screenshot of checkout screen](/docs/img/online-boutique-frontend-2.png)](/docs/img/online-boutique-frontend-2.png) |

- First we need to created config.yaml file to define the deployments for each microservice in the app, with its corresponding service. We also need to configure a Redis volume to keep track of the items in our Cart microservice. 
- As devops engineers we don't necessarily need to know what the specific code means, but we do need certain information to be able to construct our cluster:
1 - what microservices are we deploying
2 - how are they connected?
3 - do they need any 3rd party services or databases?
4 - which microservice needs to be accessible from the internet? 
  
| # | Question | Details |
| :--- | :--- | :--- |
| **1** | What microservices are we deploying? | |
| **2** | How are they connected? | |
| **3** | Do they need any 3rd party services or databases? | |
| **4** | Which microservice needs to be accessible from the internet? | |
<img width="1474" height="833" alt="image" src="https://github.com/user-attachments/assets/b78c7424-ba3d-4673-a133-eb12595675a3" />
