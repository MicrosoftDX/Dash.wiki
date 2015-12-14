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


![](./portal-deploy-binary-step-1.png)
	

