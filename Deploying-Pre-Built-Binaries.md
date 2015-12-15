(Note: An abridged version of this procedure is described here [Deploying Pre Built Binaries Abridged](Deploying Pre Built Binaries Abridged))

Each released version of Dash is published to a download site which may be used to deploy Dash without having to clone the repository and build the software. 

The structure and layout of the download site is described here: [Download Site Package Description](Download Site Package Description). 

To successfully deploy a new instance of Dash two files are required; an Azure Cloud Service Package file and its associated configuration file. You will also need to determine if you want to support an HTTPS endpoint on your deployment (this has implications for both the files that you require as well as the process to deploy).

The URLs required to obtain the necessary deployment files are:

**HTTP Only**

	https://www.dash-update.net/DashServer/latest/http/DashServer.Azure.cspkg
	https://www.dash-update.net/DashServer/latest/http/ServiceConfiguration.Publish.cscfg

**HTTP & HTTPS**

	https://www.dash-update.net/DashServer/latest/https/DashServer.Azure.Https.cspkg
	https://www.dash-update.net/DashServer/latest/https/ServiceConfiguration.PublishHttps.cscfg

### Download the Required Files Locally ###

Once you have determined which package you require for you deployment, use a standard web browser to download the files from the corresponding links above and save them on your local hard drive. The Azure Portal deployment method works best with local files.

If you want to use HTTPS to secure communications to Dash you will need to obtain a custom domain and a verifiable certificate issued for that domain. See [https://azure.microsoft.com/en-us/documentation/articles/cloud-services-configure-ssl-certificate-portal/](https://azure.microsoft.com/en-us/documentation/articles/cloud-services-configure-ssl-certificate-portal/) for a full description of obtaining a SSL certificate. Once you have obtained a certificate, you will need to extract it's *sha1 thumbprint* (see image using the Windows Certificate Manager application). This thumbprint (with all spaces & unicode markers removed) must be copied into the **ServiceConfiguration.PublishHttps.cscfg** file as described in the above article:

    <Certificates>
      <Certificate name="TlsCertificate" 
			thumbprint="04e5097deb4397ca1f877f4b96999086a0f8642c"
			thumbprintAlgorithm="sha1" />
    </Certificates>
  
![](./portal-deploy-binary-cert-thumbprint.png)


### Deploying Dash Using the Azure Portal ###

You may create a new service for Dash and deploy the packages to it via the **Azure Portal** [https://portal.azure.com](https://portal.azure.com). Execute the following steps to deplay a new Dash service:

1. Log in to the Azure Portal [https://portal.azure.com](https://portal.azure.com) using credentials that have co-administrator access to the subscription you wish to deploy the Dash service into.
2. Click the '+ New' button, followed by the 'Compute' heading, followed by the 'Cloud Service' option as demonstrated in the screen-shot below. ![](./portal-deploy-binary-step-1.png)
3. Click the 'Create' button on the summary page to display the data entry blade for your new Dash service.
4. Enter an unique name for the Dash service. This name will be used to construct the DNS enpoint name that your storage clients will need to specify when connecting to the Dash service (eg. http(s)://dash-service-name.cloudapp.net)
5. Select the subscription, resource group and location as desired.
6. Click the 'Package' link.
7. Enter or select an existing storage account that will be used to temporarily stage the deployment artifacts. This storage account will not be used as part of the Dash virtual account.
8. Enter a deployment label (eg. 'Initial DASH deployment from portal')
9. Select the package file (.cspkg) and empty configuration file (.cscfg) from the location on your local hard drive where you downloaded them earlier.
10. Ensure the 'Production' environment is selected. Also make sure 'Start Deployment' is selected.
11. Click the OK button to return to the previous blade.
12. (The next 2 steps are only required if deploying HTTPS endpoint) To use HTTPS to verify the server and encrypt data a valid certificate must be deployed with the Dash service. Click the 'Add Certificates' link and attach the certificate (in .pfx format), specifying the correct password for the certificate. Click OK.
13. As described earlier a HTTPS certificate may only be issued for a custom domain name. Use the tooling provided by your domain administrator to create a 'CNAME' entry pointing your custom domain name to 'dash-service-name.cloudapp.net' (where dash-service-name is the name specified in step 4 above).
12. Click the 'Create' button to create the Dash service, provision the initial set of virtual machines and deploy the software to them.

### Initial Configuration
	

