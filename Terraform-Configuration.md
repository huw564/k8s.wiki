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