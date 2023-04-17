# Scan of secrets: Telefonica/Evolved5g-FogusNetApp

***

## Summary

| Rule | Number of secrets leaked |
|---|---|
| Dominios expuestos | 12 |

***



## Passwords detected in commit history
| Severity |  Description | Match | File | Commit message | Author | Date |
|---|---|---|---|---|---|---|
|low|Dominios expuestos|          image: dockerhub.hi.inet|[fogus/templates/dbnetapp-deployment.yaml](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/fogus/templates/dbnetapp-deployment.yaml#L35-L35)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|          image: dockerhub.hi.inet|[fogus/templates/netappdjango-deployment.yaml](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/fogus/templates/netappdjango-deployment.yaml#L34-L34)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|        - image: dockerhub.hi.inet|[fogus/templates/netappfe-deployment.yaml](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/fogus/templates/netappfe-deployment.yaml#L28-L28)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|      image = "dockerhub.hi.inet|[iac/terraform/main.tf](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/iac/terraform/main.tf#L12-L12)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|FROM dockerhub.hi.inet|[iac/slave/Dockerfile](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/iac/slave/Dockerfile#L4-L4)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|te --quiet https://artifactory.hi.inet|[iac/slave/Dockerfile](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/iac/slave/Dockerfile#L77-L77)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|ACTORY_CREDENTIALS}" dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-build.groovy#L43-L43)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|lved-5g/dummy-netapp dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-build.groovy#L44-L44)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|lved-5g/dummy-netapp dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-build.groovy#L45-L45)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|mage push --all-tags dockerhub.hi.inet|[pac/Jenkins-build.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-build.groovy#L46-L46)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|FT_URL= 'https://openshift-epg.hi.inet|[pac/Jenkins-destroy.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-destroy.groovy#L13-L13)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
|low|Dominios expuestos|FT_URL= 'https://openshift-epg.hi.inet|[pac/Jenkins-deploy.groovy](https://github.com/Telefonica/Evolved5g-FogusNetApp/blob/699cd0dc9483f99e33e4340884d814dfb8bc0821/pac/Jenkins-deploy.groovy#L13-L13)|[copying code](https://github.com/Telefonica/Evolved5g-FogusNetApp/commit/699cd0dc9483f99e33e4340884d814dfb8bc0821)|Alejandro Molina Sanchez|2022-09-29 12:43|
***
Date: 2023-04-17


