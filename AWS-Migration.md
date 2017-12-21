Following are the services used for migrating your on-premise applications to AWS cloud:
# AWS Migration Hub:
Prerequisite for migration:
[http://docs.aws.amazon.com/server-migration-service/latest/userguide/prereqs.html](http://docs.aws.amazon.com/server-migration-service/latest/userguide/prereqs.html)

TO get an overview refer to:
[https://us-west-2.console.aws.amazon.com/migrationhub/dashboard](https://us-west-2.console.aws.amazon.com/migrationhub/dashboard)

## Application Discovery Service:
## Integrated discovery tools:
## AWS Discovery Connectors
## AWS Discovery Agents

# Database Migration Service



# Server Migration Service:

## Migration from VMware vCenter to Amazon EC2:
![Migration from VMware vCenter to Amazon EC2](http://docs.aws.amazon.com/amp/latest/userguide/images/import.png)

##  migrate a VM to Amazon EC2:
![ migrate a VM to Amazon EC2](http://docs.aws.amazon.com/amp/latest/userguide/images/vmimport_architecture.png)

1. The vSphere client authorizes import to the environment.
1. The management portal verifies that the user has permission to migrate VMs to the environment and returns a token.
1. The vSphere client sends an import request to the connector along with the token.
1. The connector verifies the token.
1. The connector verifies that the user has permission to  export the VM.
1. The connector starts the migration.
1. The connector sends a response to the vSphere client with the import task ID.

## AWS Server Migration Service will automatically replicate live server volumes to AWS and create Amazon Machine Images (AMI) as needed.


1. Create the required accounts and users
To talk to vCenter/ SCVMM / Hyper-V and AWS, the connector will require a vCenter service account for vCenter and WinRM user for SCVMM/Hyper-V and an IAM user respectively. Both will need a set of permissions to have access to and perform actions on resources you will specify.

2. Deploy the AWS Server Migration Connector virtual appliance:
* For vCenter environment
* SCVMM/Hyper-V environment

The connector is packaged as a virtual appliance and is deployed in your vCenter/SCVMM/Hyper-V. For more information on how to deploy the connector.


3. Configure the connector:
Go to the the IP address of the connector's VM that you deployed and complete the setup wizard. For more information on how to configure the connector.

## For Simple Data Migration:
### Storage Gateway
### Snowball (Simple, Edge and Snowmobile)


## Tools on marketplace to help you out:
* ATAmotion
* CloudEndure Live Migration
* Racemi DynaCenter