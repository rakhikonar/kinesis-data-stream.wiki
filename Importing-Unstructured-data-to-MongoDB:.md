In order to put the data into mongodb there should be a connection between mongodb running on hadoop and s3 bucket. I have used boto3 to access the data in s3 .
I am accessing s3 bucket for getting the data stored by kinesis forehose data stream into s3.
Since the data is embedded json data, importing the data into two collection one with all data into one collection and another product information into another collection after flattening the embedded json data for further analysis in this case.

## 3.Extract and Transformation:
Apache Spark is a powerful processing engine designed for speed, ease of use, and analytics. Spark particularly excels when fast performance is required. MongoDB is a popular NoSQL database that enterprises rely on for real-time analytics from their operational data. The integration of Apache Spark extends analytics capabilities even further to perform real-time analytics. With Spark and MongoDB,functional applications are faster using a single database technology. MongoDB drivers to execute queries against the database, returning results to the application where additional analytics can be run using spark. I have used pyspark and programmed with scala and python to extract data from MongoDB.
There are some prerequisites in order to connect to mongoDB using scala and pyspark:

pyspark:
Mongo-spark connector
pyspark --conf "spark.mongodb.input.uri=mongodb://127.0.0.1/bestbuy_data_db.best_buy?readPreference=primaryPreferred" --conf "spark.mongodb.output.uri=mongodb://127.0.0.1/bestbuy_data_db.best_buy" --packages org.mongodb.spark:mongo-spark-connector_2.11:2.4.1
Scala version : 2.11
pyspark version:2.4.5
Adding mongo-spark-connector 'mongo-spark-connector_2.11:2.4.1' from maven repository.