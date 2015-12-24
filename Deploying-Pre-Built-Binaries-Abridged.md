### Deploy a DASH Service Using Pre-Built Binaries (Short Form) ###

This page describes the steps required to deploy (or update) a Dash service to Azure. It assumes you have a full working knowledge of Azure procedures, including Cloud Services and Azure Active Directory Applications. The full description of this process with less assumptions is available here: [Deploying Pre Built Binaries](./Deploying-Pre-Built-Binaries).

### Package Server ###

There are two forms of Dash pre-built, available via the package server. Each form consists of two files; the binary package and configuration file:

**HTTP Only**

	https://www.dash-update.net/DashServer/latest/http/DashServer.Azure.cspkg
	https://www.dash-update.net/DashServer/latest/http/ServiceConfiguration.Publish.cscfg

**HTTP & HTTPS**

	https://www.dash-update.net/DashServer/latest/https/DashServer.Azure.Https.cspkg
	https://www.dash-update.net/DashServer/latest/https/ServiceConfiguration.PublishHttps.cscfg

### Deploy the DASH Service ###


