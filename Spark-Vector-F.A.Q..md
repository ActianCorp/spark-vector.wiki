## Frequently asked questions

**Q:  What is the API spark-vector implements?**

A: The Spark-Vector connector implements the SparkSQL DataSource API. The [Vector Relation](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.sql.VectorRelation$) is defined on a per Vector table basis and it extends Spark's [BaseRelation](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.BaseRelation) with insert capability (trait [InsertableRelation](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.InsertableRelation)) and is able to push down predicates (implementing the [PrunedFilteredScan](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.PrunedFilteredScan) trait). Main methods implemented:
* `schema` returns the datatypes of the `VectorRelation` and it does so by contacting Vector via a JDBC connection and issuing a dummy query on the table to obtain the column datatypes (something very similar to `JDBCRDD`'s [resolveTable](https://github.com/apache/spark/blob/5a4b11a901703464b9261dea0642d80cf8d4856c/sql/core/src/main/scala/org/apache/spark/sql/execution/datasources/jdbc/JDBCRDD.scala#L121) method).
* `insert`: Constructs an [InsertRDD](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.writer.InsertRDD) that has as a parent the given DataFrame's RDD (to be loaded) and then submits the job that starts loading the RDD data from Spark into Vector. More details [here](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.writer.package)
* `buildScan` Constructs a [ScanRDD](http://actiancorp.github.io/spark-vector/#com.actian.spark_vector.reader.ScanRDD) that will contact Vector via a JDBC connection and submit a select statement (possibly with additional predicates) to Vector of which results are consumed when the job is executed, either by using the same connection (in `0.1.x` branch) or multiple `DataStreams` in parallel.

**Q: When does spark-vector actually connect to Vector? Is it when we register the temporary table? What happens at that point?**

A: Spark-Vector connects to Vector:
* on the driver, when the register temporary table statement is submitted, so that it can obtain the schema (column data types) for the `VectorRelation`. It does so via JDBC inside a single-use transaction.
* on the driver, when inserting data into Vector, Spark-Vector first contacts Vector via JDBC to inform it that it needs to be prepared to load data into the specified table. Using the same transaction, it obtains the needed information (authentication roles and hostnames and port # of Vector worker nodes) to start loading.
* the Spark executors that process some piece of the `InsertRDD` will open a socket connection to `Vector` worker nodes based on the information obtained by the driver
* sequential unload in `0.1.x`: when unloading data out of Vector, the Spark executor processing the `ScanRDD` will connect via JDBC to the Vector leader node, issue a SQL select statement, and consume its results through the same connection.
* parallel unload in `0.2.x` and `master`: when unloading data out of Vector, the Spark executor processing the `ScanRDD`s will connect via JDBC to the Vector leader node, issue a SQL select statement, and then spawn other executors to consume its results through multiple `DataStreams` in parallel.

**Q: How does the transactional model look like? Do we start a new transaction and commit every time we execute a SQL or Dataframe operation on a Vector data source? Do we keep a connection open in between operations? Is there a transaction open in between operations?**

A: We start a new transaction and commit every time we execute an operation.

**Q: What determines the number of data streams and the level of parallelism? We have a number of Spark executors that can be fixed on the command line, or automatically determined (I think, when using YARN, right?). We have a number of nodes and we have a number of partitions. How do these variables interact and what determines the level of parallelism in the end?**

A: Number of executors `E` is determined by Spark (indeed either statically assigned or after negotiation with Yarn). When trying to load to a partitioned table with `P` partitions on `N` Vector workers/nodes with a `MPL`(Vector maximum parallelism level) we will allocate a number of `D` Vector datastreams where `D` is >= `P` and if `P` <= `MPL` then `D` is also <= `MPL`. The value is determined depending on the load on Vector (empty system = MAX(`MPL`, `P`), loaded system = `P`). `D` is also the number of `InsertRDD` partitions and, consequently, the number of tasks that Spark will execute (at the last stage) to load data into `Vector`. These `D` tasks are allocated to the `E` executors with locality preference. Note that it is possible that not all `D` tasks are run at the same time if `D` > `E`.

**Q: How does the predicate pushdown currently work? Is it Catalyst who figures it out and makes the lists of columns/predicates? Who generates the WHERE (or the complete SQL query, for that matter) that we send over JDBC to Vector?**

A: The list of columns/predicates is indeed figured out by the catalyst and in `VectorRelation`'s buildScan method these columns/[filter](https://spark.apache.org/docs/1.5.1/api/scala/index.html#org.apache.spark.sql.sources.Filter)s are used to generate the appropriate Vector [select statement](https://github.com/ActianCorp/spark-vector/blob/master/src/main/scala/com/actian/spark_vector/sql/VectorRelation.scala#L60)
 

