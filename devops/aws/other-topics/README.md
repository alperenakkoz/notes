# Other AWS Topics

## Edge, Hybrid & Specialized Compute

* **AWS Local Zones**: Places AWS compute, storage, and database services closer to end users in metropolitan areas for single-digit millisecond latency. ([Docs](https://aws.amazon.com/about-aws/global-infrastructure/localzones/))
* **AWS Wavelength**: Embeds AWS compute and storage inside telecom providers' 5G networks for ultra-low-latency mobile and edge applications. ([Docs](https://aws.amazon.com/wavelength/))
* **AWS Outposts Family**: Extends AWS-managed hardware and services directly on-premises for consistent hybrid cloud operations. ([Docs](https://aws.amazon.com/outposts/))
* **AWS Ground Station**: Fully managed service for controlling satellites and ingesting satellite data directly into AWS. ([Docs](https://aws.amazon.com/ground-station/))

## Data Streaming & Transfer

* **Amazon Kinesis**: Collects, processes, and analyzes real-time video and data streams at scale (pair with **Amazon Data Firehose**, formerly Kinesis Data Firehose, for serverless delivery to S3/Redshift/OpenSearch). ([Docs](https://aws.amazon.com/kinesis/))
* **AWS Snowball Edge**: Rugged, secure physical appliances for offline data migration (terabytes to petabytes) and edge computing when network transfer is impractical. *(Note: **AWS Snowmobile** was discontinued in 2024 and **AWS Snowcone** has been phased out; AWS recommends **AWS DataSync** and **AWS Direct Connect** for large online transfers.)* ([Snowball Edge Docs](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html))
* **AWS Storage Gateway**: Hybrid cloud storage service giving on-premises applications seamless access to AWS cloud storage (File, Volume, and Tape Gateways). ([Docs](https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html))
* **AWS DataSync**: Automated online data transfer service for moving large datasets between on-premises storage and AWS storage services (S3, EFS, FSx). ([Docs](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html))
* **AWS Application Migration Service (MGN)**: Automates lift-and-shift (*rehost*) migrations of physical, virtual, or cloud servers to Amazon EC2 with minimal downtime. ([Docs](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html))

## Security, Governance & Compliance

* **Amazon Macie**: Data security service that uses machine learning and pattern matching to discover and protect sensitive data (such as PII) stored in Amazon S3 buckets. ([Docs](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html))
* **AWS Config**: Tracks AWS resource inventory, records configuration history, and evaluates compliance against desired rules. ([Docs](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html))
* **AWS Security Hub**: Aggregates security findings across AWS services and checks your environment against security standards (e.g., CIS, AWS Foundational Security Best Practices). ([Docs](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html))
* **AWS Control Tower**: Sets up, governs, and manages a secure, compliant multi-account AWS Landing Zone using guardrails. ([Docs](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html))
* **AWS Service Catalog**: Enables IT administrators to create, govern, and distribute portfolios of approved CloudFormation-based IT products for self-service provisioning. ([Docs](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/introduction.html))
* **AWS Proton**: Automated infrastructure provisioning and deployment management for container and serverless applications using standardized templates. *(Listed in SAA-C03 in-scope services; note that AWS ended service support for AWS Proton in October 2026.)*
