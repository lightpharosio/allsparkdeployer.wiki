Allspark covers 2 deployment modes of the Forge components:

![allspark deployment types](https://github.com/lightpharosio/allspark/blob/master/docs/allspark_designs-Products.png)

1. * IaaS Deployment
2. * CaaS Deployment

## IaaS Deployment

It targets the deployments onto Virtual Machines using Terraform for Infrastructure provisioning and Ansible for the configuration management.

Two kind of targetted design would be deployed using the IaaS Deployment mode:
* OneBox
* ElasticSpark

### OneBox
This design proposes to host the forge inside one VM (except jenkins slaves and runners which could be attached wherever they are hosted to the Box).
Ansible deploys all the forge components containerized via a Docker layer, create the different docker volumes and the different docker networks required.
Ansible deploys the different configuration tempate and the ingress rules.

_Terraform is used to deploy  the Virtual Machine where the Main Box should be deployed. Terraform then provision the Cloud infrastructure items supported by the cloud provider._

### ElasticSpark
