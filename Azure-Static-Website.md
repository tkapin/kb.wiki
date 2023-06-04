This article describes creation of an Azure static website with a custom domain backed up by Azure DNS Zone and Azure CDN provided HTTPS certificates.

# Azure Static Website

Azure storage (v2) supports hosing a static website off of a blob storage.

## Create new azure storage

1. The storage name has to be unique across the whole Azure
1. Create a new resource group for the storage (e.g., "web1-rg")
1. Set the name of the storage (e.g., "web1tkdev")
1. Select region (e.g., "Europe (West Europe)")
1. Keep everything on default, optionally removing `Enable soft delete` for blobs, containers and file shares
1. Create the storage

## Enable the static website

1. Navigate to the storage resource
1. Select "Static website"
1. Select "Enable"
1. Specify "Index document name" to "index.html"
1. Optionally, specify "Error document name" to "error.html"

## Upload the content

Content can be uploaded either via the Azure Web UI, or the Azure CLI. To enable uploading content through the Azure CLI, set the access control first.

1. Navigate to Access Control (IAM)
1. Select "Role assignments" tab
1. Click on "Add" and select "Add role assignment" from the dropdown
1. Select "Storage Blob Data Contributor" from the built-in roles and click "Next"
1. Click "+ Select Members" and select your identity
1. Process to "Review + assign"

The static website content is stored in the `$web` blob. To upload content to this blob from the CLI, run

```powershell
az storage blob upload-batch --account-name $azStorageName -d '$web' -s $contentPath --pattern '*' --overwrite --validate-content --auth-mode login
```

# CDN Entry

To host the static website with a custom domain with HTTPS support, the easiest way is to use Azure CDN to manage the SSL certificates.

1. Navigate to the storage resource
1. Select "Azure CDN"
1. Use existing CDN presuming you have one (or create new)
1. Fill in the "CDN endpoint name" (has to be unique across the `.azureedge.net` domain
    1. As convention, use your custom domain you want to use, replacing dots with hyphens
1. [Important] From the "Origin hostname" dropdown, select the "(Static website)" instead of the "(Blob)" option 
1. Create

At this point, the static website will be accessible on the address specified in the "CDN endpoint name" above (ending in `.azureedge.net`).

# DNS Entry

