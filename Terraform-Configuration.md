## Resources

**Resource Group: devops-dev-rg-001**

**Keyvault: devopsakv001** \
Standard SKU \
Default soft delete policy \
Vault access policy configured for DevOps team to have full access \
Firewall  - Public Endpoint (all networks)

**Storage Account: devopstfstg001** \
Performance: Standard \
Replication: LRS \
Default everything else \
Create "tfplancontainer" & "tfstatecontainer" containers

## Service Principal creation and RBAC

**App Registration: devops-tf-sp** \
Single-Tenant \
Remove API Permissions \
Create secret (note value) \
Assign subscription ownership \
Assign to key-vault access policy (Get for Key, Certificate & Secret)


## Add secrets to KeyVault
DevOps-PipelineSP-ID \
DevOps-PipelineSP-Secret \
SubscriptionID \
tenantid \
terraformrg \
terraformstorageaccount \
tf-storage-key \
tfplancontainer \
tfstatecontainer


## GitHub Configuration
Create a repository secret for the Service Principal connection to Azure in the repository settings using the below code, this is then used to retrieve Key Vault secrets for consumption within our actions.

```
{
    "clientId": "[clientId]",
    "clientSecret": "[clientSecret]",
    "subscriptionId": "[subscription id]",
    "tenantId": "[Azure Active Directory Tenant Id]"
}
```

## Creating a Terraform deployment

Create a new folder and deploy file in the infrastructure folder within the repository \
Create an Environment within GitHub (i.e. devops-dev-rg-001) \
Create all required secrets within the GitHub environment (i.e, tfstatename etc.) \
Create a YAML File in the "k8s/.github/workflows" directory for the action 

## Defining a YAML Release