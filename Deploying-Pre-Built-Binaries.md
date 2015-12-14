Each released version of Dash is published to a download site which may be used to deploy Dash without having to clone the repository and build the software.

The location of each version of the software follows the following pattern:

```
    https://www.dash-update.net/DashServer/[version]/{pacagename}/{filename}

or

    https://www.dash-update.net/DashServer/latest/{pacagename}/{filename}
```

The files available for each are described in a JSON manifest file. The manifest file for each version is available at the following location:

```
    https://www.dash-update.net/DashServer/[version]/

or

    https://www.dash-update.net/DashServer/latest/
```

The manifest file uses the following structure:
```console
{
    "Version":"version",
    "Description":"html-rederable release description",
    "Severity":"severity",
    "AvailablePackages": [ 
        { 
            "PackageName":"package", 
            "Description":"package description",
            "Files": ["DashServer.Azure.cspkg","ServiceConfiguration.Publish.cscfg"],
            "FileInformations":[
                { "Name":"DashServer.Azure.cspkg", "SasUri":"sas-uri-to-file" }
            ]
        }
    ]
}
```

