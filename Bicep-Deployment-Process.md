
# Create Azure Resource Group

# Deploy Bicep instructions
To deploy the Bicep modules and template file we use an Azure Script step within an Octopus Runbook. 

We associate the ZIP file that we created with our Bicep files. 

# Process Variables
$filePath = $OctopusParameters["Octopus.Action.Package[OctoBicepFiles].ExtractedPath"]

# Change Directory to extracted package
cd $filePath

# Deploy Bicep Template
az deployment group create --resource-group $OctopusParameters["Azure.Environment.ResourceGroup.Name"] --template-file octopetshop.bicep --parameters buildNumber=$buildNumber planName=$ASPName planSku=$OctopusParameters["Azure.WebApp.Sku.Code"] productwebSiteName=$OctopusParameters["Project.ProductService.Name"] shoppingwebSiteName=$OctopusParameters["Project.ShoppingCartService.Name"] frontwebSiteName=$OctopusParameters["Project.WebApp.Name"] startFWIpAddress=$startFWIpAddress endFWIpAddress=$endFWIpAddress databaseName=$OctopusParameters["Project.Database.Name"] sqlServerName=$OctopusParameters["Azure.SQL.Server.Name"] sqlAdministratorLogin=$OctopusParameters["Azure.SQL.Server.Admin.Username"] sqlAdministratorLoginPassword=$OctopusParameters["Azure.SQL.Server.Admin.Password"]  
