# Deploy to Azure Button

After selecting the desired tag or branch on the opening page of the **open-amt-cloud-toolkit** repository a **Deploy to Azure** "button" may be displayed.  Left Clicking on this will open an Azure Resource Management (ARM) template which will guide you through deploying an Azure Container Instance (ACI) stack to your Azure environment.  What follows is simply an expanded explanation of each of the template fields.  Keep in mind, once the stack is deployed, you should still follow the published instruction on how to use the stack.  The complete set of instructions are found [here](https://open-amt-cloud-toolkit.github.io/docs/) and after deploying with this template, you can click forward to the **Log into RPS** section. (here is a [direct link](https://open-amt-cloud-toolkit.github.io/docs/1.2/General/loginToRPS/) but, keep in mind the version in this direct link's URL may be dated.)

### Field descriptions

***

**Subscription** : Specify the Azure subscription you'd like the stack to be deployed on.  Leave the default value only if applicable.

**Resource group** : If you'd like to use an already existing Azure Resource Group, select it from the drop down list; otherwise, create one to use with the **_Create new_** link.
\
\
\
**Region** : Select the Azure Region where the stack should be deployed.  Leave the default value if acceptable.

**Location** : This field specifies where Resource Group metadata is stored.  Leave the default value if acceptable. ([For more info..](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/overview))

**Container Stack Name** : Simply what you'd like to name your stack.

**Registry** : Denotes the location\name of your container registry.

**Registry Username** : Your username in the container registry.

**Registry Password** : Your password to access the container registry.

**Vault Token** : This is the value of the token used in accessing information in the vault.  Default value is fine for temporary development stack.

**RPS Image Name** : The name and version of the RPS container you would like deployed from the repository.

**MPS Image Name** : The name and version  of the MPS container you would like deployed from the repository.

**Sample Web UI Image Name** : The name and version of the Sample Web UI container you'd like deployed from the repository.

**FQDN** : Name of the FQDN you wish to use to access this deployment (i.e. "sample" will result in an FQDN of sample.westus.azurecontainer.io)

**Use Allowlist** : Specifies if a device "Allow List" should be used. Default value is fine for temporary development stack.

**MPS Admin Username** : Specifies the administrator username for API authentication and when logging into the Sample Web UI.  Default value is fine for temporary development stack.

**MPS Admin Password** : Specifies the password for API authentication and when logging into the Sample Web UI.  Default value is fine for temporary development stack.

**MPS Username** : Specifies the username client devices use to connect to MPS (i.e. CIRA connection).  Default value is fine for temporary development stack.

**MPS Password** : Specifies the password client devices use to connect to MPS (i.e. CIRA connection).  Default value is fine for temporary development stack.

**Token Expiration** : Specifies the duration (in minutes) an authentication token will be valid.   Default value is fine.

***

Additional information related to MPS credentials can be found [here](https://open-amt-cloud-toolkit.github.io/docs/) under Microservices > MPS > Security Information.