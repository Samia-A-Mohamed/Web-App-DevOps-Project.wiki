Welcome to the Web-App-DevOps-Project wiki!
This page documents the stages of building an application that allows you to efficiently manage and track orders for a potential business. 

# **Addition of delivery date column**
I raised an issue regarding the addition of a delivery date column. This was then tackled locally by creating a branch called feature/add-delivery-date where the code changes were made. Commit was made and the changes were pushed to Github. A pull request was submitted to merge the code changes from the feature branch into the main branch. Which was then reviewed and approved. It has been determined that the delivery_date column is no longer necessary in the backend database, and so I needed to revert the changes made back. This was done by creating a new branch based from the main branch called revert-delivery-date. I reverted the changes by finding the commit hash of the specific change to revert us using git log or GitHub's commit history. I ran **_git revert COMMIT_HASH_** command to revert the changes and pushed the changes to Github. Finally, a pull request was created, approved and merged on to main branch. 

# **Containerization with Docker**
## **Containerization Process**
**1. Dockerfile was created in the same working directory as the project**
<img width="1101" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/473959af-0948-444f-8131-6e315b10091d">

This Dockerfile included installing the ODBC driver and necessary dependencies that allow the web application to connect to the Azure SQL Database in the backend, and thus retrieve the orders data.

**2. Docker image is built**

As I had MacOS M2 chip, to build the image, I ran **_docker build -t image_name --no-cache --platform linux/amd64 ._**
But if you are on other Linux OS or windows, you can simply run  **_docker build -t image_name ._**

**3. Run the docker container locally**

Again as I was using MacOS M2 chip, I ran **_docker run -p 5000:5000 --platform linux/amd64 image_name_**
But if you are on other Linux OS or windows, you can simply run  **_docker run -p 5000:5000 image_name_**

****Note: Issues I faced****
* I ran into an error when I built the image and ran the container initially: **docker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:5000 -> 0.0.0.0:0: listen tcp 0.0.0.0:5000: bind: address already in use.**
* To fix this issue, I built another image, changing the app.py file: app.run(host='0.0.0.0', **port=5000**, debug=True) to app.run(host='0.0.0.0', **port=5001**, debug=True) , then the Dockerfile to Expose 5001 instead of 5000. 
* I then ran **_docker run -p 5001:5001 --platform linux/amd64 <name of the image>._** and this successfully ran. 
* To check that is worked, I opened a web browser and went to http://127.0.0.1:5001 to show the application running on a web browser. 
<img width="1132" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/9b151842-41f8-40ff-972b-ab434896bfa7">

**4. Tag Docker image and push to Docker hub**
* Image created was tagged using **_docker tag image-name docker-hub-username/image-name:version-tag_**
* Logged in using **_docker login_**
* Image was then pushed to Docker hub using **_docker push docker-hub-username/image-name:version-tag_**
* The Docker image should be seen on your Docker hub 

## **Image information**
**Name:** webapp-devops 
**Tags:** 1.0
**Instructions for use:** 
* You can pull this image created by using **_docker pull samiaaax/webapp-devops:1.0_** 
* You can push using **_docker push samiaaax/webapp-devops:tagname_**

<img width="1085" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/13b96ae5-3205-4434-ad22-8ebe08f591d5">

# **Defining Networking Services with IaC**
I have been tasked to deploy the containerized application onto a Kubernetes Cluster to ensure application scalability. To to this, I have chosen to implement infrastructure as code using Terraform. 

## **Creating a Terraform Project and Module**
I created a Terraform project that will serve as the foundation for provisioning an Azure Kubernetes Service (AKS) cluster using infrastructure as code (IaC). The project was organized into two Terraform modules: one for provisioning the necessary Azure Networking Services (networking-module) for an AKS cluster and one for provisioning the Kubernetes cluster itself (aks-cluster-module). 

## **Defining the Networking Module Input Variables**
Inside the networking module directory, the following input variables were defined in a variables.tf file.  
* **A resource_group_name** variable that will represent the name of the Azure Resource Group where the networking resources will be deployed in. 
* **A location variable** that specifies the Azure region where the networking resources will be deployed to. 
* **A vnet_address_space variable** that specifies the address space for the Virtual Network (VNet)
<img width="916" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/e6b68e63-ec6e-4a43-bb5d-8a417e47c3ed">

## **Defining Networking Resources and NSG rules**
Within the networking module's main.tf configuration file, the following networking resources for an AKS cluster are defined: 
* **Azure Resource Group:** Named this by resource by referencing the resource_group_name variable created variables.tf file 
* **Virtual Network (VNet):** aks-vnet
* **Control Plane Subnet:** control-plane-subnet
* **Worker Node Subne**t: worker-node-subnet
<img width="885" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/daab07de-1b4b-4ac7-9042-53fad374fda0">

* **Network Security Group (NSG)**: aks-nsg
Within the NSG, two inbound rules inbound rules were defined: one to allow traffic to the kube-apiserver (named kube-apiserver-rule) and one to allow inbound SSH traffic (named ssh-rule).
<img width="579" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/0e6af5e8-7277-4bcf-a375-c13a9aecc12e">


## **Defining the Networking Module Output Variables**
Within the network-module, output.tf file was created to define the following output variables: 
* **A vnet_id variable** that will store the ID of the previously created VNet. 
* **A control_plane_subnet_id** variable that will hold the ID of the control plane subnet within the VNet.
* **A worker_node_subnet_id variable** that will store the ID of the worker node subnet within the VNet. 
* **A networking_resource_group_name variable** that will provide the name of the Azure Resource Group where the networking resources were provisioned in. 
* **A aks_nsg_id variable** that will store the ID of the Network Security Group (NSG).
<img width="674" alt="image" src="https://github.com/Samia-A-Mohamed/Web-App-DevOps-Project/assets/150970902/76974611-b974-4ca0-b91d-eea3af30d743">




