# Data pipeline project:
# Steps of the framework with implementation:

Using Amazon kinesis firehose to load api data into AWS. The delivery stream load the data into the delivery stream and route it to S3.Behind the scenes, Kinesis Firehose take care of all of the monitoring, scaling, and data management.

First, one kinesis firehose stream needs to be created on aws.
Now, for accessing firehose, I have added below iam roles to access kinesis firehose on my EC2 instance as I am using python code for data ingestion.
To put records into s3 bucket, I have created one bucket with public access to put records from external source in this case.
I have created a bucket in us east region and the name of the bucket is aws.storage.project which is the destination of the data from best buy api.

Since the record is large and kinesis firehose data stream can not contain data larger than 500 records where each record in the request can be as large as 1,000 KB (before 64-bit encoding), hence I am sending the data into batches of 500 records into the data stream.

Once the data is delivered to s3, we can see the data in s3 bucket. 

