```
#Install Azure Powershell
Install-Module -Name Az -Verbose -AllowClobber -Force
#Install Azure CLI as shown below
$ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi; Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'; rm .\AzureCLI.msi

#The line below Installs chocolately.
#Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
#Use chocolately to install kubectl as shown below
#choco install kubernetes-cli
#or
#You can install kubectl without chocloatey as below...
Install-AzAksKubectl
$env:Path += "C:\Users\admin001\.azure-kubectl;"
#Need to install the cli below as this contains the kubelogin #Use kubelogin  For non interactive SP login
az aks install-cli
$env:path += 'C:\Users\admin001\.azure-kubelogin'
#command below gets credentials for the AKS and stores in a local file (a warning is displayed)
az aks get-credentials --name "akspoc1" --resource-group "akspoc-aks-dev-rg-001" --overwrite-existing
kubelogin convert-kubeconfig -l spn
$env:AAD_SERVICE_PRINCIPAL_CLIENT_ID="xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
$env:AAD_SERVICE_PRINCIPAL_CLIENT_SECRET="xxxxxxxxxxxxxxxxxxxxxxxxxxx"
kubectl get services 
kubectl get nodes
```