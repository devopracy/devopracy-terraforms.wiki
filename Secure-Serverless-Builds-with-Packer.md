## What
![diagram of the packer-lambda build pipeline](https://github.com/devopracy/devopracy-terraforms/blob/master/packer-lambda.jpg)
This project is a very lean automation for building Packer images on AWS and GCP. This diagram shows us the automation flow for the service. It is built with S3, API gateway, Lambda on the AWS platform, and can be triggered by a source control commit or an API call. I'll make the GCP pipeline on GCP with functions and storage, but the single API can serve both endpoints with some logic on parameters. Most of the resources can be used on either platform - the server configuration   , the executable.
## Why
While traditional Java buildservers like Jenkins and Team City are still probably the best choice for application builds, they don't work as well for complex automation in distributed systems. An application build ultimately doesn't require much orchestration as it likely takes place on a single server. Deploying that application with context securely is a much more complex operation. Meta-automation on the cloud is very heavy with error handling and control structures. I find the tools for programming automation on a buildserver to be poor in comparison to any general programming language. One of the worst programming environments I've ever experienced was during a contract where I had to write Jenkins pipelines with Groovy and Powershell in the dumb little script box in the UI. Never again.

There are advantages for speed, cost and security using serverless architectures in infrastructure development just as there are for regular dev. This project interested me because:
* No credentials for developers
* Built entirely on AWS services that are FedRAMP High compliant
* Cheap Cheap Cheap!
* Better error handling for long running operations
* Multicloud builds with a single API
