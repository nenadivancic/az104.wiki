NETWORK
* za kreirati VNET i Subnet
az network vnet create --name VNET2 --resource-group network --address-prefix 10.2.0.0/16 --subnet-name aplikacija --subnet-prefix 10.2.11.0/24 --subscription "Azure subscription 1"

* kreiranje samo Subnet-a
az network vnet subnet create --name mgmt --resource-group network --vnet-name VNET1 --address-prefix 10.1.10.0/24 --subscription "Azure subscription 1"

RAZNO
* popis podržanih verzija usluge Azure Kubernetes u regiji East US i WestEurope
az aks get-versions --location eastus --out table
az aks get-versions --location westeurope --output table

STORAGE ACCOUNT
* pokušaj pristupa na Storage Account
az storage container list  --account-name datastorage2412

* kreiranje containera
az storage container create  --name containerishod2  --account-name datastorage2412  --public-access blob