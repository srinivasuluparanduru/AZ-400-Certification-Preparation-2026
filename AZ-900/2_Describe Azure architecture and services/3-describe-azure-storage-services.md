Learning objectives

- Compare Azure storage services
- Describe storage tiers
- Describe redundancy options
- Describe storage account options and storage types
- Identify options for moving files, including AzCopy, Azure Storage Explorer, and Azure File Sync
- Describe migration options, including Azure Migrate and Azure Data Box

Storage service	Endpoint
###############################
Blob Storage	https://<storage-account-name>.blob.core.windows.net
Data Lake Storage Gen2	https://<storage-account-name>.dfs.core.windows.net
Azure Files	https://<storage-account-name>.file.core.windows.net
Queue Storage	https://<storage-account-name>.queue.core.windows.net
Table Storage	https://<storage-account-name>.table.core.windows.net


Storage Types:
1. Hot Storage - Accessed frequently
2. Cold Storage - Accessed infrequently and store atleast 30 days 
3. Archive - Accessed rarely and stored for 180 days such as long term backup


Describe Azure storage services

The Azure Storage platform includes the following data services:

Azure Blobs: A massively scalable object store for text and binary data. Also includes support for big data analytics through Data Lake Storage Gen2.
Azure Files: Managed file shares for cloud or on-premises deployments.
Azure Queues: A messaging store for reliable messaging between application components.
Azure Disks: Block-level storage volumes for Azure VMs.
Azure Tables: NoSQL table option for structured, non-relational data.



Labs:

1. Exercise - Create a storage blob
https://learn.microsoft.com/en-gb/training/modules/describe-azure-storage-services/5-exercise-create-storage-blob

https://microsoftlearning.github.io/AZ-900-Microsoft-Azure-Fundamentals/Instructions/Labs/05-exercise-create-storage-blob.html


Identify Azure data migration options
#####################################
Azure Migrate: 
Azure Migrate is a service that helps you migrate from an on-premises environment to the cloud

Integrated tools
- Azure Migrate: Discovery and assessment
- Azure Migrate: Server Migration
- Data Migration Assistant
- Azure Database Migration Service
- Azure App Service migration assistant
- Azure Data Box: Use Azure Data Box products to move large amounts of offline data to Azure.

Azure Data Box
Azure Data Box is a physical migration service that helps transfer large amounts of data in a quick, inexpensive, and reliable way. The secure data transfer is accelerated by shipping you a proprietary Data Box storage device that has a maximum usable storage capacity of 80 terabytes.

Use cases
Data Box is ideally suited to transfer data sizes larger than 40 TBs in scenarios with no to limited network connectivity. The data movement can be one-time, periodic, or an initial bulk data transfer followed by periodic transfers.

Identify Azure file movement options
###############################################
AzCopy
AzCopy is a command-line utility that you can use to copy blobs or files to or from your storage account. With AzCopy, you can upload files, download files, copy files between storage accounts, and even synchronize files. AzCopy can even be configured to work with other cloud providers to help move files back and forth between clouds.


Azure Storage Explorer
Azure Storage Explorer is a standalone app that provides a graphical interface to manage files and blobs in your Azure Storage Account

Azure File Sync
Azure File Sync is a tool that lets you centralize your file shares in Azure Files and keep the flexibility, performance, and compatibility of a Windows file server. It’s almost like turning your Windows file server into a miniature content delivery network. Once you install Azure File Sync on your local Windows server, it will automatically stay bi-directionally synced with your files in Azure.




1. Which tool automatically keeps files between an on-premises Windows server and an Azure cloud environment updated?

Azure File Sync [Correct]
Azure Storage Explorer
AzCopy

2. Which storage redundancy option provides the highest degree of durability, with 16 nines of durability?

Locally redundant storage
Zone-redundant storage
Geo-zone-redundant-storage  [Correct]

3. Which Azure Storage service supports big data analytics, as well as handling text and binary data types?

Azure Blobs [Correct]   
Azure Files
Azure Disks

![Quiz](3-describe-azure-storage-services.png)


Additional resources
The following resources provide more information on topics in this module or related to this module.

- [Store data in Azure](https://learn.microsoft.com/en-us/training/paths/store-data-in-azure/) is a Microsoft Learn course that covers more information about storing data in Azure.
