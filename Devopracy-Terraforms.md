## Introduction

The devopracy-terraforms repository stores some basic configurations for cloud utilities built on AWS or GCP. The projects contained here will connect to other repositories in the devopracy organization. One definition of a distributed application is that it is contained in more than one repo. A lambda may serve an executable for example: in that case the code for the script is not here with the configuration but stored in its own repository. This makes it easier to understand versioning and allows for isolated handling in deployment, and gives us more flexibility to extend or update the service. It also allows me to generalize the cloud configurations, and reuse code more efficiently.

For the sake of clarity the terraform code is organized with the following concepts: 
* a **service** represents a running application and some or all of its dependencies
* a **project** is the topmost environment where a service is deployed
* a **module** is reusable code without specific configuration

I usually deploy services in their own workspace for ease of operations - excluding the persistent resources like buckets, DNS, or databases. Persistent resources can be in their own workspace or defined in the project; you can easily deploy a service without touching its database in this model. Working with terraform I prefer to have many workspaces as this provides safety in automation.

## Services
Read the design docs for a service on the service page. The implementation and deployment details will be in README files in the codebase. There is currently one service being built:
* [Secure Serverless Builds with Packer](https://github.com/devopracy/devopracy-terraforms/wiki/Secure-Serverless-Builds-with-Packer)
