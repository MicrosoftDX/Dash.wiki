### Deploy a DASH Service Using Pre-Built Binaries (Short Form) ###

This page describes the steps required to deploy (or update) a Dash service to Azure. It assumes you have a full working knowledge of Azure procedures, including Cloud Services and Azure Active Directory Applications. The full description of this process with less assumptions is available here: [Deploying Pre Built Binaries](./Deploying-Pre-Built-Binaries).

### Package Server ###

There are two forms of Dash pre-built, available via the package server. Each form consists of two files; the binary package (.cspkg) and configuration file (.cscfg):

**HTTP Only**

	https://www.dash-update.net/DashServer/latest/http/DashServer.Azure.cspkg
	https://www.dash-update.net/DashServer/latest/http/ServiceConfiguration.Publish.cscfg

**HTTP & HTTPS**

	https://www.dash-update.net/DashServer/latest/https/DashServer.Azure.Https.cspkg
	https://www.dash-update.net/DashServer/latest/https/ServiceConfiguration.PublishHttps.cscfg

### Deploy a New DASH Service ###

1. Create an empty Cloud Service in the desired region & subscription
2. Download the configuration file (.cscfg) from the package server to your local filesystem
3. Make modifications for Management API authentication as described in [Configure Authentication for Management API](./Configure-Authentication-for-Management-API).
4. (HTTPS Only) Add the sha-1 thumbprint of the SSL certificate to the `<Certificates>` element of the configuration file.
5. (HTTPS Only) Upload the SSL certificate to the cloud service
6. (Optional) Modify the values of the `<ConfigurationSettings>` elements as appropriate. The configuration values are described in the `Configuration` data structure in [Dash Management API](./Dash-Management-API). This can include connection strings to Azure Storage accounts that have been previously provisioned (for performance reasons ALL storage accounts should be in the same region as the Dash service)
6. Deploy the package (.cspkg) and modified configuration file as a new deployment (Production or Staging) to the cloud service. 

### Update an Existing DASH Service ###

1. Download the configuration file (.cscfg) from the package server to your local filesystem
2. Download the existing configuration from the Dash service to your local filesystem
3. Update the existing configuration file with any new configuration elements from the new configuration file (optionally supplying meaningful values for new attributes)
4. Update the existing deployment with the modified configuration file and the package file (.cspkg) from the package server.

