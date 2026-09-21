
1. Project Overview

Cloud File Processor is a serverless file-processing application built using AWS services. The project allows files to be uploaded to an Amazon S3 bucket, processed using an AWS Lambda function, and tracked using DynamoDB metadata.


Technology | Purpose
-- | --
Amazon S3 | Stores uploaded files
AWS Lambda | Processes files automatically
DynamoDB | Stores metadata about processed files
HTML | Frontend interface
Python | Lambda/backend logic
Bash | AWS infrastructure/setup scripts


Project structure
cloud-file-processor/
│
├── Backend/
│   ├── lambdafunction.py
│   └── url.py
│
├── Frontend/
│   ├── index.html
│   └── resources.md
│
├── infra/
│   ├── bucket.sh
│   ├── policy.json
│   └── s3policy.json
│
├── bucket.sh
├── README.md
├── .gitignore
└── .gitattributes




Processing flow
A user interacts with the frontend.
A file is uploaded to Amazon S3.
The S3 event triggers the Lambda function.
Lambda processes the uploaded file.
Processing information is recorded in DynamoDB.
The processed file remains available in S3.
Metadata can be used to track the processing history.
