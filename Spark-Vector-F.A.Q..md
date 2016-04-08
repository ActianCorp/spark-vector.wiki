## Frequently asked questions

**Q:  What is the API spark-vector implements?**

A: The Spark-Vector connector implements the SparkSQL DataSource API. The [Vector Relation](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.sql.VectorRelation$) is defined on a per Vector table basis and it extends Spark's [BaseRelation](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.BaseRelation) with insert capability (trait [InsertableRelation](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.InsertableRelation)) and is able to push down predicates (implementing the [PrunedFilteredScan](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.PrunedFilteredScan) trait). Main methods implemented:
* `schema` returns the datatypes of the `VectorRelation` and it does so by contacting Vector via a JDBC connection and issuing a dummy query on the table to obtain the column datatypes (something very similar to `JDBCRDD`'s [resolveTable](https://github.com/apache/spark/blob/5a4b11a901703464b9261dea0642d80cf8d4856c/sql/core/src/main/scala/org/apache/spark/sql/execution/datasources/jdbc/JDBCRDD.scala#L121) method).
* `insert`: Constructs an [InsertRDD](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.writer.InsertRDD) that has as a parent the given DataFrame's RDD (to be loaded) and then submits the job that starts loading the RDD data from Spark into Vector. More details [here](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.writer.package)
* `buildScan` Constructs a [ScanRDD](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.reader.ScanRDD) that will contact Vector via JDBC (currently only) and submit a select statement (possibly with additional predicates) to Vector and it will consume the results when the job is executed.

**Q: When does spark-vector actually connect to Vector? Is it when we register the temporary table? What happens at that point?**

A: Spark-Vector connects to Vector:
* on the driver, when the register temporary table statement is submitted, so that it can obtain the schema (column data types) for the `VectorRelation`. It does so via JDBC inside a single-use transaction.
* on the driver, when inserting data into Vector, Spark-Vector first contacts Vector via JDBC to inform it that it needs to be prepared to load data into the specified table. Using the same transaction, it obtains the needed information (authentication roles and hostnames and port # of Vector worker nodes) to start loading.
* the Spark executors executing some piece of the `InsertRDD` will open a socket connection to `Vector` worker nodes based on the information obtained by the driver
* when unloading data out of Vector, only one Spark executor executing the `ScanRDD` will connect via JDBC to the Vector leader node and will issue a SQL select statement and consume its results.


 

