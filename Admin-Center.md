# Proxy Lab Deployment Guide

This page provides step-by-step instructions for deploying Proxy Lab to various environments. Whether you're deploying locally or to the cloud, this guide will help you get started. Below are the supported deployment options.

---

## Deployment Options

1. [Azure Container Instance (ACI)](#azure-container-instance-aci)
2. [Azure Container Apps (ACA)](#azure-container-apps-aca)
3. [Azure App Service](#azure-app-service)
4. [Azure Kubernetes Service (AKS)](#azure-kubernetes-service-aks)
5. [Local Docker Deployment](#local-docker-deployment)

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
> Key Vault is the only method to enable HTTPS/TLS with ACI. The HTTPS certificate upload tool in Admin Center is not supported for ACI.

---

### Deployment Methods

#### 1. Deploy Using the "Deploy to Azure" Button

1. Click the **Deploy to Azure** button below to open the Azure portal with the ARM template preloaded:  
    [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fyour-repo%2Fproxylab%2Fmain%2Fazuretemplates%2FAzureContainerInstance.json)

2. Fill in the required parameters:
    - **Container Name**: A unique name for your container instance.
    - **Location**: The Azure region where the container will be deployed.
    - **Username** and **Password**: Credentials for accessing the Admin Center.
    - **Enable Logging**: Set to `true` to enable logging.
    - **Log Analytics Workspace ID** and **Key**: If logging is enabled, you need to provide the Workspace ID and Key.  
      To find these values:
      1. Navigate to your Log Analytics Workspace in the Azure portal.
      2. In the left-hand menu, select **Agents management** under the **Settings** section.
      3. Copy the **Workspace ID** and **Primary Key** (or **Secondary Key**) from the **Windows Servers** section.
      4. Use these values in the deployment parameters.
    - **Use Key Vault**: Set to `true` if you want to integrate with Azure Key Vault.
    - **Key Vault Name** and **Certificate Name**: Provide the Key Vault name and the certificate name if using Key Vault.

3. Click **Review + Create** and then **Create** to deploy the container.

---

#### 2. Deploy Using the ARM Template

1. Download the `AzureContainerInstance.json` ARM template from the repository.
2. Open the Azure CLI or Azure Cloud Shell.
3. Run the following command to deploy the template:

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

## Local Docker Deployment

### Overview

Deploying Proxy Lab locally using Docker is a straightforward process. You can either pull the latest Docker image from the Azure Container Registry or build the image yourself using the project code. This section provides detailed steps for both methods, along with an explanation of the `.env` file used for configuration.

---

### Option 1: Pull the Latest Docker Image

1. **Check the Latest Version**  
    Visit the [Releases](https://github.com/your-repo/proxylab/releases) section in the GitHub repository to find the most current version of Proxy Lab. For example, the latest version might be `v1.0.0`.

2. **Pull the Docker Image**  
    Use the following command to pull the latest image from the Azure Container Registry:

    ```bash
    docker pull proxylab.azurecr.io/proxylab:<version>
    ```

    Replace `<version>` with the latest version (e.g., `v1.0.0`).

3. **Run the Container**  
    Use the following command to run the container:

    ```bash
    docker run --env-file .env -p 8080:8080 -p 8443:8443 proxylab.azurecr.io/proxylab:<version>
    ```

    This maps the container's HTTP and HTTPS ports to your local machine.

---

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

---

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