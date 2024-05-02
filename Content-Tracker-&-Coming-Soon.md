This document details the schemas used to manage the `Content Tracker & Coming Soon` product data. During the delivery process, a specific S3 Bucket is created for each client. In each of these buckets, we have a main folder containing files in JSONL format. This folder is named `ContentTracker` and `ComingSoon`. Additionally, within this folder, there is a subfolder named `latest`.

# Document Structure
This document is organized into the following sections:

- [**File Description**](#file-description)
- [**Table Visualization & Data Relationships**](#table-visualization--data-relationships)

# Details of the S3 Buckets
Each client receives an S3 Bucket where data is organized into specific folders to ensure efficient management and quick access. The folder names reflect the types of data they contain, facilitating the identification and specific processing of each data set:

### Example
- `s3://bucket-client/ContentTracker`
- `s3://bucket-client/ComingSoon`

This folder contains a `latest` subfolder, which is periodically updated with the latest available snapshot, ensuring that customers always have access to the latest information.

### Update frequency and scope
- The update of data in S3 Bucket is weekly. 

🚀 You can get a weekly updated demo by connecting to the following Bucket `s3://bb-media-data/content-tracker-coming-soon/` using AWS CLI or any software and the endpoint parameter `--endpoint https://nyc3.digitaloceanspaces.com`.

>**Command example** `aws s3 --endpoint https://nyc3.digitaloceanspaces.com cp s3://bb-media-data/content-tracker-coming-soon/ /Demo/BB-Media --recursive`

# File Description
We provide a detailed description of the files contained in the `Content Tracker & Coming Soon` folder, explaining the structure and type of data handled by each one. If you wish to see the schemas in YAML, [click here](https://github.com/BB-Media-IT/Data-Hub/tree/main/Content%20Tracker%20%26%20Coming%20Soon).


# Table Visualization & Data Relationships
We include tables to clearly visualize the relationships and key fields in each JSONL file and analyze how the various files interrelate to provide a complete view of the overall `Content Tracker & Coming Soon` product data model.
