## What
![diagram of the packer-lambda build pipeline](https://github.com/devopracy/devopracy-terraforms/blob/master/packer-lambda.jpg)
This project is a very lean automation for building Packer images on AWS and GCP. This diagram shows us the automation flow for the service. It is built with S3, API gateway, Lambda on the AWS platform, and can be triggered by a source control commit or an API call. I'll make the GCP pipeline on GCP with functions and storage, but the single API can serve both endpoints with some logic on parameters. Most of the resources can be used on either platform - the server configuration, the executable.
## Why
While traditional Java buildservers like Jenkins and Team City are still probably the best choice for application builds, they don't work as well for complex automation in distributed systems. An application build ultimately doesn't require much orchestration as it likely takes place on a single server. Deploying that application with context securely is a much more complex operation. Meta-automation on the cloud is very heavy with error handling and control structures. I find the tools for programming automation on a buildserver to be poor in comparison to any general programming language. One of the worst programming environments I've ever experienced was during a contract where I had to write Jenkins pipelines with Groovy and Powershell in the dumb little script box in the UI. Never again.

There are advantages for speed, cost and security using serverless architectures in infrastructure development just as there are for regular dev. Building images with Packer is a long running operation that doesn't demand as much detail as a production deployment, but still would benefit from custom automation. This project interested me because:
* No credentials for developers
* Built entirely on AWS services that are FedRAMP High compliant
* Cheap Cheap Cheap!
* Better error handling for long running operations
* Multicloud builds with a single API
* No buildserver
## Automation
The service is provided by meta-automation: several underlying services are connected by convention to make an end to end pipeline for building virtual machine images on AWS or GCP. The pipeline runs on:
* [Terraform](https://www.terraform.io/) by Hashicorp
* [Packer](https://www.packer.io/) by Hashicorp
* [Dirty Little Packer API](https://github.com/devopracy/dirty-little-packer-api) by Devopracy
* [Ansible](https://www.ansible.com/) packed for local provisioning
* [Testinfra](https://testinfra.readthedocs.io/en/latest/) a python package for testing server builds

This is a distributed application, stored in more than one repository. The repos holding code and configuration for the pipeline are:
* [devopracy-terraforms](https://github.com/devopracy/devopracy-terraforms) for the tf code to deploy the lambda, function, iam roles and policies, DNS records, etc. Cloud resources outside of the box essentially.
* [packerfiles](https://github.com/devopracy/packerfiles) A new repository to store all of the packerfiles for ansible roles. Note that previously I was organizing the devopracy code differently with the cookbook and packerfiles in different repos. Ansible and more experience with packer have changed how I handle automations on the server (inside the box).
* [Dirty Little Packer API](https://github.com/devopracy/dirty-little-packer-api) A thin wrapper written in Golang for a few functions of the Packer CLI. Wrapping in an API has several advantages; the README has details.
* [devopracy-ansible](https://github.com/devopracy/devopracy-ansible) ansible playbooks for roles. Test code for Testinfra will also be stored with the playbooks. Note I only run ansible locally, and don't connect with SSH. 
