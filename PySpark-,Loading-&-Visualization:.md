I am connecting to the Mongo database(bestbuy_data_db) and it's collections(best_buy, collection_products) using spark session.
Once the connection is established, using ReadConfig to read data from mongoDB.
#PySpark:
As mentioned above in the prerequisite section, mongo-spark connector should be added from maven libraries to create a connection between pyspark and mongo database.Following the same, I have created one connection between mongodb and spark 2.4.5 version.

##Loading:
I am using pyspark and boto3 with python to load the data into s3 in aws after processing.

##Datalake:
Creating a datalake using aws glue with s3 before analyzing the data that addresses the challenges of dealing with large volumes of heterogeneous data. This data lake allows organizations to store all their data—structured and unstructured—in one centralized repository. Because data can be stored as it is and there is no need to convert it to a predefined schema.AWS Glue crawls the used data sources and constructs a data catalog using pre-built classifiers for any data formats.
In this project, I am creating a data lake in us-east-1 region.

Athena is serverless, hence there is no infrastructure to manage.Amazon Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Athena with AWS Glue Data Catalog, allowing to create a unified metadata repository for the processed data.
I have used query to get the complete details of products in Athena.

##Visualization:
I have used Tableau for visualization as Athena provides a connection jar to connect with Tableau. It is a very good combination to visualize the data as it ensures the visualizations are taking advantage of the underlying Tableau Hyper engine, ensuring the maximize Tableau performance while minimizing AWS data lake and Athena costs. Tableau is very useful in dashboard creation as it provides feature to auto-update, data extract and job schedule as well as provides interacting dashboard feautures which helps to filter a specific data with just a click in that case we don't have to make any query changes in data lake or datawarehouse to see some particular result which is very efficient in production domain for continuous changes in data.Athena service optimizes and automates the configuration, processing, and loading of data to AWS Athena unlocking how users can return query results in Tableau.AWS Athena service simply push data from data lake and the service will automatically load it into your AWS Athena database for use in Tableau.
There is two prerequisite to establish one connection between aws athena and Tableau.

-- The below jdbc jar needs to be added in Tableau drivers.
-- One iam role should be created for aws Athena 