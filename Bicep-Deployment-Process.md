To deploy Bicep template files from Octopus Deploy to Azure we need to package them inside a ZIP file.  Once in a ZIP file we can upload them into the Octopus Library and call them during the deployment process. 

# Create Azure Resource Group
As with any deployment of resources to Azure we need to start with the creation of an Azure resource group. 

We use the following command: 

`az group create -l $location -n $resourcegroupname`

We pull in variables from the Octopus Variable library. 

# Deploy Bicep instructions
To deploy the Bicep modules and template file we use an Azure Script step within an Octopus Runbook. 

We associate the ZIP file that we created with our Bicep files. 
And run the following three lines: 

* This references the ZIP file:

`$filePath = $OctopusParameters["Octopus.Action.Package[OctoBicepFiles].ExtractedPath"]`

* This changes directory:

`cd $filePath`

* This the Bicep deployment command, where we references the Bicep file and parameters.  We are calling variables that are stored within the Octopus variable library:

`az deployment group create --resource-group $AzureResourceGroup --template-file octopetshop.bicep --parameters buildNumber=$buildNumber planName=$planName planSku=$planSku productwebSiteName=$productwebSiteName shoppingwebSiteName=$shoppingwebSiteName frontwebSiteName=$frontwebSiteName startFWIpAddress=$startFWIpAddress endFWIpAddress=$endFWIpAddress databaseName=$databaseName sqlServerName=$sqlServerName sqlAdministratorLogin=$sqlAdministratorLogin sqlAdministratorLoginPassword=$sqlAdministratorLoginPassword `
