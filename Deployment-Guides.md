# Proxy Lab Deployment Guide

This page provides step-by-step instructions for deploying Proxy Lab to various environments. Whether you're deploying locally or to the cloud, this guide will help you get started. Below are the supported deployment options.

---

## Deployment Options

1. [Azure Linux VM](#azure-linux-vm)
2. [Azure Container Instance (ACI)](#azure-container-instance-aci)
3. [Azure Kubernetes Service (AKS)](#azure-kubernetes-service-aks)
4. [Azure App Service](#azure-app-service)
5. [Local Docker Deployment](#local-docker-deployment)

---

## Azure Linux VM

### Overview

Azure Linux VM deployment involves provisioning an Azure Ubuntu Virtual Machine and using a Custom Script Extension to automate the installation of Docker. Once Docker is installed, the application container image is pulled from the Azure Container Registry and deployed on the VM. This method provides full control over the underlying infrastructure, making it suitable for custom configurations and advanced use cases.

> **Notes**
> - The VM requires outbound internet access to pull the container image
> - Bring your own virtual network or use the deployment template to create a new virtual network
> - Http/Https application ports are limited to higher ports > 1000
> - To configure HTTPS, use the certificate upload tool in Admin Center after deployment

### Deployment Methods

#### 1. Deploy Using the "Deploy to Azure" Button

1. Click the **Deploy to Azure** button below to open the Azure portal with the ARM template preloaded:  
    [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzcabrer%2Fproxylab%2Frefs%2Fheads%2Fmain%2Fazuretemplates%2FAzureVm.json)

2. Fill in the required parameters.

| Parameter                   | Description                                                                                         | Example / Default                | Required |
|-----------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------|----------|
| `virtualMachineName`        | Name of the Azure Virtual Machine.                                                                  | `vm-application`                 | Yes      |
| `httpPort`                  | Port for HTTP traffic to the application.                                                           | `8080`                           | No       |
| `httpsPort`                 | Port for HTTPS traffic to the application.                                                          | `8443`                           | No       |
| `location`                  | Azure region for all resources.                                                                     | `resourceGroup().location`       | No       |
| `vmSize`                    | Size of the virtual machine.                                                                        | `Standard_B8ls_v2`               | No       |
| `useExistingVNet`           | Deploy VM to an existing VNet? If false, a new VNet and subnet will be created.                     | `true`                           | Yes      |
| `virtualNetworkName`        | Name of the virtual network (used for both existing and new VNet).                                  | `vnet1`                          | Yes      |
| `subnetName`                | Name of the subnet (used for both existing and new subnet).                                         | `snet-application`               | Yes      |
| `newVnetAddressPrefix`      | Address prefix for the new virtual network (required if `useExistingVNet` is false).                | `10.0.0.0/16`                    | No       |
| `newSubnetPrefix`           | Address prefix for the new subnet (required if `useExistingVNet` is false).                         | `10.0.1.0/24`                    | No       |
| `adminUsername`             | Username for server admin account and to access the application admin tools.                        | *(user-provided)*                | Yes      |
| `adminPassword`             | Password for server admin account and to access the application admin tools. (Secure parameter)     | *(user-provided, secure)*        | Yes      |

3. Click **Review + Create** and then **Create** to deploy the container.

4. If you have an NSG on the VM subnet, be sure to allow inbound traffic to the defined http/https ports

#### 2. Deploy Using the ARM Template

1. Download the `AzureVm.json` ARM template from the repository.
2. Run the following Azure CLI command to deploy the template (Azure CLI is required):

    ```bash
    az deployment group create \
    --resource-group <your-resource-group> \
    --template-file AzureVm.json \
    --parameters virtualMachineName=<vm-name> \
                httpPort=<http-port> \
                httpsPort=<https-port> \
                location=<region> \
                vmSize=<vm-size> \
                useExistingVNet=<true|false> \
                virtualNetworkName=<vnet-name> \
                subnetName=<subnet-name> \
                newVnetAddressPrefix=<new-vnet-address-prefix> \
                newSubnetPrefix=<new-subnet-prefix> \
                adminUsername=<admin-username> \
                adminPassword=<admin-password>
    ```
---

## Azure Container Instance (ACI)

### Overview

Azure Container Instance (ACI) is a quick and easy way to deploy containerized applications in the cloud. This section provides detailed instructions on deploying Proxy Lab to ACI using either the "Deploy to Azure" button or the provided ARM template.

### Prerequisites

- An active Azure subscription.
- Azure CLI installed locally (optional for manual deployment).
- Access to an Azure Key Vault (if integrating with Key Vault for certificate management).
- Log Analytics Workspace (if enabling logging).

> **Note**  
> The HTTPS certificate upload tool in Admin Center is not supported for ACI. Key Vault is the only method to enable HTTPS/TLS with ACI. [See here for configuration steps](https://github.com/zcabrer/proxylab/wiki/Admin-Center#https-configuration-in-azure-container-instance).

### Deployment Methods

#### 1. Deploy Using the "Deploy to Azure" Button

1. Click the **Deploy to Azure** button below to open the Azure portal with the ARM template preloaded:  
    [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzcabrer%2Fproxylab%2Frefs%2Fheads%2Fmain%2Fazuretemplates%2FAzureContainerInstance.json)


2. Fill in the required parameters:

| Parameter                    | Description                                                                                                         | Example / Default         | Required  |
|------------------------------|---------------------------------------------------------------------------------------------------------------------|--------------------------|-----------|
| `containerName`              | Name of the container instance. Must be unique within the resource group.                                           | `continerName`           | Yes       |
| `location`                   | Azure region where the container instance will be deployed (e.g., `eastus`, `westus`).                              | `resourceGroup().location`| No       |
| `httpPort`                   | Port for HTTP traffic.                                                                                              | `80`                     | No        |
| `httpsPort`                  | Port for HTTPS traffic.                                                                                             | `443`                    | No        |
| `username`                   | Username for the application admin tools.                                                                           | *(user-provided)*        | Yes       |
| `password`                   | Secure password for the application admin tools. (Secure parameter)                                                 | *(user-provided, secure)*| Yes       |
| `enableLogging`              | Enable or disable logging to Log Analytics. Set to `true` to enable logging.                                        | `false`                  | No        |
| `logAnalyticsWorkspaceId`    | Log Analytics Workspace ID. Required if `enableLogging` is `true`.                                                  | *(user-provided)*        | Cond.     |
| `logAnalyticsWorkspaceKey`   | Log Analytics Workspace Key. Required if `enableLogging` is `true`. (Secure parameter)                              | *(user-provided, secure)*| Cond.     |
| `useKeyVault`                | Enable or disable pulling certificates from Azure Key Vault.                                                        | `false`                  | No        |
| `keyVaultName`               | Azure Key Vault name. Required if `useKeyVault` is `true`.                                                          | *(user-provided)*        | Cond.     |
| `keyVaultCertificateName`    | Azure Key Vault certificate name. Required if `useKeyVault` is `true`.                                              | *(user-provided)*        | Cond.     |

3. Click **Review + Create** and then **Create** to deploy the container.

#### 2. Deploy Using the ARM Template

1. Download the `AzureContainerInstance.json` ARM template from the repository.
2. Run the following Azure CLI command to deploy the template (Azure CLI is required):

    ```bash
    az deployment group create \
      --resource-group <your-resource-group> \
      --template-file AzureContainerInstance.json \
      --parameters containerName=<container-name> \
                      location=<region> \
                      username=<username> \
                      password=<password> \
                      enableLogging=true \
                      logAnalyticsWorkspaceId=<workspace-id> \
                      logAnalyticsWorkspaceKey=<workspace-key> \
                      useKeyVault=true \
                      keyVaultName=<keyvault-name> \
                      keyVaultCertificateName=<certificate-name>
    ```

---


## Azure Kubernetes Service (AKS)

### Overview

Azure Kubernetes Service (AKS) provides a managed Kubernetes environment for deploying and managing containerized applications at scale. Unlike other deployment options, AKS offers a high degree of flexibility and supports a wide variety of deployment strategies, networking configurations, and integrations with other Azure services.

Because of the many ways AKS clusters can be configured, we do not provide a "Deploy to Azure" button for this option. Instead, you can use the provided sample Kubernetes YAML manifests to deploy Proxy Lab to your AKS cluster. These samples can be customized to fit your cluster's requirements, including networking, storage, and security settings.

This section will guide you through preparing your AKS environment and applying the sample YAML files to deploy Proxy Lab.

### Prerequisites

- An active Azure subscription.
- Azure CLI installed locally (optional for manual deployment).
- Log Analytics Workspace (if enabling logging).
- AKS Cluster.
- AKS Secret if exposing HTTPS on the proxylab pod

> **Note**  
> The HTTPS certificate upload tool in Admin Center is not supported for AKS. For HTTPS in AKS, leverage AKS Secrets and a volume mount on the proxylab pod [See here for configuration steps](https://github.com/zcabrer/proxylab/wiki/Admin-Center#https-configuration-in-azure-kubernetes-service).

### Deployment Steps

1. **Prepare AKS Cluster**  
   Ensure that your AKS cluster is up and running. Take note of the resource group and cluster name.

2. **Download Sample Manifests**  
   Download the sample Kubernetes YAML manifests from the Proxy Lab repository. These manifests include deployment and service configurations. There are two manifest options, one for http only and one for https. The https manifest will deploy an AKS proxylab pod that listens on two ports, one for http and one for https. The https manifest requires an AKS Secret which is accessible to the Pod via a volume mount. 

3. **(Optional) Create the AKS Secret for https**
   Follow these steps to create an AKS Secret from a .pfx file to secure the proxylab POD with the https manifest. This leverages the openssl tool.

   1. **Extract the Certificate**
      ```openssl pkcs12 -in yourfile.pfx -clcerts -nokeys -out cert.crt```

   2. **Extract the Key**
      ```openssl pkcs12 -in yourfile.pfx -nocerts -nodes -out key.key```

   3. **Create the TLS Secret** (edit the namespace and secretname if needed)
      ```kubectl create secret tls proxylabsecret -n proxylab --cert=cert.crt --key=key.key```

   4. Be sure to update the secretName in manifest-https.yaml with the name given to the secret.

3. **Customize Manifests**  
   Edit the YAML manifests to customize them for your environment. Update values for tag, service ports, secretName, and any other necessary configurations.


4. **Deploy to AKS**  
   Use the following kubectl command to deploy the application to your AKS cluster:

    ```bash
    kubectl apply -f <path-to-your-manifests>/
    ```

5. **Monitor Deployment**  
   Monitor the deployment status using the Azure portal or kubectl commands. Ensure all pods are running and services are correctly configured.

6. **Access the Application**  
   Once the deployment is successful, access the application using the configured domain name or IP address.

> **Important**  
> - Ensure that your AKS cluster has access to the Azure Container Registry where the Proxy Lab image is stored.

---

## Azure App Service

### Overview

Azure App Service for containers allows you to deploy and manage containerized applications on a fully managed platform. This deployment method pulls the latest application container image from Azure Container Registry and runs it on an App Service. It supports scaling, custom domains, and SSL certificates, making it ideal for production-grade web applications.

> **Notes**  
> - An App Service Plan is required to host the App Service. You can use an existing plan or create a new one during deployment.
> - HTTPS is supported via custom domains and Azure-managed certificates which are configurable in the App Service resource post-deployment.
> - The HTTPS certificate upload tool in Admin Center is not supported.
> - It can take up to 10 minutes for the container to come online after app service deployment completes. Check the container status in the Portal at App Service -> Deployment -> Deployment Center -> Containers. 

### Deployment Methods

#### 1. Deploy Using the "Deploy to Azure" Button

1. Click the **Deploy to Azure** button below to open the Azure portal with the ARM template preloaded:  
    [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzcabrer%2Fproxylab%2Frefs%2Fheads%2Fmain%2Fazuretemplates%2FAzureWebapp.json)

2. Filled in the parameters:

| Parameter                    | Description                                                                                           | Example / Default        | Required  |
|------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------|-----------|
| `name`                       | The name of the web application.                                                                      | `proxylab-webapp-01`    | Yes       |
| `location`                   | The location/region where the resources will be deployed.                                             | `resourceGroup().location`| No       |
| `useExistingAppServicePlan`  | Indicates whether to use an existing App Service Plan.                                                | `true`                  | No        |
| `appServicePlanName`         | The name of the App Service Plan to use or create.                                                    | `proxylab-asp`          | Yes       |
| `appServicePlanResourceGroup`| The resource group of the existing App Service Plan, if applicable.                                   | `proxylab-rg`           | Yes (if using existing) |
| `adminUsername`              | Username for server admin account and also to access the application admin tools.                     | *(user-provided)*       | Yes       |
| `adminPassword`              | Password for server admin account and also to access the application admin tools. (Secure parameter)  | *(user-provided, secure)*| Yes      |

3. Click **Review + Create** and then **Create** to deploy the webapp.

#### 2. Deploy Using the ARM Template

1. Download the `AzureWebapp.json` ARM template from the repository.
2. Run the following Azure CLI command to deploy the template (Azure CLI is required):

    ```bash
    az deployment group create \
    --resource-group <your-resource-group> \
    --template-file AzureWebapp.json \
    --parameters name=<webapp-name> \
                location=<region> \
                useExistingAppServicePlan=<true|false> \
                appServicePlanName=<app-service-plan-name> \
                appServicePlanResourceGroup=<app-service-plan-rg> \
                adminUsername=<admin-username> \
                adminPassword=<admin-password>
    ```

---

## Local Docker Deployment

### Overview

Deploying Proxy Lab locally using Docker is a straightforward process. You can either pull the latest Docker image from the Azure Container Registry or build the image yourself using the project code. This section provides detailed steps for both methods, along with an explanation of the `.env` file used for configuration.

### Option 1: Pull the Latest Docker Image


1. **Pull the Docker Image**  
    Use the following command to pull the latest image from the Azure Container Registry:

    ```bash
    docker pull proxylab.azurecr.io/proxylab:latest
    ```


2. **Run the Container**  
    Use the following command to run the container:

    ```bash
    docker run --env-file .env -p 8080:8080 -p 8443:8443 proxylab.azurecr.io/proxylab:latest
    ```

    This maps the container's HTTP and HTTPS ports to your local machine.

### Option 2: Build the Docker Image Locally

1. **Clone the Repository**  
    Clone the Proxy Lab repository to your local machine:

    ```bash
    git clone https://github.com/your-repo/proxylab.git
    cd proxylab
    ```

2. **Build and Run the Container**  
    Use the following command to build and run the container:

    ```bash
    docker build -t proxylab:local .
    docker run --env-file .env -p 8080:8080 -p 8443:8443 proxylab:local
    ```

### Configuration: The `.env` File

The `.env` file is used to configure the Proxy Lab application. Below is a breakdown of the variables:

- `HTTPPORT`: The port for HTTP traffic (default: `8080`).
- `HTTPSPORT`: The port for HTTPS traffic (default: `8443`).
- `USER`: The username for accessing the Admin Center.
- `PASSWORD`: The password for accessing the Admin Center.
- `USE_KEYVAULT`: Not used for local deployments. Leave this blank.
- `KEYVAULT_NAME`: Not used for local deployments. Leave this blank.
- `KEYVAULT_CERTIFICATE_NAME`: Not used for local deployments. Leave this blank.
- `PFX_PASSWORD`: Optional. Used if you upload a `.pfx` certificate for HTTPS.

> **Note**  
> Key Vault integration is not supported for local deployments. It is only available for Azure deployments.

#### Example `.env` File

```plaintext
HTTPPORT=8080
HTTPSPORT=8443
USER=admin
PASSWORD=securepassword
USE_KEYVAULT=
KEYVAULT_NAME=
KEYVAULT_CERTIFICATE_NAME=
PFX_PASSWORD=
```