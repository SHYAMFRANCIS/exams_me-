# Big Data Analytics — Unit IV & Unit V
## Complete 15-Mark Exam Study Material

> **Source-of-Truth:** This material is exhaustively extracted and restructured from:
> 1. `unit-4 notes.pdf` (58 pages, 119,122 chars) — Unit IV Hadoop Ecosystem
> 2. `UNIT V HADOOP RELATED TOOLS (1).docx` (1,357 paras) — Overlapping Unit IV detailed notes
> 3. `unit 5 bda simple notes.docx` (2,953 paras, 15 tables) — Unit V Streaming & Real-Time
> Local extraction via PyMuPDF + python-docx. No provider-side PDF parsing was used.

---

## How to Use This Material

1.  **15-Mark Questions (Q1–Q18)** are the core. Each answer is structured to be copied as a 4–6 page handwritten answer: Introduction → Definition → Architecture (Mermaid) → Working → Detailed Explanation → Example → Advantages/Limitations → Applications → Diagram → Conclusion → Quick Revision Box.
2.  **Priority Tags:** 🔥 VERY HIGH | ⭐ HIGH | ○ MEDIUM — Focus Tier 1 first.
3.  **Mermaid Diagrams** are exam-reproducible. Practice drawing them within 2 minutes.
4.  **Quick Revision Box** at the end of each question is for last-night revision.
5.  **Complete Source Coverage** after Q18 guarantees nothing exam-relevant was discarded.
6.  **Final Revision Material** gives One-Day, 2-Hour plans and keyword lists.

---

# UNIT IV — HADOOP ECOSYSTEM AND RELATED TOOLS

---

# Q1. Explain HBase in Detail — Architecture, Features, Data Model, Implementation, Clients, Examples, Praxis and Applications 🔥 VERY HIGH PRIORITY

## 1. Introduction
Apache HBase is the Hadoop database. Traditional RDBMS cannot handle petabyte-scale sparse data with low-latency random read/write. HDFS is excellent for batch scans but not for real-time point lookups. HBase, modeled after Google's Bigtable, provides a distributed, column-oriented NoSQL store directly on top of HDFS, giving Hadoop both batch (MapReduce/Spark) and real-time access. It is the backbone for time-series, IoT, and sensor workloads where latency matters.

## 2. Definition
**HBase** is an open-source, distributed, non-relational, scalable NoSQL database built on top of Apache Hadoop and HDFS. It provides real-time read and write access to large datasets containing massive amounts of structured or semi-structured data. It is column-family oriented, versioned, and designed for sparse tables. Query language is not SQL — filtering/scanning by row key and column value.

> Source wording retained: *"HBase is modeled after Google's Bigtable and is often used for applications that require low-latency access to vast amounts of data."*

## 3. Need / Purpose
1.  **Low-latency random access:** HDFS alone cannot do millisecond random reads/writes.
2.  **Sparse data:** RDBMS wastes space on NULLs; HBase stores only non-empty cells.
3.  **Massive scale:** Horizontal scalability by adding RegionServers.
4.  **Integration:** Works natively with Hadoop ecosystem — Hive, Pig, MapReduce, Spark.
5.  **Versioning:** Keep multiple timestamped versions of a cell historically.
6.  **Use cases:** Time-series, IoT, sensor data, real-time analytics.

## 4. Key Concepts
| Concept | Meaning (Source) |
|---|---|
| Table | Collection of rows, sparse, no fixed schema |
| Row Key | Unique identifier per row, lexicographically sorted |
| Column Family | Group of related columns, defined at table creation, immutable count after creation |
| Column Qualifier | Actual column name inside family |
| Cell | Row Key + Column Family + Qualifier + Timestamp + Value |
| Version | Timestamped value per cell |
| Region | Contiguous row-key range of a table, unit of distribution |

## 5. Architecture

```mermaid
flowchart TD
    C[Client - Java API / Shell / REST / Thrift] --> M[HMaster - DDL, Assignment, Balancing]
    C --> Z[ZooKeeper - Coordination, Meta, Active Master Election]
    M --> Z
    RS1[RegionServer 1 - Regions + WAL + BlockCache + MemStore] --> HDFS[(HDFS - HFiles)]
    RS2[RegionServer 2] --> HDFS
    RS3[RegionServer N] --> HDFS
    Z --> RS1
    Z --> RS2
    Z --> RS3
    M -. Manages .-> RS1
    M -. Manages .-> RS2
```

**Text fallback:** Client → ZooKeeper → HMaster → RegionServers → HDFS. HMaster is metadata/management, not data path. RegionServer hosts Regions. ZooKeeper tracks live servers and -ROOT/META location. HDFS stores HFiles.

### 5.1 HMaster
- Handles DDL (create/delete tables), assigns Regions to RegionServers, balances load, handles failover. Does not serve data.

### 5.2 RegionServer
- Serves client read/write, manages Regions, WAL (Write Ahead Log), MemStore (in-memory), BlockCache, HFiles on HDFS. Splits Regions when threshold exceeded.

### 5.3 ZooKeeper
- Distributed coordination, keeps cluster state, active Master election, RegionServer liveness, meta table location. Source explicitly mentions: *"HBase has several daemons, including the HMaster, RegionServers, and ZooKeeper"* (hbase-site.xml → quorum).

### 5.4 HDFS Integration
- All data persisted as HFiles on HDFS. Replication and fault tolerance inherited from HDFS. Integrates with Hadoop ecosystem: Hive, MapReduce, Spark can read/write HBase.

## 6. Features (Source 4.1.1 / 5.1.1)
1.  **Column-Family Based Storage:** Rows + Column Families → multiple columns → multiple versions. Efficient sparse storage.
2.  **Linear Scalability:** Add nodes horizontally.
3.  **High Availability:** Replication across nodes; on failure retrieve from replica.
4.  **Consistency:** Source states *eventual consistency* — *"all read and write operations are guaranteed to eventually return the most recent data. However, it may not be immediately consistent across all nodes."* (Note: Strong consistency per row level is actual HBase behavior — preserve source wording for exam).
5.  **Fault Tolerance:** Replication + redistribution of Regions.
6.  **Data Model:** Column-oriented, sorted by Row Key, efficient range scans.
7.  **Hadoop Ecosystem Integration:** HDFS, Hive, MapReduce, Spark.

## 7. Working / Workflow (Implementation Steps — Source 4.3)
1.  **Set Up Hadoop Cluster:** Install Hadoop on each node, configure HDFS, ensure running.
2.  **Install HBase:** Download latest from Apache site, extract on each node.
3.  **Configure HBase:** Edit `hbase-site.xml`, `hbase-env.sh`, `hbase-default.xml` → ZooKeeper quorum, HDFS data directory.
4.  **Start Services:** Start HMaster, RegionServers, ZooKeeper.
5.  **Design Data Model:** Tables, Row Keys, Column Families, Columns per access patterns.
6.  **Create Tables:** Via Shell or API specifying families.
7.  **Interact via Clients:** Shell for quick, API for programmatic CRUD/scan.
8.  **Monitor & Maintain:** Region splitting, Compaction (minor/major), metrics.
9.  **Backup & Disaster Recovery:** HDFS snapshot or external backup.

## 8. Data Model (Summary — detailed in Q2)
Table → Row Key → Column Family → Column Qualifier → Timestamp → Cell → Region. Sparse, lexicographic order, versioned.

## 9. HBase Clients (Source 4.3.1)
| Client | Use |
|---|---|
| **Java API** | Primary, comprehensive (create, put, get, scan, admin) |
| **HBase Shell** | CLI, `create`, `put`, `get`, `scan`, `disable`/`drop`, quick testing |
| **REST API** | HTTP GET/PUT/POST/DELETE + JSON/XML, web/mobile |
| **Thrift API** | Cross-language (Python, Ruby, C++) via Thrift |
| **Async API** | Non-blocking Java client, high-performance concurrent |
| **MapReduce Integration** | MapReduce jobs read/write HBase |
| **Spark Integration** | Spark direct HBase read/write for real-time analytics |

## 10. Commands / Syntax / Code

**Shell:**
```sql
create 'my_table', 'cf1', 'cf2'
put 'my_table', 'row1', 'cf1:col1', 'value1'
get 'my_table', 'row1'
scan 'my_table', {STARTROW => 'row1', STOPROW => 'row3'}
disable 'my_table'
drop 'my_table'
describe 'my_table'
```

**Java API (Source 5.4.1/5.4.2/5.4.3):**
```java
// Init
org.apache.hadoop.conf.Configuration config = HBaseConfiguration.create();
Connection connection = ConnectionFactory.createConnection(config);

// Create & Put
TableName tableName = TableName.valueOf("my_table");
Table table = connection.getTable(tableName);
Put put1 = new Put("row1".getBytes());
put1.addColumn("cf1".getBytes(), "col1".getBytes(), "value1".getBytes());
table.put(put1);

// Get
Get get = new Get("row1".getBytes());
Result result = table.get(get);
byte[] value = result.getValue("cf1".getBytes(), "col1".getBytes());

// Scan
Scan scan = new Scan();
scan.withStartRow(Bytes.toBytes("row1"));
scan.withStopRow(Bytes.toBytes("row3"));
ResultScanner scanner = table.getScanner(scan);
for (Result r : scanner) { /* ... */ }
scanner.close();
table.close();
connection.close();
```

## 11. Worked Example — Logical Table

| Row Key | cf:personal:name | cf:personal:city | cf:sales:amount | cf:sales:ts |
|---|---|---|---|---|
| 001 | Alice | Chicago | 100 | t1=500, t2=520 |
| 002 | Bob | null (sparse, no cell) | 200 | t1=200 |

Query: `scan 'sales', {COLUMNS=>'cf:sales:amount', LIMIT=>2}` retrieves range sorted by row key.

## 12. Praxis (Source 5.5)
- Data Modeling: Row key design, family layout per access patterns.
- Table Creation & Management: Shell/Java API.
- Data Ingestion: Bulk Load, Kafka + Kafka Connector real-time ingest.
- Data Retrieval: CRUD by row key/family/qualifier.
- Secondary Indexing: Coprocessors or external index.
- Versioning: Timestamps for historical tracking.
- Bulk/Incremental Processing: Hadoop/Spark integration.
- Fault Tolerance & Replication: Replication across regions/nodes.

## 13. Advantages
- Real-time low-latency random read/write, linear scale, high availability, sparse efficiency, versioning, strong Hadoop integration.

## 14. Limitations
- Not SQL, no transactions/row-level updates (source semantics), eventual consistency per source description, complex ops, not ideal for ad-hoc joins/aggregations (use Hive/Spark), region hotspot if bad row-key design.

## 15. Applications
Time-series, sensor/IoT, real-time analytics, fraud detection support, message archiving, recommendation backend.

## 16. Exam Diagram (Reproduce)
```
[ZooKeeper]
   |\
   | \---> HMaster (Manages)
   |        |-> RegionServer 1 [Region A,B + MemStore/WAL] -> HDFS Blocks
   |        |-> RegionServer 2 [Region C] -> HDFS
   |        |-> RegionServer N
   +---> Client consults META -> direct to RegionServer for data
```

## 17. 15-Mark Answer Writing Sequence
Definition → Need → Features (7) → Architecture (HMaster/RS/ZK/HDFS + Diagram) → Data Model (Table→Region + Cell) → Implementation (9 steps) → Clients (table) → Java Example → Praxis → Applications → Advantages/Limitations → Conclusion

## 18. Conclusion
HBase completes Hadoop by adding random real-time access over HDFS's batch storage, using column-family, versioned, region-distributed model with master-slave-ZooKeeper architecture and rich client ecosystem.

## 19. Quick Revision Box
**Keywords:** Column Family, Row Key, Cell, Version/Timestamp, Region, HMaster, RegionServer, ZooKeeper, HFile, WAL, MemStore, HBase Shell, REST/Thrift
**5 Points:** Sparse column-oriented | Lexicographic row order | Region = distribution unit | HMaster manages, RegionServer serves | HDFS persistence
**Commands:** `create`, `put`, `get`, `scan`, `disable`/`drop`
**Diagram:** Client→ZK→HMaster→RS→HDFS

---

# Q2. HBase Data Model in Detail — Storage, Organization, Distribution, Versioning & Retrieval 🔥 VERY HIGH PRIORITY

## 1. Introduction
Data model determines performance in HBase. Unlike RDBMS tables with fixed schema and rows × columns, HBase tables are sparse, versioned, and lexicographically ordered maps. Understanding Table→Row→Family→Qualifier→Cell→Timestamp→Region is mandatory to design row keys and retrieval patterns that avoid hotspotting and full scans.

## 2. Definition
HBase data model is a **sparse, distributed, persistent, multi-dimensional sorted map** indexed by `(Row Key, Column Family, Column Qualifier, Timestamp) → Value`. Model is column-family based, not row/column.

## 3. Need / Purpose
Efficient sparse storage, fast range scans, version history, horizontal distribution.

## 4. Components (Source 4.2.1)

### Table
- One or more per database, unique name, sparse (rows can have different columns), no fixed schema, add columns on fly.

### Row & Row Key
- Row uniquely identified by Row Key (string/binary). Sorted lexicographically. Design is crucial — hotspot if sequential/monotonic, salt/hash to distribute.

### Column Family
- Group of related columns. Must be defined at creation, cannot change count after. All rows share same families but not same columns. Stored together on disk (locality).

### Column Qualifier (Column)
- Unique name inside family, dynamic per row. Addressed as `family:qualifier` e.g., `cf1:col1`.

### Versions & Timestamp
- Each cell can have multiple timestamped versions. Default keeps most recent; configurable to keep N. Historical tracking.

### Cell
- Basic storage unit: `Row Key + CF + Qualifier + Timestamp + Value`. Also called cell address/key.

### Region
- Contiguous row-key range, subset of table, stored on one RegionServer. Unit of scalability & distribution. Splits dynamically when grows, evenly distributes.

```mermaid
flowchart TD
    T[Table: employees] --> R1[Region: rowkeys 0-500 on RS1]
    T --> R2[Region: rowkeys 501-1000 on RS2]
    R1 --> RK1[RowKey 001 -> CF personal {name:Alice, city:Chi} + CF sales {amount:100 @ t1,t2}]
    R1 --> RK2[RowKey 002 -> CF personal {name:Bob} - sparse no city]
    R2 --> RK3[RowKey 800 -> ...]
    RK1 --> C[Cell: 001 / personal:name / t2 -> Alice]
    RK1 --> V[Versions: t1=500, t2=520]
```

## 5. Organization & Storage
- **Sparse:** `NULL` not stored — no cell.
- **Lexicographical ordering:** Enables prefix and range scans: `scan withStartRow='10' stopRow='20'`.
- **Physical:** Column family data colocated; different families may be separate HFiles.
- **HFile + MemStore + WAL:** Writes go to WAL + MemStore, flush to HFile.

## 6. Distribution — Region Splitting
- Table → divide by row key range → Regions → assign to RegionServers.
- As data grows, Region splits into two halves, assigned to different servers → uniform distribution.
- HMaster balances Regions.

## 7. Retrieval
- **Get:** Point lookup by exact Row Key: `Get('row1')`.
- **Range Scan:** `Scan(startRow, stopRow)` — efficient due to sorted order.
- **Filter:** Column value filters, prefix filter.
- **Version retrieval:** `get.setMaxVersions(n)` or `get.setTimestamp(t)`.

**Example logical table (Exam):**
```
RowKey | Info:name | Info:city | Sales:amount@ts
rk001 | Alice | Chicago | 100@t1, 520@t2
rk002 | Bob   | ---     | 200@t1
```
Query: Retrieve latest sales for rk001 → `get 'tab','rk001',{COLUMN=>'Sales:amount', VERSIONS=>1}` → 520.

## 8. Design Guidelines (Row-Key)
- Keep short, hash/salt if sequential, promote most queried prefix, avoid monotonic timestamp as leading key.

## 9. Advantages vs RDBMS Model
- Schema flexibility, sparse efficiency, versioning, sorted range scan, scale-out.

## 10. Exam Diagram (Logical → Physical)
```
Logical: Table -> RowKey -> Family:Qualifier -> {ts1:val1, ts2:val2}
Physical: Region [rowKeyA - rowKeyZ] -> RegionServer -> HDFS HFiles (CF partitioned)
         Client -> META -> RegionServer (direct)
```

## 11. Answer Sequence
Definition → Components (Table→Region with diagram) → Sparse & Sorting → Versions/Cell → Distribution/Splitting → Retrieval (Get/Scan) → Example Table → Conclusion

## 12. Conclusion
Column-family + versioned + region-distributed model gives HBase sparse efficiency and scale while maintaining fast row-key based retrieval.

## 13. Quick Revision Box
**Keywords:** Table sparse, Row Key lexicographic, CF static, Qualifier dynamic, Cell, Timestamp/version, Region/split
**Example row:** `row1 / cf1:col1 / t1 -> value1`
**Retrieval:** Get vs Scan vs Filter

---

# Q3. HBase Implementation and HBase Clients with Examples ⭐ HIGH PRIORITY

## 1. Introduction
Knowing architecture is not enough; implementation steps and client choice decide project success.

## 2. Implementation (9 Steps — Repeat from Q1.7 with emphasis)
See Q1 Section 7. Add details:
- **Configuration files:** `hbase-site.xml` (quorum, rootdir), `hbase-env.sh` (heap, JAVA_HOME).
- **Startup:** `start-hbase.sh` → Master + RegionServers.
- **Verification:** `hbase shell` → `status 'detailed'`, Web UI 16010.
- **Maintenance:** `major_compact`, `split`, snapshot.

## 3. Clients Detailed

| Client | Language | When to Use | Example Op |
|---|---|---|---|
| Java API | Java | Production app | Put/Get/Scan/Table Admin |
| Shell | — | Prototyping, admin | `create`, `put` |
| REST | Any (HTTP) | Web/mobile | `curl -X PUT http://host:8080/table/row` |
| Thrift | Python/Ruby/C++ | Cross-lang | `client.put()` |
| Async | Java async | High concurrency | `CompletableFuture<Result>` |
| MapReduce | Java | Batch ETL | TableMapper/TableReducer |
| Spark | Scala/Python | Real-time | `newAPIHadoopRDD` / `saveAsNewAPIHadoopDataset` |

## 4. Code Examples
Reuse Q1 Section 10. Add Shell bulk:
```bash
hbase shell
create 'emp', 'personal', 'professional'
put 'emp', '1', 'personal:name', 'Alice'
put 'emp', '1', 'personal:city', 'Chicago'
put 'emp', '1', 'professional:salary', '80000'
scan 'emp'
```

**MapReduce (conceptual):**
```java
TableMapReduceUtil.initTableMapperJob("my_table", scan, Mapper.class, ...);
```

**Spark (conceptual):**
```scala
val hbaseConf = HBaseConfiguration.create()
val rdd = sc.newAPIHadoopRDD(hbaseConf, classOf[TableInputFormat], ...)
```

## 5. CRUD + Scan Summary
Create → Put, Read → Get/Scan, Update → Put (new version), Delete → Delete, Scan → Range.

## 6. Monitoring
Metrics via HMaster UI, RegionServer UI, ZooKeeper `hbck`.

## 7. Quick Revision Box
**Sequence:** Hadoop check → Install → Configure XML → Start daemons → Design model → Create table → Client CRUD → Monitor → Backup

---

# Q4. Apache Pig and Pig Latin — Parallel Dataflow Language 🔥 VERY HIGH PRIORITY

## 1. Introduction
Writing raw MapReduce Java for every ETL job is verbose (150 lines for 10-line Pig script). Pig provides a high-level dataflow language (Pig Latin) that compiles to MapReduce jobs, letting analysts describe *how* data flows rather than low-level map/shuffle/reduce control.

## 2. Definition
**Apache Pig** is an Apache open-source platform that provides an engine for executing data flows in parallel on Hadoop. It includes language **Pig Latin** for expressing flows. Pig Latin includes operators for join, sort, filter, group etc., plus UDF extensibility.

## 3. Need / Purpose
- Simplify MapReduce programming
- Reuse standard data operations (filter, join, group) without writing Java
- Handle skew, rebalancing automatically
- Provide type system and optimization that MapReduce lacks
- Lower cost to write and maintain vs Java MapReduce (source experiment: 5 URLs top for age 18-25 example in ~8 lines vs huge Java).

## 4. Pig on Hadoop

```mermaid
flowchart TD
    P[Pig Latin Script] --> C[Pig Compiler]
    C --> MR1[MapReduce Job 1]
    C --> MR2[MapReduce Job 2]
    C --> MRN[...]
    MR1 --> HDFS[(HDFS)]
    HDFS --> MR2
    subgraph Hadoop
        HDFS
        MR[Map Shuffle Reduce]
    end
```

- **HDFS:** Distributed filesystem, block replication, Pig reads input from HDFS, stores intermediate between jobs and final output to HDFS by default.
- **MapReduce:** 3 phases — Map (per-record op), Shuffle (collect by key, distribute to reducers), Reduce (per-key group processing, write output). Pig compiles every script into 1+ MR jobs.

## 5. MapReduce Hello World — Word Count

Input `mary`:
```
Mary had a little lamb
its fleece was white as snow
...
```

Map: `emit(word,1)` per token
Shuffle: group by word
Reduce: sum counts

## 6. Pig Latin Word Count (Example 5.6-1)

```pig
-- Load input from file named mary, single field line
input = LOAD 'mary' AS (line);

-- TOKENIZE splits line into words, flatten produces one record per word
words = FOREACH input GENERATE FLATTEN(TOKENIZE(line)) AS word;

-- Group by word
grpd = GROUP words BY word;

-- Count per group
cntd = FOREACH grpd GENERATE group, COUNT(words);

-- Output to screen
DUMP cntd;
```

## 7. Pig Latin — Parallel Dataflow Language
- **Dataflow vs Control flow:** Traditional languages describe control flow; Pig Latin describes data flow. No if/for. Script describes a **DAG** where edges=data flows, nodes=operators. Can be linear or complex where multiple inputs join and split into multiple streams.

## 8. Query vs Dataflow Language
- **SQL** is declarative query: *what* question to answer, not how. Oriented around one question; multi-step needs temp tables/subqueries.
- **Pig** is procedural dataflow: *how* to process. Designed for long pipeline, no need for temp tables or inverted subqueries.

**SQL Group then Join (needs temp):**
```sql
CREATE TEMP TABLE t1 AS SELECT customer, sum(purchase) AS total FROM transactions GROUP BY customer;
SELECT customer, total, zipcode FROM t1, customer_profile WHERE t1.customer = customer_profile.customer;
```

**Pig (direct):**
```pig
txns = LOAD 'transactions' AS (customer, purchase);
grouped = GROUP txns BY customer;
total = FOREACH grouped GENERATE group, SUM(txns.purchase) AS tp;
profile = LOAD 'customer_profile' AS (customer, zipcode);
answer = JOIN total BY group, profile BY customer;
DUMP answer;
```

## 9. How Pig Differs from MapReduce
- Provides standard ops (join, filter, group, order, union...) — MapReduce only natively provides groupBy (shuffle+reduce) and indirect orderBy.
- Handles skew: Pig's join/order rebalance reducers.
- Opaque MapReduce code cannot be optimized/checked; Pig analyzes DAG and can optimize.
- MapReduce no type system; Pig has type system for early error checking.
- Much lower cost to maintain.

## 10. Operators Summary
See Q6 for detailed operator list. Core: LOAD, FOREACH, FILTER, GROUP, JOIN, ORDER BY, DISTINCT, LIMIT, SAMPLE, UNION, STORE, DUMP, etc. Coupled with UDFs.

## 11. Execution Flow
Pig Latin → Parser → Logical Plan → Optimized Logical → Physical Plan (Load, Local Rearrange, Global Rearrange, Package) → MapReduce Plan (Map, Combine, Reduce split) → Execution on cluster . `EXPLAIN` shows each stage.

## 12. Extensive Example — Top 5 URLs for age 18-25 (Example 5.6.4)

```pig
Users = LOAD 'users' AS (name, age);
Fltrd = FILTER Users BY age >= 18 AND age <= 25;
Pages = LOAD 'pages' AS (user, url);
Jnd = JOIN Fltrd BY name, Pages BY user;
Grpd = GROUP Jnd BY url;
Smmd = FOREACH Grpd GENERATE group, COUNT(Jnd) AS clicks;
Srtd = ORDER Smmd BY clicks DESC;
Top5 = LIMIT Srtd 5;
STORE Top5 INTO 'top5sites';
```
Step commentary in source retained: Load → Filter 18-25 → Load pages → Join by name → Group by url → Count → Order desc → Limit 5 → Store to HDFS.

## 13. Advantages
- High-level, concise, parallel automatically, handles skew, type-checked, optimized, UDF extensibility, HDFS integration.

## 14. Limitations
- Not for OLTP/low-latency, overhead for small data, procedural vs declarative trade-offs, Java UDFs required pre-0.8 for complex.

## 15. Applications
ETL, log processing, ad-hoc analytics, data preparation for Hive/Spark.

## 16. Diagram — Pig on Hadoop / DAG

```mermaid
flowchart LR
    A[(Input HDFS)] --> B[LOAD] --> C[FILTER] --> D[JOIN] --> E[GROUP] --> F[FOREACH COUNT] --> G[ORDER] --> H[LIMIT] --> I[(Output HDFS)]
    subgraph DAG
        B; C; D; E; F; G; H
    end
```

## 17. Answer Sequence
Definition → Need vs MapReduce → Pig on Hadoop + MapReduce phases + WordCount → Dataflow DAG concept → SQL vs Pig → Pig vs MapReduce → Operators → Top5 Example → Execution → Advantages → Diagram

## 18. Quick Revision Box
**Keywords:** Pig Latin dataflow, DAG, HDFS, Map-Shuffle-Reduce, LOAD/FOREACH/FILTER/GROUP/JOIN/ORDER/LIMIT/STORE/DUMP
**WordCount Template:** LOAD → FOREACH FLATTEN TOKENIZE → GROUP → COUNT → DUMP
**SQL vs Pig:** SQL asks what, Pig describes how
**Execution:** Pig → 1+ MR jobs

---

# Q5. Grunt Shell in Apache Pig ⭐ HIGH PRIORITY

## 1. Introduction
Grunt is Pig's interactive shell for iterative development — analogous to SQL prompt but for dataflows. It allows entering Pig Latin line-by-line with immediate syntax/semantic checking and doubles as an HDFS shell.

## 2. Definition
**Grunt** is Pig's interactive shell that enables users to enter Pig Latin interactively and interact with HDFS. Prompt `grunt>`.

## 3. Starting Grunt
```bash
pig -x local        # local mode, uses local filesystem, no cluster
pig                # cluster mode (needs PIG_CLASSPATH pointing to cluster, interacts with HDFS)
grunt>             # prompt
quit   # or Ctrl-D to exit
```
Features: command-line history, editing, Tab completion for commands (e.g., `kil`+Tab→`kill`) but **no filename completion**.

## 4. Interactive Pig Latin in Grunt
- Enter Pig Latin directly: `dividends = LOAD 'NYSE_dividends' AS (exchange, symbol, ...);`
- **No execution until `STORE` or `DUMP`** seen. But basic syntax + semantic checking happens immediately.
- On error, re-enter same alias; last instance wins:
```pig
grunt> symbols = FOREACH dividends GENERATE symbl;
-- Error during parsing. Invalid alias: symbl
grunt> symbols = FOREACH dividends GENERATE symbol; -- corrected
```
- Not recommended to reuse aliases like `A = LOAD ...; A = FILTER A ...` repeatedly though allowed, causes confusion in error messages.

## 5. HDFS Commands in Grunt
All `hadoop fs` commands available via `fs` keyword (dash required). In Pig 0.5+:

```pig
grunt> fs -ls
grunt> fs -mkdir /data/newdir
grunt> fs -cat filename
grunt> fs -cp src dst
grunt> fs -mv src dst
grunt> fs -rm filename
grunt> fs -rmr filename   -- recursive, caution
grunt> fs -du
grunt> fs -chmod ...
grunt> fs -chown ...
grunt> fs -stat ...
```

**Special HDFS helpers:**
- `cat filename` — print file/dir contents to stdout
- `copyFromLocal localfile hdfsfile` — serial copy local→HDFS
- `copyToLocal hdfsfile localfile` — serial copy HDFS→local
- `rmr filename` — remove recursively (Hadoop `rm -r`)

**Legacy (pre-0.5) Grunt-native commands (deprecated after 0.5 except cd/pwd):** `cat, cd, copyFromLocal, copyToLocal, cp, ls, mkdir, mv, pwd, rm (acted like rmr), rmf`. In 0.8+ `sh` added for local shell:
```pig
grunt> sh ls -l
```

## 6. Controlling Pig/MapReduce from Grunt

| Command | Syntax | Behavior |
|---|---|---|
| `kill` | `kill jobid` | Kill MapReduce job by JobTracker ID listed when Pig spawned jobs or via JobTracker GUI. Other independent MR jobs continue. To kill all, Ctrl-C Pig process (not kill -9) then kill remaining. |
| `exec` | `exec [-param param_name=val] [-param_file file] script` | Execute script, **aliases NOT imported** into Grunt. For testing scripts inside Grunt session without polluting. |
| `run` | `run [-param ...] script` | Execute script **in current Grunt shell**, aliases **available** to Grunt, accessible via history. |

**exec vs run:** exec isolates; run imports. Use exec for testing, run for interactive stepwise building.

## 7. Example Session

```pig
pig -x local
grunt> dividends = LOAD 'NYSE_dividends' AS (exchange, symbol, date, dividend);
grunt> symbols = FOREACH dividends GENERATE symbol;
grunt> DUMP symbols; -- triggers execution
grunt> fs -ls
grunt> fs -cat NYSE_dividends
grunt> exec myscript.pig
grunt> run myscript2.pig
```

## 8. Advantages
Immediate feedback, no need to write full script for testing, integrated HDFS shell.

## 9. Limitations
Single-user interactive, not for production automation, no filename completion.

## 10. Diagram — Grunt Interaction Model

```mermaid
flowchart TD
    U[User] --> G[Grunt Shell grunt>]
    G -->|Pig Latin line| C[Parser Checker - syntax/semantic]
    C -->|On STORE/DUMP| E[Compiler -> MapReduce Jobs -> HDFS Cluster]
    G -->|fs -ls etc| HDFS[(HDFS)]
    G -->|sh| LOCAL[(Local Shell)]
    G -->|kill| JT[JobTracker]
    G -->|exec/run| S[External Script]
```

## 11. Quick Revision Box
**Start:** `pig -x local` vs `pig` (cluster)
**Exit:** `quit` / Ctrl-D
**Execution trigger:** STORE/DUMP only
**HDFS:** `fs -ls`, `-cat`, `copyFromLocal/ToLocal`, `rmr`
**Control:** `kill jobid`, `exec script` (isolated), `run script` (imported)
**Tab:** commands yes, filenames no

---

# Q6. Pig's Data Model and Pig Latin Operators ⭐ HIGH PRIORITY

## 1. Introduction
Pig's flexibility comes from its lax schema model plus strong typing when available, and its rich set of relational operators.

## 2. Pig Data Types

### 2.1 Scalar Types (java.lang wrappers except bytearray)

| Type | Bytes | Java | Constant Example |
|---|---|---|---|
| int | 4 | Integer | `42` |
| long | 8 | Long | `5000000000L` |
| float | 4 | Float | `3.14f` or `6.022e23f` |
| double | 8 | Double | `2.71828` or `6.626e-34` |
| chararray | variable | String | `'fred'`, `\t`, `\n`, `\u0001` |
| bytearray | variable | DataByteArray(byte[]) | No constant |

### 2.2 Complex Types

| Type | Description | Constant Syntax | Example |
|---|---|---|---|
| **Tuple** | Fixed-length ordered collection, fields can differ types, analogous to SQL row | `('bob', 55)` | `(name, age)` |
| **Bag** | Unordered collection of tuples, schema optional, can spill to disk | `{('bob',55), ('sally',52)}` | `{(bob,55),(sally,52)}` |
| **Map** | chararray → element (any type, defaults bytearray), key is chararray | `['name'#'bob','age'#55]` | Mapping key-value |

### 2.3 Nulls
- `null` means unknown (missing, error). Affects ops virally for arithmetic: `x + null = null`.

### 2.4 Schema
- Lax: If schema provided via `AS (exchange:chararray, ...)` Pig uses for checking/optimization; if absent, makes best guesses. Padding/truncating: more fields truncated, fewer padded with nulls.
- Complex schema optional: `pos:bag{t:(p:chararray)}`.
- Can be inferred from load function (HCatLoader) or not; lack of schema is contagious — join of schema + no_schema → no schema.
- Field reference by name or `$n` (`$0` first).

### 2.5 Casts
- Syntax `(int)field`, `(float)bat#'base_on_balls'`.
- Allowed casts table (Fig 5.8.2) — numeric widening allowed, to bytearray never, from bytearray to any allowed via load function. Implicit casts widen: int+long→long, int/float→float, any→double.

## 3. Pig Latin Preliminary
- Each step = new relation `A = LOAD ...` alias is relation name, assignment permanent but shadowing allowed (not recommended).
- Case sensitivity: keywords case-insensitive (`LOAD`=`load`), relation/field/UDF case-sensitive.
- Comments: `-- single line`, `/* multi */`.

## 4. Input/Output Operators

### LOAD
```pig
divs = LOAD '/data/examples/NYSE_dividends'; -- default PigStorage tab
divs = LOAD 'NYSE_dividends' USING PigStorage(',');
divs = LOAD 'NYSE_dividends' USING HBaseStorage();
divs = LOAD 'NYSE_dividends' AS (exchange, symbol, date, dividends); -- bytearray default
divs = LOAD 'NYSE_dividends' AS (exchange:chararray, symbol:chararray, date:chararray, dividend:float);
mdata = LOAD 'mydata' USING HCatLoader(); -- schema inferred
-- supports globs: LOAD '/data/201*'
```

### STORE
```pig
STORE processed INTO '/data/examples/processed'; -- PigStorage tab default
STORE processed INTO 'processed' USING HBaseStorage();
STORE processed INTO 'processed' USING PigStorage(',');
```

### DUMP
```pig
DUMP processed; -- to screen, format like constants: L for long, F for float, [] map, () tuple, {} bag
```

## 5. Relational Operators (Detailed)

### FOREACH
- Generates expressions per record. Supports constants, field refs, arithmetic (`close-open` where null viral), bincond `2==2 ? 1:4`, projection `bat#'batting_average'`, `t.x`, `t.$1`, UDFs `UPPER(symbol)`, `SUM(...)`.

```pig
A = LOAD 'input' AS (user:chararray, id:long, address:chararray, phone:chararray, preferences:map[]);
B = FOREACH A GENERATE user, id;
gain = FOREACH prices GENERATE close - open;
gain2 = FOREACH prices GENERATE $6 - $3;
avg = FOREACH bball GENERATE bat#'batting_average';
B = FOREACH A GENERATE t.x, t.$1;
upped = FOREACH divs GENERATE UPPER(symbol) AS symbol, dividends;
```

Naming: Result tuple schema distinct: `FOREACH divs GENERATE symbol → {symbol: chararray}`.

### FILTER
- Predicate retains true records. Operators `== != > >= < <=`, matches regex for chararray.

```pig
startswithcm = FILTER divs BY symbol MATCHES 'CM.*';
```

### GROUP
- Collects same key, fundamentally different from SQL group (no implicit aggregation). Can group by field, multiple keys `(exchange, stock)`, `all`.

```pig
grpd = GROUP daily BY stock;
cnt = FOREACH grpd GENERATE group, COUNT(daily);
store grpd INTO 'by_group';
grpd = GROUP daily BY (exchange, stock);
avg = FOREACH grpd GENERATE group, AVG(daily.dividends);
grpd = GROUP daily ALL;
cnt = FOREACH grpd GENERATE COUNT(daily); -- group='all'
```

Output schema: `{group: stock, daily: {exchange, stock,...}}`.

### ORDER BY
- Total order across all reducers (single reducer for sort). `ORDER daily BY date;` or `ORDER daily BY date, symbol;`.

### DISTINCT
- Removes duplicate records (entire record, not field).

```pig
daily = LOAD 'NYSE_daily' AS (exchange:chararray, symbol:chararray);
uniq = DISTINCT daily;
```

### JOIN
- Equi-join only. Inner (default), outer (left/full), multi-join on same key, self-join (load twice).

```pig
jnd = JOIN daily BY symbol, divs BY symbol;
-- field names prepended: daily::exchange, divs::exchange
jnd = JOIN daily BY (symbol, date) LEFT OUTER, divs BY (symbol, date);
alpha = JOIN A BY x, B BY u, C BY e; -- multi same key
divs1 = LOAD 'NYSE_dividends' AS (...);
divs2 = LOAD 'NYSE_dividends' AS (...);
jnd = JOIN divs1 BY symbol, divs2 BY symbol; -- self
```

### LIMIT
```pig
first10 = LIMIT divs 10;
```

### SAMPLE
```pig
some = SAMPLE divs 0.1; -- 10%
```

### PARALLEL
- Controls reduce-side parallelism for group/order/distinct/join/limit/cogroup/cross:
```pig
bysymbl = GROUP daily BY symbol PARALLEL 10;
```

### UDFs
- `REGISTER 'piggybank.jar'; DEFINE reverse org.apache.pig.piggybank.evaluation.string.Reverse();` Then `FOREACH divs GENERATE reverse(symbol);`
- Python: `REGISTER 'production.py' USING jython AS bballudfs; calcprod = FOREACH nonnull GENERATE bballudfs.production((float)bat#'slugging_percentage', ...);`
- Static Java invoker: `DEFINE hex InvokeForString('java.lang.Integer.toHexString','int');`

## 6. Expressions Handling
Arithmetic null viral, comparison precedence, regex, ternary, projection.

## 7. Example Data Representations
- Tuple `('bob',55)` bag `{('bob',55),('sally',52)}` map `['name'#'bob','age'#55]` relation alias.

## 8. Quick Revision Box
**Scalar:** int, long, float, double, chararray, bytearray
**Complex:** Tuple (), Bag {}, Map []
**Ops:** LOAD → FOREACH → FILTER → GROUP → JOIN → ORDER → DISTINCT → LIMIT → STORE/DUMP
**Parallel:** `PARALLEL n` on group/join/order
**UDF:** `REGISTER` + `DEFINE` / `InvokeForString`

---

# Q7. Apache Hive in Detail — Architecture, Features, Data Types, File Formats, HiveQL 🔥 VERY HIGH PRIORITY

## 1. Introduction
Hive brings SQL to Hadoop. Analysts who know SQL need not write MapReduce Java to query petabytes on HDFS. Hive provides schema-on-read warehouse on top of HDFS, translating HiveQL into MapReduce/Tez/Spark jobs.

## 2. Definition
**Hive** is a data warehousing and SQL-like processing tool built on Hadoop, developed by Facebook, to simplify querying/analyzing large datasets on HDFS or compatible storage. Uses HiveQL, metastore, partitioning/bucketing, extensible UDFs, query optimization.

## 3. Need / Purpose
- SQL users → big data without Java
- Semi-structured/unstructured handling via schema-on-read
- ETL/warehousing for Hadoop
- Batch analytics (not real-time — source explicitly: *"Hive might not be best for real-time; Spark SQL/Impala more suitable"*)

## 4. Key Features (Source 5.11)
- **HiveQL:** SQL-like.
- **Schema on Read:** Schema applied at read, not ingest.
- **Metastore:** RDBMS-backed metadata (tables, columns, partitions).
- **Partitioning & Buckets:** Organize into manageable parts → performance.
- **Hadoop Integration:** HDFS, HBase, Spark.
- **Extensibility:** UDF/UDA custom functions.
- **Optimization:** Query optimization, predicate pushdown, join optimization (hive.map.aggr, mapjoin).
- **CLI/Connectivity:** CLI or tools.

## 5. Architecture

```mermaid
flowchart TD
    UI[CLI / JDBC / ODBC / Hue] --> HS2[HiveServer2]
    HS2 --> COMP[Driver - Compiler/Optimizer - Execution Engine]
    COMP --> META[(Metastore - RDBMS - MySQL/Postgres)]
    COMP --> MR[MapReduce / Tez / Spark]
    MR --> HDFS[(HDFS - Data Files)]
    META -. Schema Location .-> HDFS
    COMP --> HBASE[(HBase)]
```

**Flow:** HiveQL → Parser → Metastore lookup → Optimizer (predicate pushdown) → Execution Engine (MR/Tez/Spark) → HDFS.

- Avoids MapReduce for simple `SELECT *` or partition-filtered `WHERE` + `LIMIT` if `hive.exec.mode.local.auto=true`.

## 6. Hive Data Types (Source 5.12.1)

### Primitive
`TINYINT(1B), SMALLINT(2B), INT(4B), BIGINT(8B), FLOAT(4B), DOUBLE(8B), BOOLEAN, STRING, CHAR, VARCHAR(max), DATE 'YYYY-MM-DD', TIMESTAMP 'YYYY-MM-DD HH:MM:SS.sss'`

### Complex
- `ARRAY<type>` ordered same type
- `MAP<keytype,valuetype>` key-value
- `STRUCT<a:INT,b:STRING>` named fields differing types
- `UNIONTYPE<int,string>` one of

## 7. Hive File Formats (Source 5.12.2)

| Format | Kind | Traits |
|---|---|---|
| TextFile | text, default | human-readable, not space-efficient |
| SequenceFile | binary | compression, efficient ser/de, Hadoop wide |
| ORC | columnar | best compression, predicate pushdown, preferred analytic |
| Parquet | columnar | compression+encoding, Spark ecosystem, analytic preferred |
| Avro | binary + JSON schema | schema evolution, compact/versatile |
| RCFile | columnar (row groups) | splits row groups, reduce unnecessary column read |

**Choice:** Large analytic → ORC/Parquet; small/human-readable → TextFile.

## 8. Databases, Tables, Partitions, Buckets (DDL)

### Databases
```sql
CREATE DATABASE financials;
CREATE DATABASE IF NOT EXISTS financials;
CREATE DATABASE financials LOCATION '/my/preferred/directory' COMMENT 'Holds all financial tables';
SHOW DATABASES; -- default, financials, human_resources
DESCRIBE DATABASE financials; -- shows location hdfs://master-server/user/hive/warehouse/financials.db
USE financials;
DROP DATABASE IF EXISTS financials; -- error if tables exist
DROP DATABASE IF EXISTS financials CASCADE; -- drop with tables (RESTRICT default)
ALTER DATABASE financials SET DBPROPERTIES ('edited-by'='Joe Dba');
```

### Managed (Internal) Tables
- Hive controls lifecycle and location `.../warehouse/mydb.db/employees`. `DROP` deletes data+metadata.

```sql
CREATE TABLE IF NOT EXISTS mydb.employees (
 name STRING COMMENT 'Employee name',
 salary FLOAT,
 subordinates ARRAY<STRING>,
 deductions MAP<STRING,FLOAT>,
 address STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>
) COMMENT 'Description'
TBLPROPERTIES ('creator'='me', 'created_at'='2012-01-02 10:00:00')
LOCATION '/user/hive/warehouse/mydb.db/employees';
DESCRIBE EXTENDED mydb.employees; -- shows columns + tableType:MANAGED_TABLE
SHOW TABLES; SHOW TABLES IN mydb;
```

### External Tables
- Data outside warehouse; `DROP` deletes only metadata.

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS stocks (
 exchange STRING, symbol STRING, ymd STRING, price_open FLOAT, price_high FLOAT,
 price_low FLOAT, price_close FLOAT, volume INT, price_adj_close FLOAT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LOCATION '/data/stocks';
-- DESCRIBE EXTENDED shows tableType:EXTERNAL_TABLE
CREATE EXTERNAL TABLE mydb.employees3 LIKE mydb.employees LOCATION '/path/to/data'; -- schema copy
```

### Partitioned Managed Tables
```sql
CREATE TABLE employees (
 name STRING, salary FLOAT, subordinates ARRAY<STRING>,
 deductions MAP<STRING,FLOAT>,
 address STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>
) PARTITIONED BY (country STRING, state STRING);
-- Storage: .../employees/country=CA/state=AB  .../country=US/state=AL
SHOW PARTITIONS employees;
DESCRIBE EXTENDED employees; -- partitionKeys: [country, state]
-- Load
LOAD DATA LOCAL INPATH '${env:HOME}/california-employees'
INTO TABLE employees PARTITION (country='US', state='CA');
-- Where partition filters used
```

### External Partitioned Tables
```sql
CREATE EXTERNAL TABLE log_messages (
 hms INT, severity STRING, server STRING, process_id INT, message STRING)
PARTITIONED BY (year INT, month INT, day INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';
SHOW PARTITIONS log_messages; -- year=2011/month=12/day=31
-- Archiving old to S3:
-- hadoop distcp /data/log_messages/2011/12/02 s3n://ourbucket/logs/2011/12/02
-- ALTER TABLE log_messages PARTITION(year=2011,month=12,day=2) SET LOCATION 's3n://ourbucket/logs/2011/01/02';
-- hadoop fs -rmr /data/log_messages/2011/01/02
```

### Customizing Storage Formats
```sql
CREATE TABLE employees (...) 
ROW FORMAT DELIMITED
FIELDS TERMINATED BY '\001'
COLLECTION ITEMS TERMINATED BY '\002'
MAP KEYS TERMINATED BY '\003'
LINES TERMINATED BY '\n'
STORED AS TEXTFILE; -- or SEQUENCEFILE, RCFILE, ORC, PARQUET
-- With SerDe:
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
WITH SERDEPROPERTIES ('prop'='value')
STORED AS INPUTFORMAT '...' OUTPUTFORMAT '...';
```

### Dropping / Altering
```sql
DROP TABLE IF EXISTS employees; -- managed deletes data
ALTER TABLE log_messages RENAME TO logmsgs;
ALTER TABLE log_messages ADD IF NOT EXISTS PARTITION (year=2011,month=1,day=1) LOCATION '/logs/2011/01/01';
ALTER TABLE log_messages PARTITION(year=2011,month=12,day=2) SET LOCATION 's3n://...';
ALTER TABLE log_messages DROP IF EXISTS PARTITION(year=2011,month=12,day=2);
ALTER TABLE log_messages CHANGE COLUMN hms hours_minutes_seconds INT COMMENT '...' AFTER severity;
ALTER TABLE log_messages ADD COLUMNS (app_name STRING, session_id LONG);
ALTER TABLE log_messages REPLACE COLUMNS (hours_mins_secs INT, severity STRING, message STRING); -- removes others, metadata only
ALTER TABLE log_messages SET TBLPROPERTIES ('notes'='...');
ALTER TABLE log_messages PARTITION(year=2012,month=1,day=1) SET FILEFORMAT SEQUENCEFILE;
```

## 9. HiveQL Data Manipulation (DML — Source 5.14)

### Loading into Managed Tables (No row-level insert/update/delete, no transactions — bulk only)
```sql
LOAD DATA LOCAL INPATH '${env:HOME}/california-employees' OVERWRITE INTO TABLE employees PARTITION (country='US', state='CA');
-- LOCAL = local FS, without LOCAL = HDFS. OVERWRITE replaces, INTO appends.
```

### Insert from Queries
```sql
INSERT OVERWRITE TABLE employees PARTITION (country='US', state='OR')
SELECT * FROM staged_employees se WHERE se.cnty='US' AND se.st='OR';
-- OVERWRITE replace, INTO append
```

### Dynamic Partition Inserts
```sql
INSERT OVERWRITE TABLE employees PARTITION (country, state)
SELECT ..., se.cnty, se.st FROM staged_employees se; -- last 2 cols are partition values
-- also: CREATE TABLE ca_employees AS SELECT name, salary, address FROM employees WHERE state='CA';
```

### Exporting
```sql
-- Direct copy if already formatted: hadoop fs -cp source target
INSERT OVERWRITE LOCAL DIRECTORY '/tmp/ca_employees'
SELECT name, salary, address FROM employees WHERE state='CA';
-- Multiple inserts:
FROM staged_employees se
INSERT OVERWRITE DIRECTORY '/tmp/or_employees' SELECT * WHERE se.cty='US' AND se.st='OR'
INSERT OVERWRITE DIRECTORY '/tmp/ca_employees' SELECT * WHERE se.cty='US' AND se.st='CA';
-- Written as strings, same encoding as table storage
```

## 10. HiveQL Queries (Source 5.15)

### SELECT … FROM, Projection, Nested Collections
```sql
SELECT name, salary FROM employees;
SELECT name, subordinates FROM employees; -- ["Mary Smith","Todd Jones"]
SELECT name, deductions FROM employees;   -- {"Federal Taxes":0.2,...}
SELECT name, subordinates[0] FROM employees; -- 0-based, NULL if missing
SELECT name, deductions["State Taxes"] FROM employees;
SELECT name, address.city FROM employees; -- dot for STRUCT
SELECT symbol, `price.*` FROM stocks; -- regex columns
```

### Computing with Columns
```sql
SELECT upper(name), salary, deductions["Federal Taxes"], round(salary*(1-deductions["Federal Taxes"])) FROM employees;
```

### Arithmetic / Functions
- Arithmetic `+ - * / %`; type promotion.
- Maths: `round, floor, ceil, abs, exp, ln`
- Aggregates: `count, count(*), avg, sum, min, max` — performance `SET hive.map.aggr=true;`
- Table-generating: `explode(subordinates) AS sub` — alias required; `parse_url_tuple(url,'HOST','PATH','QUERY') AS (host,path,query)`
- Other: string/map/array/json/timestamp — large catalog per source Fig 5.15.5.

### LIMIT & Aliases
```sql
SELECT ... LIMIT 2;
SELECT deductions["Federal Taxes"] AS fed_taxes, round(...) AS salary_minus_fed_taxes FROM employees;
```

### Nested SELECT
```sql
FROM (SELECT upper(name), salary, ... AS salary_minus_fed_taxes FROM employees) e
SELECT e.name, e.salary_minus_fed_taxes WHERE e.salary_minus_fed_taxes > 70000;
```

### CASE
```sql
SELECT name, salary,
 CASE WHEN salary < 50000 THEN 'low' WHEN salary < 70000 THEN 'middle' WHEN salary < 100000 THEN 'high' ELSE 'very high' END AS bracket FROM employees;
```

### WHERE, Predicate Operators, Comparisons
```sql
SELECT * FROM employees WHERE country='US' AND state='CA';
-- predicates: =, <>, <, <=, >, >=, LIKE, RLIKE, IN, BETWEEN, IS NULL, etc.
-- Floating compare gotcha: WHERE deductions['Federal Taxes'] > 0.2 may return 0.2 due to float representation
SELECT name, address.street FROM employees WHERE address.street LIKE '%Ave.';
SELECT name FROM employees WHERE address.city LIKE 'O%';
SELECT name FROM employees WHERE address.street RLIKE '.*(Chicago|Ontario).*'; -- Java regex
```

### GROUP BY / HAVING
```sql
SELECT year(ymd), avg(price_close) FROM stocks WHERE exchange='NASDAQ' AND symbol='AAPL' GROUP BY year(ymd);
SELECT year(ymd), avg(price_close) FROM stocks WHERE symbol='AAPL' GROUP BY year(ymd) HAVING avg(price_close) > 50.0;
```

### JOINs (Equi-joins only)
```sql
-- Inner
SELECT a.ymd, a.price_close, b.price_close FROM stocks a JOIN stocks b ON a.ymd=b.ymd WHERE a.symbol='AAPL' AND b.symbol='IBM';
SELECT s.ymd, s.symbol, s.price_close, d.dividend FROM stocks s JOIN dividends d ON s.ymd=d.ymd AND s.symbol=d.symbol WHERE s.symbol='AAPL';
-- Optimization: if same key on all joins, single MR; last table largest buffered
-- Left outer
SELECT s.ymd, s.symbol, s.price_close, d.dividend FROM stocks s LEFT OUTER JOIN dividends d ON s.ymd=d.ymd AND s.symbol=d.symbol WHERE s.symbol='AAPL'; -- NULL where no match
-- Caution: WHERE d.exchange='NASDAQ' filters outer!
-- Right outer
SELECT s.ymd, s.symbol, s.price_close, d.dividend FROM dividends d RIGHT OUTER JOIN stocks s ON d.ymd=s.ymd AND d.symbol=s.symbol WHERE s.symbol='AAPL';
-- Full outer
SELECT ... FROM dividends d FULL OUTER JOIN stocks s ON ... WHERE s.symbol='AAPL';
-- Left semi-join (returns left if match on right exists)
SELECT s.ymd, s.symbol, s.price_close FROM stocks s LEFT SEMI JOIN dividends d ON s.ymd=d.ymd AND s.symbol=d.symbol;
-- Cartesian (no ON)
SELECT * FROM stocks JOIN dividends; -- 5*6=30
-- Map-side join (small tables cached)
SELECT /*+ MAPJOIN(d) */ s.ymd, s.symbol, s.price_close, d.dividend FROM stocks s JOIN dividends d ON s.ymd=d.ymd AND s.symbol=d.symbol WHERE s.symbol='AAPL';
```

### ORDER BY / SORT BY / DISTRIBUTE BY / CLUSTER BY
```sql
SELECT s.ymd, s.symbol, s.price_close FROM stocks s ORDER BY s.ymd ASC, s.symbol DESC; -- total order, single reducer
SELECT ... FROM stocks s SORT BY s.ymd ASC, s.symbol DESC; -- local order per reducer (faster)
SELECT s.ymd, s.symbol, s.price_close FROM stocks s DISTRIBUTE BY s.symbol SORT BY s.symbol ASC, s.ymd ASC; -- control partition
SELECT s.ymd, s.symbol, s.price_close FROM stocks s CLUSTER BY s.symbol; -- shorthand DISTRIBUTE+SORT same cols asc
```

### CAST / Sampling / Union
```sql
SELECT name, salary FROM employees WHERE cast(salary AS FLOAT) < 100000.0;
SELECT (2.0*cast(cast(b AS string) AS double)) FROM src; -- BINARY→STRING→DOUBLE
-- Sampling
SELECT * FROM numbers TABLESAMPLE(BUCKET 3 OUT OF 10 ON rand()) s;
SELECT * FROM numbersflat TABLESAMPLE(0.1 PERCENT) s; -- block sampling
CREATE TABLE numbers_bucketed (number int) CLUSTERED BY (number) INTO 2 BUCKETS; -- bucket pruning alternative
-- Union
SELECT log.ymd, log.level, log.message FROM (SELECT l1.ymd,l1.level,l1.message,'Log1' AS source FROM log1 l1 UNION ALL SELECT l2.ymd,l2.level,l2.message,'Log2' AS source FROM log1 l2) log SORT BY log.ymd ASC;
```

### When Hive Avoids MapReduce
`SELECT * FROM employees;` and partition-filtered `SELECT * WHERE country='US'` with LIMIT may run in local mode if `hive.exec.mode.local.auto=true`.

## 11. Optimization Concepts in Hive Section
- `hive.map.aggr=true` partial aggregation
- `hive.exec.mode.local.auto`
- MapJoin hint `/*+ MAPJOIN(smalltable) */`
- Partition pruning via `WHERE country='US'`
- Bucketing + `CLUSTERED BY ... INTO N BUCKETS`

## 12. Advantages vs Limitations
- **Adv:** SQL familiarity, schema-on-read, extensible, partitioned/bucketed performance, batch suitability.
- **Lim:** No row-level transactions (per source), no real-time, batch-oriented, late consistency.

## 13. Exam Diagram — Hive Query Workflow

```mermaid
flowchart LR
    Q[HiveQL] --> P[Parser] --> MS[(Metastore Lookup)]
    MS --> OPT[Optimizer - Predicate Pushdown - MapJoin]
    OPT --> EE[Execution Engine - MR/Tez/Spark]
    EE --> HS[(HDFS)]
```

## 14. Quick Revision Box
**Keywords:** HiveQL, Metastore, Schema-on-read, Managed vs External, Partitioned BY, CLUSTERED BY BUCKETS, TextFile/Sequence/ORC/Parquet/Avro/RCFile, DDL CREATE/ALTER/DROP, DML LOAD/INSERT, SELECT/FILTER/JOIN/GROUP/HAVING/ORDER/SORT/DISTRIBUTE/CLUSTER, MAPJOIN hint
**Must Memorize:** `LOAD DATA LOCAL INPATH ... OVERWRITE INTO TABLE ... PARTITION(...)` , `INSERT OVERWRITE ... SELECT ...`, `CREATE EXTERNAL TABLE ... LOCATION ...`
**Partition Dir:** `/warehouse/db.db/table/country=US/state=CA`

---

# Q8. Development, Debugging, Testing and Validation of Pig Latin Scripts ⭐ HIGH PRIORITY

## 1. Introduction
Pig Latin scripts process terabytes; debugging on full data could take hours. Pig provides lightweight tools to validate logic on samples before cluster submission.

## 2. Development Tools

### Syntax Highlighting & Checking
- Editor packages for popular editors (source Fig 5.10.1 shows highlighting example). 
- Command-line checks: `pig -c` or `pig -check` for parse+semantic check, `-dryrun` expands macros/imports + parameter substitution.

### DESCRIBE
Shows schema of relation:
```pig
divs = LOAD 'NYSE_dividends' AS (exchange:chararray, symbol:chararray, date:chararray, dividends:float);
trimmed = FOREACH divs GENERATE symbol, dividends;
grpd = GROUP trimmed BY symbol;
avgdiv = FOREACH grpd GENERATE group, AVG(trimmed.dividends);
DESCRIBE trimmed; -- {symbol: chararray,dividends: float}
DESCRIBE grpd;    -- {group: chararray,trimmed: {(symbol...,dividends...)}}
DESCRIBE avgdiv;  -- {group: chararray,double}
```

### EXPLAIN
Shows execution plan for optimization/debugging. Two forms: `EXPLAIN alias` or `explain -script file.pig`.

Transforms: Pig Latin → Logical Plan (Load, Cogroup, ForEach, Store with schemas/expressions) → Optimized Logical → Physical Plan (Load/Store resolved, Cogroup → Local Rearrange + Global Rearrange (shuffle) + Package) → MapReduce Plan (stages: map, combine, reduce; AVG broken into Initial/Intermediate/Final). Figures 5.10.2-5.10.7 illustrate each stage bottom-to-top flow.

```bash
bin/pig -x local -e 'explain -script explain.pig'
```

### ILLUSTRATE
Runs data through script using sampled representative data to show transformation per operator, without processing full dataset. Best for long jobs (hours → seconds feedback).

```pig
divs = LOAD 'NYSE_dividends' AS (e:chararray, s:chararray, d:chararray, div:float);
recent = FILTER divs BY d > '2009-01-01';
trimmd = FOREACH recent GENERATE s, div;
grpd = GROUP trimmd BY s;
avgdiv = FOREACH grpd GENERATE group, AVG(trimmd.div);
ILLUSTRATE avgdiv; -- Fig 5.10.8 shows per-operator sample
```

### Pig Statistics
Summary after run: StartedAt, FinishedAt, Job Stats (Input, Output, Counters, spills record to avoid OOM, Job DAG flow between MR jobs). Fig 5.10.9.

### MapReduce Job Status
Logs in current working directory (`-l logdir` to change). Map/reduce task stdout/stderr on task nodes. JobTracker web `http://jt.acme.com:50030/jobtracker.jsp` lists user, job ID, job name (script name), counters. Click job ID → summarize start/stop, maps/reduces, counters. Fig 5.10.10/5.10.11.

### Debugging Tips (Source 5.10.1.7)
1. Use `ILLUSTRATE` or `local mode` before cluster to iterate quickly and attach debugger to local process for UDFs.
2. Use logs on screen in local mode vs dispersed task logs.
3. Turn off features to isolate source (Fig 5.10.12 shows disabling).

## 3. Testing with PigUnit (JUnit)

- Framework plugging into JUnit, using `pigunit.jar`.
- Build: `ant jar pigunit-jar` → `pig.jar` + `pigunit.jar` onto classpath.
- Data: existing file or manufactured in test.
- Pattern: `PigTest` + `assertOutput`.

```pig
-- pigunit.pig
divs = LOAD 'NYSE_dividends' AS (exchange, symbol, date, dividends);
grpd = GROUP divs ALL;
avgdiv = FOREACH grpd GENERATE AVG(divs.dividends);
STORE avgdiv INTO 'average_dividend';
```

```java
// java/example/PigUnitExample.java
public class PigUnitExample {
 @Test
 public void testDataInFile() throws ParseException, IOException {
  PigTest test = new PigTest("../pigunit.pig");
  String[] output = { "(0.27305267014925455)" };
  test.assertOutput("avgdiv", output); // checks alias output vs expected
 }
 @Test
 public void testManufactured() {
  String[] input = {"NYSE\tAAPL\t2009-01-01\t0.5", "NYSE\tIBM\t2009-01-02\t0.3"};
  String[] output = {"(0.4)"};
  test = new PigTest("pigunit.pig");
  test.assertOutput("avgdiv", input, output);
 }
}
```

## 4. Validation Workflow
1. Write script with schema.
2. `pig -c` check.
3. `DESCRIBE` schemas.
4. `ILLUSTRATE` on sample.
5. `local mode` run.
6. `EXPLAIN` to see MR jobs.
7. PigUnit automated tests → integrate in CI.
8. Cluster run with `Pig Statistics` + JobTracker monitoring.

## 5. Best Practices
- Keep schemas explicit, avoid `A = LOAD` reuse, use `REGISTER` for UDFs, use `ILLUSTRATE` before full run, version pigunit tests.

## 6. Diagram — Dev → Debug → Test

```mermaid
flowchart TD
    A[Write Pig Latin] --> B[pig -check / -dryrun]
    B --> C[DESCRIBE]
    C --> D[ILLUSTRATE on sample]
    D --> E[Local Mode Run]
    E --> F[EXPLAIN - Logical->Physical->MR]
    F --> G[PigUnit JUnit Test]
    G --> H[Cluster Run - Statistics + JobTracker]
```

## 7. Quick Revision Box
**Tools:** HIGHLIGHT, `-check`/`-dryrun`, DESCRIBE, EXPLAIN (Logical/Physical/MR), ILLUSTRATE, Statistics, JobTracker, PigUnit
**Pipeline:** Check → Describe → Illustrate → Local → Explain → PigUnit → Cluster
**Build:** `ant jar pigunit-jar`

---

# UNIT V — STREAMING AND REAL-TIME DATA PROCESSING

---

# Q9. Streaming and Real-Time Data Processing in Detail 🔥 VERY HIGH PRIORITY

## 1. Introduction
Traditional batch waits for data to be stored then processes later, causing delays and missed opportunities when millions of devices generate continuous data (social posts, purchases, transactions, IoT sensors). Streaming processes data immediately as generated, enabling real-time insights and instant action.

## 2. Definitions

- **Streaming:** Continuous generation, transmission and processing of data in real time as it is produced. Data stream = endless sequence of records arriving continuously, unbounded (no predetermined end).
- **Real-Time Processing:** Processing with goal of low latency — from data generation → collection → processing → analysis → action, response within milliseconds/seconds. Hard real-time (strict deadline, failure if misses) vs Soft real-time (deadline desirable but some delay tolerable).

## 3. Characteristics of Streaming Data (Source Ch1)
1.  **Continuous Data Flow:** No interruption — weather station every second.
2.  **High Velocity:** Thousands of events/sec — e-commerce interactions.
3.  **Large Volume:** Massive — stock transactions, video surveillance.
4.  **Time Sensitivity:** Value decays quickly; immediate decision needed.
5.  **Unbounded:** No end, infinite.
6.  **Data Sources:** Social media, purchases, credit card, mobile apps, IoT sensors, GPS, stock, healthcare devices.

## 4. Architecture — General Streaming (4 Layers)

```mermaid
flowchart LR
    SRC[Data Sources - IoT, Social, GPS, DB, Logs] --> ING[Ingestion Layer - Kafka, Flume, Kinesis]
    ING --> PROC[Processing Layer - Spark Streaming, Flink, Storm]
    PROC --> STOR[Storage Layer - HDFS, Cassandra, HBase, Data Lake]
    STOR --> VIS[Visualization/Action - Dashboards, Alerts, Apps]
```

Alternatively layered as: Generation → Collection → Processing → Analysis → Action (Workflow 5 phases below).

## 5. Real-Time Processing Workflow (5 Steps)
1.  **Data Generation:** Sources emit events.
2.  **Data Collection (Ingestion):** Ingestion layer buffers, orders.
3.  **Data Processing:** Filtering, transformation, aggregation, enrichment.
4.  **Data Analysis:** Pattern detection, scoring.
5.  **Action:** Alert, store, visualize, trigger.

Latency breakdown: Ingestion latency + Processing latency + Response latency = End-to-end latency.

## 6. Requirements
- **Low Latency:** ms-sec response
- **High Throughput:** handle millions events/sec
- **Scalability:** horizontal scale with load
- **Reliability:** no data loss
- **Fault Tolerance:** continue on node failure (checkpointing, replication)
- **Hard vs Soft Real-Time:** Banking fraud = hard; recommendation = soft.

## 7. Detailed Comparisons & Types
See Q10 for Batch vs Stream; Q15-18 for manipulation/optimization.

## 8. Advantages
- Instant insights, immediate fraud/blocking, operational efficiency, competitive advantage, better customer experience (real-time recommendation).

## 9. Limitations / Challenges
- Complexity (distributed state), resource intensive, fault tolerance hard, exactly-once semantics, ordering, late data, resource cost, monitoring difficulty.

## 10. Applications (Rich — per source)
- **Banking:** Fraud detection, risk scoring, blocking/alerts/auth.
- **Healthcare:** Wearables (heart rate, BP, oxygen, glucose) alerts, patient monitoring.
- **Transport/Smart Cities:** Traffic management, GPS, congestion prediction, environmental monitoring.
- **E-commerce:** Personalized recommendation, customer behavior analytics, inventory.
- **Telecommunications:** Network monitoring, call data.
- **Cybersecurity, Manufacturing, Social Media** — in source extended list covers stock market, video surveillance, IoT sensor networks, mobile apps.

## 11. Diagrams — Streaming Architecture + Workflow

```mermaid
flowchart TD
    A[Event Source] --> B[Ingestion Buffer Kafka]
    B --> C[Stream Processor - Filter/Window/Agg]
    C --> D[State Store]
    C --> E[Sink - Storage + Alert + Dashboard]
```

**Workflow (Linear):** `Source → Ingestion (ms) → Processing (window/filter) → Analysis (model) → Action (alert/block) → Storage/Visualize`

## 12. Exam Answer Sequence
Definition (streaming + unbounded) → Characteristics (5) → Requirements (low latency, throughput, scale, fault tolerance, hard/soft) → Architecture (4 layers + diagram) → Workflow (5 steps + latency) → Advantages/Challenges → Applications (bank/health/transport/e-commerce) → Workflow Diagram → Conclusion

## 13. Conclusion
Streaming is the foundation of modern Big Data where data never stops; real-time processing adds low-latency guarantee, requiring ingestion→processing→storage→visualization architecture tuned for velocity and time sensitivity.

## 14. Quick Revision Box
**Keywords:** Unbounded, Continuous, High Velocity, Low Latency (ingest+process+response), Throughput, Scalability, Fault Tolerance, Hard/Soft Real-Time
**Layers:** Sources → Ingestion (Kafka) → Processing (Flink/Spark) → Storage → Visualization
**Workflow:** Generate → Collect → Process → Analyze → Act
**Diagram:** 4-layer funnel

---

# Q10. Batch Processing vs Stream Processing — Detailed Comparison 🔥 VERY HIGH PRIORITY

## 1. Introduction
Batch and Stream are two execution paradigms. Choice determines latency, architecture, cost, complexity. Modern systems often use Hybrid (Lambda/Kappa).

## 2. Definitions

- **Batch Processing:** Collect data over interval, store, then process whole batch together. Bounded dataset, finite. Workflow: Collect → Store → Schedule trigger (hourly/daily) → Process large block → Output → Store. High latency (minutes-hours), throughput optimized.

- **Stream Processing:** Process each record/event immediately upon arrival, continuously, unbounded. Workflow: Source emits → Ingest → Process per-event/micro-batch → Continuous output → Store/alert. Low latency (ms-sec).

```mermaid
flowchart TD
    subgraph Batch
        B1[Data Collection - accumulate] --> B2[Storage HDFS]
        B2 --> B3[Trigger]
        B3 --> B4[Process Batch]
        B4 --> B5[Result]
    end
    subgraph Stream
        S1[Continuous Source] --> S2[Ingestion Buffer]
        S2 --> S3[Per-Event Processing]
        S3 --> S4[Continuous Result - Alerts/Dash]
    end
```

## 3. Detailed Comparison Table (Every Point from Sources)

| Feature | Batch Processing | Stream Processing |
|---|---|---|
| **Data Type** | Bounded, finite, historical | Unbounded, infinite, continuous |
| **Latency / Response Time** | High (minutes to hours) | Low (milliseconds to seconds) |
| **Data Collection** | Accumulate then process | Process immediately on arrival |
| **Storage** | Store first, process later (HDFS) | Process then optionally store |
| **Processing Model** | Jobs on static datasets (MapReduce) | Continuous operators on streams |
| **Complexity** | Simpler (simpler logic, retry batch) | Complex (state, ordering, exactly-once) |
| **Cost** | Lower resource continuous need, higher latency cost | Higher continuous resources, lower opportunity cost |
| **Scalability** | Scale for job size (horizontal per job) | Must scale continuously for velocity spikes |
| **Throughput** | Optimized for large volume throughput | Optimized for low latency + high throughput |
| **Fault Tolerance** | Re-run batch job | Checkpointing, replication, WAL required |
| **Decision Making** | Retrospective, historical analysis | Immediate, operational |
| **Examples** | Payroll, monthly reports, nightly ETL, Hadoop MR | Fraud detection, stock tick, IoT monitoring, recommendations |
| **Use Cases** | When latency tolerable, deep analytics | When immediate action required |

## 4. Advantages

**Batch:** Efficient for huge volumes, simpler fault handling (rerun), cost-effective storage/compute separation, mature tools.
**Stream:** Real-time action, low latency, continuous insights, competitive advantage, handles velocity.

## 5. Disadvantages

**Batch:** Delay, missed real-time opportunities, stale results.
**Stream:** Complex state management, expensive, hard to achieve exactly-once, late/out-of-order data, monitoring harder.

## 6. When to Use

- **Use Batch:** Payroll, billing, daily reports, warehouse ETL where minutes/hours delay acceptable, historical deep analysis.
- **Use Streaming:** Fraud blocking, traffic routing, health alerts, recommendation, cybersecurity where seconds matter.

## 7. Hybrid Processing (Source E-commerce Example)

**Hybrid = Batch + Stream (Lambda/Kappa).** Speed layer (stream) for immediate approximate + Batch layer for accurate historicalCorrection.

**E-commerce Hybrid:** Stream layer analyzes customer click stream in real time → recommend product instantly. Batch layer nightly processes full order history → refine recommendation model, correct stream approximations, generate reports. Architecture: Sources → Kafka → (Stream Processor → Speed View) + (HDFS Batch → Batch View) → Serving Layer merges.

```mermaid
flowchart TD
    SRC[Sources] --> KAFKA[Kafka Ingestion]
    KAFKA --> STREAM[Stream Processor - Real-time Views]
    KAFKA --> BATCH[HDFS Batch - Historical]
    STREAM --> SERVE[Serving Layer - Merge]
    BATCH --> SERVE
    SERVE --> APP[App - Recs + Reports]
```

## 8. Exam Diagrams to Practice
- Batch workflow (collect→store→trigger→process)
- Stream workflow (source→ingest→process→store)
- Hybrid (sources→Kafka split→stream+batch→serve)

## 9. Answer Sequence
Define Batch + Workflow + Characteristics + Adv/Dis + Examples → Define Stream similarly → Detailed Table (latency, response, data type, storage, complexity, cost, scalability, use cases) → Decision rule → Hybrid with e-commerce example → Diagrams

## 10. Quick Revision Box
**One liner:** Batch = store then process (high latency, low cost), Stream = process as arrives (low latency, high cost)
**Table recall:** Latency, Data Bound, Storage order, Complexity, Cost, Examples
**Hybrid:** Stream for speed, Batch for accuracy → Serving merges

---

# Q11. Apache Kafka Architecture and Working 🔥 VERY HIGH PRIORITY

## 1. Introduction
Big Data pipelines need decoupling between high-rate producers (logs, IoT, transactions) and consumers (processing, storage). Traditional queues lose data or cannot replay. Kafka is distributed, durable, replayable message streaming platform handling trillions messages/day with fault tolerance.

## 2. Definition
**Apache Kafka** is a distributed streaming platform for publishing/subscribing to streams of records, storing them fault-tolerantly and processing as they occur. Acts as durable message queue + log.

Purpose: High-throughput, low-latency, fault-tolerant data transfer between systems.

## 3. Architecture

```mermaid
flowchart TD
    P1[Producer] --> T[Topic - e.g., orders]
    T --> PTA[Partition 0 - Leader on Broker1]
    T --> PTB[Partition 1 - Leader on Broker2]
    T --> PTC[Partition 2 - Leader on Broker3]
    PTA --> R1[Broker1 - Leader P0 - Followers P1,P2]
    PTB --> R2[Broker2 - Leader P1 - Followers]
    PTC --> R3[Broker3 - Leader P2 - Followers]
    PTA --> C1[Consumer Group A - Consumer1 gets P0]
    PTB --> C1
    PTC --> C2[Consumer Group A - Consumer2 gets P2]
    C1 -. Offset committed .-> Z[ZooKeeper/KRaft Metadata]
    R1 -. Replication .-> R2
    Z --> R1
    Z --> R2
    Z --> R3
```

### Components

- **Producer:** Client that publishes messages to topic.
- **Topic:** Logical category/channel for messages (e.g., `payments`).
- **Partition:** Topic subdivided into ordered, immutable sequences. Unit of parallelism & scale. Each partition leader on one Broker, followers replicate.
- **Broker:** Kafka server holding partitions. Cluster = multiple Brokers.
- **Cluster:** Ensembles of Brokers.
- **Leader/Follower Replication:** Each partition has one Leader handling reads/writes, Followers replicate for fault tolerance. ISR (In-Sync Replicas). On leader failure, follower elected.
- **Consumer:** Client that subscribes and pulls messages.
- **Consumer Group:** Set of consumers sharing consumption. Each partition assigned to exactly one consumer in group (partition assignment). Enables parallel consumption and load balance. Offsets tracked per group per partition — allows replay from offset if needed.
- **Offset:** Sequential ID per message within partition, consumer commits offset.
- **Message Flow:** Producer → Partition (key determines partition via hash) → Appended to log persisted on disk → Consumer pulls by offset → Commit → Next message. Storage on disk with retention.

## 4. Working — Step by Step
1. Producer serializes message, chooses partition (hash key or round-robin), sends to Broker leader of that partition.
2. Leader appends to partition log, replicates to followers.
3. Acknowledgment (acks: 0,1,all).
4. Consumer group coordinator assigns partitions.
5. Consumer polls, processes, commits offset.
6. If consumer fails, group rebalances; if Broker fails, follower becomes leader.

## 5. Reliability & Fault Tolerance
- Replication factor (e.g., 3), ISR, Leader election via ZooKeeper / KRaft.
- Persistent disk storage even if consumers down; replay capability.

## 6. ZooKeeper vs KRaft (per source extended coverage)

| Aspect | ZooKeeper | KRaft |
|---|---|---|
| **Role** | External coordination, metadata, leader election, broker registry, ACLs | Kafka-native Raft quorum replaces ZK |
| **Limitations** | Operational complexity, extra ensemble to manage, scaling limits, dependency | — |
| **Advantages of KRaft** | — | Simpler architecture (no ZK), faster metadata propagation, better scalability, easier ops |

Source notes: Traditional Kafka architecture used ZooKeeper; limitations led to KRaft (Kafka Raft) where controllers handle metadata internally.

## 7. Advantages
- High throughput (millions msgs/sec), horizontal scale via partitions, durable persistence, replay, decoupling, low latency, fault-tolerant replication.

## 8. Limitations
- Operational complexity (ZooKeeper legacy), no prioritized queue, message ordering only within partition, storage tuning needed, small message overhead.

## 9. Applications
Log aggregation, real-time analytics, stream processing source for Spark/Flink, event sourcing, metrics collection, e-commerce transactions.

## 10. Real-Time Example — Order Pipeline
Producer (website order) → `orders` Topic [P0,P1,P2] → Brokers 3 → Consumer Group (validation service, inventory service, analytics) each gets subset partitions → Commit offsets → Inventory updated in ms.

## 11. Exam Diagrams (2 required)
- **Architecture:** Producer→Topic→Partition→Broker Cluster (Leader/Follower)→Consumer Group
- **Message Flow:** Producer append log → Replication → Consumer pull offset → Commit

## 12. Quick Revision Box
**Keywords:** Topic, Partition (parallel), Broker/Cluster, Leader/Follower/Replication, Producer, Consumer, Consumer Group, Offset, ISR
**Flow:** Producer → Partition Leader Log → Followers Replicate → Consumer Group Poll → Commit Offset
**ZK vs KRaft:** ZK external → KRaft internal Raft

---

# Q12. Apache Spark Streaming ⭐ HIGH PRIORITY

## 1. Introduction
Spark is fast batch, but many workloads need near real-time. Spark Streaming extends Spark by processing streams as series of micro-batches, reusing Spark's resilient, scalable engine.

## 2. Definitions
- **Apache Spark:** Unified engine for large-scale data processing (batch, SQL, ML).
- **Spark Streaming:** Extension that enables scalable, high-throughput, fault-tolerant stream processing of live data streams.

**Need:** Sources include Kafka, Flume, Kinesis, TCP sockets, HDFS.

## 3. Processing Model
- **Micro-batching:** Stream divided into small batch intervals (e.g., 1 sec). Each micro-batch is an RDD/DStream or Structured Streaming DataFrame processed with same Spark engine. Source states micro-batching explicitly.
- Alternatively in newer docs: DStreams (discretized streams) or Structured Streaming (unbounded table). Both use micro-batch or continuous depending on version — in source: transformations on DStreams.

## 4. Architecture

```mermaid
flowchart TD
    SRC[Sources - Kafka, Flume, Kinesis, Socket] --> REC[Receiver - Input DStream]
    REC --> BATCH[Micro-batch RDDs]
    BATCH --> TRANS[Transformations - map/filter/reduce/window]
    TRANS --> OUT[Output - HDFS, DB, Dashboards]
    OUT --> CHK[Checkpointing - WAL - Recovery]
```

## 5. Operations
- **Transformations:** `map`, `filter`, `reduce`, `window operations` (slidingwindow, tumbling), `countByValue`, `join`.
- **Output:** foreachRDD, saveAsTextFiles, push to databases.

Example conceptual:
```scala
val lines = KafkaUtils.createStream(...)
val words = lines.flatMap(_.split(" "))
val pairs = words.map(word => (word,1))
val counts = pairs.reduceByKeyAndWindow(_+_, Seconds(10))
counts.print()
```

## 6. Fault Tolerance & Scalability
- Checkpointing + WAL (Write Ahead Log) + lineage (RDD) to recover. Replicates across cluster, no data loss.
- Horizontal scalability via Spark cluster; partitions parallelize.

## 7. Advantages vs Limitations
- **Adv:** Reuses Spark ecosystem (batch+stream unified), fault-tolerant, scalable, rich operators, integrates Kafka/HDFS.
- **Lim:** Micro-batch latency not true per-event (ms-sec vs sub-ms like Flink), higher latency for strict real-time, tuning batch interval trade-off throughput vs latency.

## 8. Applications
Real-time dashboards, fraud detection with Spark ML, log analytics.

## 9. Diagram — Spark Streaming Workflow (Exam)
```
Sources → Receivers → DStreams (RDD micro-batches) → Transformations (filter/map/window) → Output → Storage + Checkpoint
```

## 10. Quick Revision Box
**Model:** Micro-batches → RDDs
**Key Ops:** map/filter/reduce/window
**Fault Tolerance:** WAL + Checkpoint + lineage
**Advantage:** Unified batch/stream

---

# Q13. Apache Flink ⭐ HIGH PRIORITY

## 1. Introduction
Flink is true streaming-first engine with low latency and exactly-once, preferred when per-event latency matters over micro-batch approximation.

## 2. Definition & Purpose
**Apache Flink** is distributed stream processing framework for stateful, event-time aware computations on unbounded and bounded data.

Purpose: low-latency, stateful, windowed analytics with fault tolerance.

## 3. Architecture (if available per source)

```mermaid
flowchart TD
    SRC[Sources - Kafka, Kinesis] --> JOB[JobManager - Coordination]
    JOB --> TM1[TaskManager 1 - State - Checkpoint]
    JOB --> TM2[TaskManager 2]
    TM1 --> SINK[Sink - Storage/Dashboard]
    TM2 --> SINK
    SRC --> TM1
    SRC --> TM2
```

Components: JobManager, TaskManagers, State backend, Checkpointing (RocksDB).

## 4. Key Concepts (per source)
- **Event-Time Processing:** Uses event timestamp not processing time, handles out-of-order/late data via watermarks.
- **Stateful Processing & Transformations:** Maintain state across events (e.g., per-user session, running aggregation). Exactly-once via checkpointing.
- **Window Analytics:** Tumbling (non-overlapping fixed), Sliding (overlapping), Session (gap-based) — similar to Q15 but Flink native.
- **Stream Joins:** Stream-to-stream window join, stream-to-table join.
- **Low Latency:** Per-event pipelined, not micro-batch.
- **Fault Tolerance:** Distributed snapshots (Chandy-Lamport), restart from latest checkpoint.

## 5. Comparison (where source supports)

| Feature | Kafka (Queue) | Spark Streaming (Micro-batch) | Flink (True Stream) |
|---|---|---|---|
| Latency | ms | sec (batch interval) | ms (per-event) |
| Model | Log | Micro-batch | Pipelined stream |
| State | Limited | RDD state | Native stateful |
| Ordering | Per partition | Batch | Event-time watermarks |

## 6. Applications & Advantages/Limitations
- **Apps:** Real-time monitoring, fraud, IoT, CEP (complex event processing).
- **Adv:** True low latency, event-time correctness, stateful exactly-once.
- **Lim:** Operational complexity, smaller ecosystem than Spark batch.

## 7. Diagram — Flink Workflow (Exam)
```
Sources → Flink Cluster (JobManager→TaskManagers with State) → Windows/Stateful Ops → Sink → Checkpoint Storage
```

## 8. Quick Revision Box
**Keywords:** Event-time vs Processing-time, Stateful, Windows (tumbling/sliding/session), Stream joins, Watermarks, Checkpointing

---

# Q14. Applications of Real-Time Data Analytics 🔥 VERY HIGH PRIORITY

## 1. Need
Batch reports are historical; real-time analytics enables immediate detection and action, preventing loss (fraud, health risk, traffic jam).

## 2. Major Applications with Workflows

### A. Fraud Detection (Banking)
- **Flow:** Transaction generated → Ingestion (Kafka) → Real-time scoring (rules/ML) → Risk score → If anomalous → Block / Alert / Require auth → Store audit.
```mermaid
flowchart TD
    T[Transaction] --> K[Kafka]
    K --> S[Stream Processor - Feature/Risk Model]
    S --> D{Score > Threshold?}
    D -- Yes --> B[Block + Alert + Auth]
    D -- No --> A[Approve]
    B --> ST[(Store)]
    A --> ST
```
- Individual steps: collect transaction, analysis (amount, location vs history), scoring, action.

### B. Healthcare Monitoring (Wearables)
- **Sources:** Heart rate, blood pressure, oxygen, glucose wearable every second.
- **Flow:** Wearable → Phone/Gateway → Streaming ingest → Threshold/window analysis → If critical → Alert doctor/patient → Store EHR/dash.

```mermaid
flowchart LR
    W[Wearable Sensors] --> P[Phone/Gateway]
    P --> K[Kafka]
    K --> E[Processor - Window Avg - Detect Anomaly]
    E --> AL[Alert]
    E --> DB[(HDFS/Cassandra)]
```

### C. Smart Cities — Traffic Management
- GPS + cameras + sensors → streaming → congestion prediction → dynamic signal/rerouting → environmental monitoring (air quality).

### D. Environmental Monitoring
- Sensor readings continuous → threshold + trend → alert.

### E. E-commerce Recommendation & Customer Behavior
- Clickstream → real-time behavior analysis → recommend product, personalized offer, cart abandon.

### F. Telecommunications, Manufacturing, Cybersecurity, Social Media
- Network call quality monitoring, predictive maintenance sensor stream, intrusion detection on packet stream, social feed trending analysis — all per source extended list.

## 3. Benefits
Instant response, reduced loss, personalized experience, operational efficiency.

## 4. Workflow Diagrams for Major (Exam)
Practice each A/B/C as separate 4-box diagram: `Source → Ingest → Process/Analyze → Act/Visualize`

## 5. Quick Revision Box
**Fraud:** Score→Block
**Health:** Sensors→Alert
**City:** GPS→Reroute
**E-commerce:** Click→Recommend

---

# Q15. Data Manipulation Techniques in Streaming Data Processing 🔥 VERY HIGH PRIORITY

## 1. Introduction
Raw streams are noisy; manipulation cleans, shapes, and enriches before insight.

## 2. Techniques

### 1. Filtering
- Keep only relevant records: `WHERE amount > 10000` or `sensor type = temperature`. Reduces volume, latency.
```mermaid
flowchart LR
    IN[Stream] --> F[Filter Predicate]
    F -- Pass --> OUT[Filtered Stream]
    F -- Drop --> X[Discard]
```

### 2. Transformation
- Format conversion, mapping: `Fahrenheit→Celsius`, `string→timestamp`, field extraction.
```pig
transformed = FOREACH stream GENERATE UPPER(name), (temp-32)*5/9
```

### 3. Aggregation
- Summaries per window: `SUM, COUNT, AVG, MIN, MAX`. Window required because stream unbounded.
- Example: Per-minute sales sum.

### 4. Data Enrichment
- Add context: Stream record + reference data (lookup table, historical DB, location master). Stream-to-table join.

### 5. Stream Joins
- **Stream-to-Stream Join:** Two streams windowed (e.g., orders + payments within 5 min) → correlation.
- **Stream-to-Table Join:** Stream + static table (enrich product ID → product name).

```mermaid
flowchart TD
    S1[Stream A] --> W[Window 5min]
    S2[Stream B] --> W
    W --> J[Join]
    J --> OUT[Correlated Output]
```

### 6. Window-Based Processing (see Q18 detail also)
- **Tumbling Window:** Fixed, non-overlapping (every 1 min count).
- **Sliding Window:** Fixed, overlapping (every 30 sec, last 1 min avg).
- **Session Window:** Gap-based (user inactivity gap closes window).

```mermaid
flowchart TD
    T[Time] --> TW[Tumbling: |---1min---|---1min---|]
    T --> SW[Sliding: |--1min--|--1min--| overlapping 30s slide]
    T --> SE[Session: active gap until 5min inactive]
```

### 7. Data Cleaning
- **Missing values:** Drop/ impute (forward fill).
- **Duplicates:** Deduplicate by key+timestamp.
- **Invalid values:** Range check, filter out-of-range.
- **Inconsistent formats:** Normalize via transformation.

### 8. Real-Time ETL
- **Extract** from stream source (Kafka)
- **Transform** (clean, filter, enrich, aggregate)
- **Load** to sink (HDFS, Cassandra, dashboards) continuously, not batch.

```mermaid
flowchart LR
    EXT[Extract Kafka] --> TR[Transform Clean/Filter/Agg/Enrich/Window]
    TR --> LD[Load HDFS/DB/Dash]
```

### 9. Kafka Streams / Spark / Flink Manipulation (per source)
- Kafka Streams DSL: `filter`, `mapValues`, `groupByKey().windowedBy(TimeWindows.of(...)).count()`
- Spark: `filter`, `map`, `reduceByWindow`
- Flink: `filter`, `map`, `keyBy().window().aggregate`

## 3. Advantages / Challenges
- **Adv:** Clean real-time, immediate quality.
- **Chal:** State size for windows/joins, late data, ordering, performance tuning.

## 4. Workflow Diagram for Every Major Technique (Exam must reproduce)
Practice separate small diagrams for Filtering, Transformation, Aggregation (arrow with window), Enrichment (stream → lookup), Joins (two streams → window → join), ETL pipeline.

## 5. Quick Revision Box
**Techniques:** Filter → Transform → Aggregate → Enrich → Join (stream-stream, stream-table) → Window (tumbling/sliding/session) → Clean (missing/dup/invalid/format) → ETL
**Mnemonic:** FT A E J W C E

---

# Q16. Query Optimization for Streaming Workloads 🔥 VERY HIGH PRIORITY

## 1. Introduction
Streaming queries run continuously over unbounded data. Without optimization, latency blows up, CPU/mem bottleneck, throughput drops. Optimization keeps per-event cost low.

## 2. Concepts

- **Streaming Query vs Traditional:** Traditional runs once, terminates, on bounded table. Streaming is continuous, never ends, on unbounded stream, produces incremental results. Continuous Query = registered, re-evaluated as data arrives (source: CQs).
- **Query Execution Plan:** Sequence of operators (scan → filter → join → aggregate → sink) the engine executes. Optimizer chooses efficient ordering.
- **Importance:** High latency, CPU, memory bottlenecks, throughput goals.

## 3. Techniques (All present in sources)

### A. Predicate Pushdown
- Push filter early (before join/aggregate/window) to reduce volume downstream. `SELECT * FROM stream WHERE amount>1000 JOIN ...` → filter before join.

**Before:** `Stream → Join (huge) → Filter` (expensive)
**After:** `Stream → Filter (small) → Join` (cheap)

```mermaid
flowchart LR
    A[Stream] --> B[Join Big]
    B --> C[Filter]
    A2[Stream] --> F[Filter Early - Pushdown]
    F --> J[Join Small]
```

### B. Indexing
- Speeds lookup.
- **Primary Index:** On key (e.g., order ID).
- **Secondary Index:** On non-key (e.g., customer).
- **Time-based Index:** On event time for window queries. Enables fast range seek on windows.

### C. Incremental Processing
- Avoid recomputing whole window. Keep state, update incrementally per new event. For counts, add 1 rather than recount from scratch. Efficient state storage (RocksDB).

### D. Window Query Optimization
- **Appropriate window size:** Smaller window → less state + lower latency but coarser insight; larger → more accurate but higher state/latency. Tune to SLA.
- **Incremental aggregation:** Combine per-event partial aggregates: `sum += new - expired`.
- **Efficient state storage:** Keep only needed window state, expire old.

### E. Parallel Query Execution
- Partition by key, parallel operators across nodes (shuffle by key). Use `PARALLEL` hint equivalent. Scales throughput linearly.

### F. Additional Techniques (per source extended)
- Caching/state reuse, micro-batch sizing (Spark), backpressure handling, partition parallelism.

## 4. Advantages / Limitations
- **Adv:** Lower latency, higher throughput, less CPU/mem, scalable.
- **Lim/Challenges:** Correctness vs speed trade-off, late data handling, state size, complexity of cost estimation for continuous plan.

## 5. Before vs After Diagrams

**Query Plan Before Optimization:**
```
Stream Scan (all) → Window (huge) → Join (cross) → Filter (late)
```

**After Optimization:**
```
Stream Scan → Filter Pushdown (small) → Indexed Lookup → Incremental Window (small state) → Parallel Execution
```

## 6. Worked Example
Query: `SELECT user, AVG(amount) FROM transactions STREAM WINDOW 1min WHERE amount>500 GROUP BY user HAVING avg>1000`
- Without: Scan all transactions, window all, then filter → large state.
- With: Filter `amount>500` pushed before window → less state, index on user + time, incremental avg (`sum/count`), parallel by user key → latency from seconds to ms.

## 7. Quick Revision Box
**Keywords:** Continuous Query, Execution Plan, Predicate Pushdown (early filter), Index (primary/secondary/time), Incremental (update not recompute), Window size/aggregation/state, Parallel by partition

---

# Q17. Message Queues and Event-Driven Architectures ⭐ HIGH PRIORITY

## 1. Definitions
- **Message Queue:** Asynchronous communication component with Producer → Queue/Broker (stores durable) → Consumer (pulls). Decouples. Examples Kafka, RabbitMQ (per source where mentioned).
- **Event:** Significant occurrence (order placed, sensor threshold crossed) with payload.
- **Event Producers / Consumers:** Producers emit events; consumers react.
- **Event-Driven Architecture (EDA):** System where components communicate via events asynchronously, loosely coupled, via broker. Each service reacts to events streams.

## 2. Workflow

```mermaid
flowchart TD
    P[Event Producer] --> Q[Queue/Broker - Durable Log]
    Q --> C1[Consumer 1 - Inventory]
    Q --> C2[Consumer 2 - Analytics]
    Q --> C3[Consumer 3 - Notification]
    P -. Async .-> Q
    Q -. Decoupled .-> C
```

Message Queue vs EDA: Queue is infrastructure; EDA is pattern built on top (multiple queues, routing, choreography).

## 3. Characteristics
- **Asynchronous:** Producer not blocked.
- **Decoupling:** Temporal (not same time) + spatial (not same host).
- **Reliability:** Persistent queue survives consumer downtime; replay.
- **Scalability:** Add consumers to scale; partition.

## 4. Examples
- Kafka for high-throughput logs, RabbitMQ for traditional queues where supported by source mention.
- Order service emits `OrderCreated` → Inventory, Payment, Notification consumers independent.

## 5. Advantages
Loose coupling, independent scaling, resilience, extensibility (add consumer without producer change).

## 6. Challenges
Ordering guarantees, exactly-once, operational monitoring, poison messages, backpressure.

## 7. Diagram — Combined

```mermaid
flowchart LR
    Prod[Producer] --> Brok[Broker - Topic Queue]
    Brok --> ConsA[Consumer Group - Scale]
    Brok --> ConsB[Another Service]
```

## 8. Quick Revision Box
**Components:** Producer → Queue/Broker (durable) → Consumer; Events; EDA = async + decoupled
**Adv:** Async, decoupled, reliable, scalable
**Example:** OrderCreated event → 3 consumers

---

# Q18. Techniques for Real-Time Data Optimization and Efficient Streaming Processing ⭐ HIGH PRIORITY

## 1. Introduction
Real-time optimization is the continuous tuning to achieve low latency + high throughput + efficient resource use. Not one technique but a toolkit applied across pipeline.

## 2. Techniques (Exhaustively per sources, mapped to metrics)

| Technique | Latency | Throughput | Resource | How |
|---|---|---|---|---|
| **Filtering (predicate pushdown early)** | ↓ | ↑ | CPU ↓ | Drop irrelevant before heavy ops |
| **Batching / Micro-batching (where stated)** | Trade-off: small batch ↓ latency, larger ↑ throughput | ↑ | Network ↓ per msg | Spark micro-batch bundles per interval |
| **Partitioning** | ↓ via parallel | ↑ | Scale out | Key hash partition across brokers/task slots |
| **Parallelism** | ↓ | ↑ | Scale horizontal | Parallel operators per partition (`PARALLEL n`) |
| **Caching / State** | ↓ | ↑ | Mem | Reuse state, RocksDB backend, keep incremental state |
| **Incremental Computation** | ↓ | ↑ | CPU ↓ | Update aggregates vs recompute entire window |
| **Windowing (tuning)** | Size tunes latency vs accuracy | — | Mem/state | Choose tumbling vs sliding vs session per use; appropriate size |
| **Query Optimization** | ↓ | ↑ | ↓ | Predicate pushdown, join order, index |
| **Scalability (horizontal)** | ↓ under load | ↑ | Cluster ↑ | Add TaskManagers/Brokers |
| **Backpressure handling** | Avoid spike latency | Steady | Buffer control | If present in source: throttle source when downstream slow; monitor |
| **Fault Tolerance (checkpoint)** | Avoid redo latency spike | Steady | Storage for snapshots | Periodic checkpoint/ WAL ensures fast recovery |

Relate each to: latency (ms), throughput (events/sec), resource utilization (CPU/mem/network).

## 3. Detailed Notes per Technique (Source-derived)
- **Filtering:** As Q15.
- **Partitioning & Parallelism:** See Kafka partitions, Pig `PARALLEL`, Spark parallelism; scale by key.
- **Caching/State:** Flink state backend, Spark checkpoint.
- **Incremental:** For windows: maintain running sum/count, remove expired.
- **Windowing:** See Q15 types.
- **Query Optimization:** See Q16.
- **Scalability & Backpressure:** If source mentions backpressure, note as feedback mechanism to avoid OOM; otherwise omit as unsupported.

## 4. Advantage of Optimized Pipeline
Meets SLA (<100ms), sustains peak velocity, cost-efficient.

## 5. Diagram — Optimized Pipeline

```mermaid
flowchart LR
    S[Source] --> F[Early Filter]
    F --> P[Partitioned Parallel]
    P --> W[Window Incremental State Cache]
    W --> Q[Optimized Query - Pushdown/Index]
    Q --> SC[Scalable Sinks + Checkpoint]
```

## 6. Quick Revision Box
**Toolkit:** Filter → Partition/Parallel → Cache/State → Incremental → Window → Query Opt → Scale → Fault Tolerance

---

# COMPLETE SOURCE COVERAGE — Supplementary Material

This section ensures every important topic, heading, subheading, table, command, syntax, and example from the three extracted sources appears somewhere, even if not directly covered by a 15-mark question. It is organized by Unit for quick lookup.

## Unit IV Complete Topic Coverage

### HBase Extended
- All features (Q1), data model components (Q2), implementation steps (Q1.7), clients (Q1.9), Java examples (Q1.10), praxis (Q1.12) already main. Additional preserved:
  - Fault tolerance via replication & redistribution explicit.
  - Integration components list: HDFS, Hive, MapReduce, Spark explicitly named.
  - Monitoring: metrics, node status, data distribution via HBase UIs.
  - Compaction types minor/major, region splitting trigger threshold.
  - WAL, MemStore, BlockCache internal (from source architecture explanation).

### Pig Extended
- **Pig on Hadoop:** HDFS blocks & replication, Map-Shuffle-Reduce phases detailed with Mary word-count walkthrough, shuffle hashing by key.
- **Pig Latin Concepts:** Dataflow DAG, no if/for, focus on data flow, integration with control flow (external script).
- **Query vs Dataflow:** SQL what vs Pig how, temp table/subquery inversion problem.
- **Pig vs MapReduce:** Standard ops handling skew, rebalancing, optimization & type checking advantages.
- **Pig Data Model Full:** Scalar table, complex examples, Null semantics, Schema lax rules, contagious no-schema, Cast table allowed/disallowed, bytearray via loader.
- **Operators Full List:** FOREACH, FILTER, GROUP (including group all, two keys), ORDER BY, DISTINCT, JOIN (inner, left outer, right outer, full outer, left semi, cartesian, map-side with MAPJOIN hint, multi-join, self-join), LIMIT, SAMPLE, PARALLEL, UDF REGISTER/DEFINE/InvokeFor*.
- **Grunt Full:** Start local vs cluster, history/editing, Tab command completion no filename, Pig Latin entry no exec until STORE/DUMP, error re-entry, HDFS fs commands, deprecated old commands, sh local shell, kill/exec/run with param handling.
- **Development & Testing:** Syntax highlighting editors, -check/-dryrun, DESCRIBE schemas, EXPLAIN logical/physical/MR plans with diagram references Fig5.10.2-5.10.7, ILLUSTRATE sample, Statistics (StartedAt, FinishedAt, Input/Output/Counters/spills/DAG), JobTracker web logs, Debugging tips (local, turn off features), PigUnit (PigTest, pigunit.jar, ant jar pigunit-jar, assertOutput, manufactured data).

### Hive Extended
- **Features Full:** HiveQL, schema-on-read, metastore RDBMS, partitioning/bucketing, ecosystem integration, UDF/UDA extensibility, optimization (query, predicate pushdown, join).
- **Data Types Full:** All primitive ranges, Complex array/map/struct/uniontype.
- **File Formats Full:** TextFile, SequenceFile, ORC (columnar best compression), Parquet (columnar Spark), Avro (schema evolution), RCFile (row groups) with choice guidance.
- **DDL Full:** CREATE DATABASE (LOCATION, COMMENT, IF NOT EXISTS, SCHEMA alias), SHOW/DESCRIBE/USE/DROP with CASCADE/RESTRICT, ALTER DATABASE DBPROPERTIES, CREATE TABLE with COMMENT, TBLPROPERTIES, LOCATION, last_modified_by/time, SHOW TABLES (IN db), DESCRIBE EXTENDED, managed vs external tableType, LIKE copy, partitioned tables (country=CA/state=AB directories, partition filters, SHOW PARTITIONS, partitionKeys), external partitioned (year/month/day), S3 archiving via distcp + ALTER SET LOCATION + rm, customizing storage ROW FORMAT DELIMITED TERMINATED, STORED AS TEXTFILE/SEQUENCEFILE/RCFILE, INPUTFORMAT/OUTPUTFORMAT/SerDe/WITH SERDEPROPERTIES, DROP TABLE, ALTER TABLE RENAME, ADD PARTITION with LOCATION, SET LOCATION, DROP PARTITION, CHANGE COLUMN ... AFTER, ADD COLUMNS, REPLACE COLUMNS, SET TBLPROPERTIES, SET FILEFORMAT, SERDEPROPERTIES.
- **DML Full:** LOAD DATA LOCAL INPATH OVERWRITE INTO TABLE PARTITION, INSERT OVERWRITE/INTO TABLE PARTITION SELECT, dynamic partition (PARTITION(country,state) SELECT ..., se.cnty, se.st), CREATE TABLE AS SELECT, INSERT OVERWRITE LOCAL DIRECTORY SELECT, multiple INSERTs via FROM ... INSERT ..., custom output limited.
- **Queries Full (5.15):** SELECT FROM, projection, ARRAY[0], MAP["key"], STRUCT dot, regex `price.*`, computing upper/round, arithmetic operators, functions (math, agg with hive.map.aggr, table-generating explode/parse_url_tuple requiring alias, other string/map/array/json/timestamp), LIMIT, column alias AS, nested FROM (SELECT ...) e SELECT, CASE WHEN THEN ELSE END, local mode avoidance MapReduce, WHERE filters + alias gotcha, predicate operators, LIKE/RLIKE, GROUP BY, HAVING, JOINs (inner, left outer gotcha, right outer, full outer, left semi, cartesian, map-side MAPJOIN hint, DISTRIBUTE+SORT optimization), ORDER BY vs SORT BY (total vs local) vs DISTRIBUTE BY + SORT BY vs CLUSTER BY shorthand, CAST (implicit promotion, binary via string), sampling TABLESAMPLE BUCKET ON rand(), TABLESAMPLE PERCENT, numbers_bucketed CLUSTERED BY INTO BUCKETS, UNION ALL with SORT.

## Unit V Complete Topic Coverage

### Streaming Introduction (Q9)
- Traditional vs streaming, examples (social, purchase, credit card, mobile, IoT, GPS, stock, surveillance, healthcare), continuous, high velocity, large volume, time sensitivity, unbounded definitions.

### Real-Time Processing (Q9)
- Goal low latency, 5-step workflow (generation→collection→processing→analysis→action), latency types, requirements (low latency, high throughput, scalability, reliability, fault tolerance, hard/soft real-time).

### Batch vs Stream (Q10)
- Batch workflow characteristics, stream workflow, comparison table every row, hybrid e-commerce example, diagrams.

### Kafka (Q11)
- Definition, purpose, producer/topic/partition/broker/cluster/leader/follower/replication, consumer/group/partition assignment/offset/message flow/storage/reliability/fault tolerance/ZooKeeper/KRaft advantages, applications, diagrams.

### Spark Streaming (Q12)
- Spark foundation, streaming need, sources, micro-batching, DStreams/Structured Streaming, transformations (map/filter/reduce/window), output, fault tolerance via WAL/checkpoint/lineage, scalability, apps, diagrams.

### Flink (Q13)
- Definition, architecture JobManager/TaskManager/state/checkpoint, event-time vs processing time, watermarks, stateful, windows, stream joins, low latency, fault tolerance via snapshots, comparison table Kafka/Spark/Flink.

### Applications (Q14)
- All six domains with workflows: fraud, health wearables, smart cities traffic+environment, e-commerce recommendation/behavior, plus cybersecurity/telecom/manufacturing/social media per full list.

### Data Manipulation (Q15)
- Filtering, transformation, aggregation, enrichment, joins (stream-stream, stream-table), windows (tumbling/sliding/session), cleaning (missing/duplicate/invalid/format), real-time ETL (Extract-Transform-Load) with workflows per technique, Kafka/Spark/Flink DSL hints.

### Query Optimization (Q16)
- Streaming vs traditional vs continuous query, execution plan, importance (latency/CPU/memory/throughput), predicate pushdown, indexing (primary/secondary/time), incremental processing, window optimization (size, incremental aggregation, efficient state), parallel execution, before-after diagrams, worked example with AVG.

### Message Queues & EDA (Q17)
- Queue definitions (producer/queue/broker/consumer), events/producers/consumers, EDA async/decoupling/reliability/scalability, Kafka/RabbitMQ example, workflows, advantages/challenges, architecture diagram.

### Real-Time Optimization (Q18)
- All techniques mapped to latency/throughput/resource: filtering, batching, partitioning, parallelism, caching/state, incremental, windowing, query optimization, scalability, backpressure/fault tolerance conditional.

## Supporting Concepts Not Elsewhere Classified
- Pig's `NULL` viral behavior, bincond ternary `?:`, UDF InvokeForInt/Long/Float/Double/String.
- Hive's `hive.map.aggr`, `hive.exec.mode.local.auto`, `hive.enforce.bucketing`.
- Streaming example list full re-preserved for exam examples.

## Commands and Syntax Consolidated

**HBase:** `create`, `put`, `get`, `scan`, `disable`, `drop`, `describe`, `status`

**Pig:** `LOAD ... USING ... AS ...`, `STORE ... INTO ... USING ...`, `DUMP`, `FOREACH ... GENERATE`, `FILTER ... BY ...`, `GROUP ... BY ...`, `ORDER ... BY ...`, `DISTINCT`, `JOIN ... BY ...`, `LIMIT n`, `SAMPLE`, `PARALLEL n`, `REGISTER ...`, `DEFINE ...`, `DESCRIBE`, `EXPLAIN`, `ILLUSTRATE`, Grunt `fs -ls/-cat/-mkdir/-cp/-mv/-rm/-du/-stat`, `copyFromLocal`, `copyToLocal`, `rmr`, `sh`, `kill`, `exec`, `run`

**Hive:** `CREATE DATABASE ... LOCATION ... COMMENT`, `USE`, `DROP DATABASE ... CASCADE`, `ALTER DATABASE ... SET DBPROPERTIES`, `CREATE TABLE ... TBLPROPERTIES ... LOCATION`, `CREATE EXTERNAL TABLE ... LOCATION`, `CREATE TABLE ... PARTITIONED BY ...`, `SHOW PARTITIONS`, `LOAD DATA LOCAL INPATH ... OVERWRITE INTO TABLE ... PARTITION`, `INSERT OVERWRITE TABLE ... PARTITION (...) SELECT`, `CREATE TABLE AS SELECT`, `INSERT OVERWRITE LOCAL DIRECTORY`, `ALTER TABLE ... RENAME TO`, `ADD PARTITION ... LOCATION`, `SET LOCATION`, `DROP PARTITION`, `CHANGE COLUMN ... AFTER`, `ADD COLUMNS`, `REPLACE COLUMNS`, `SET TBLPROPERTIES`, `SET FILEFORMAT`, `SELECT ... LIMIT`, `CASE WHEN ... END`, `WHERE ... LIKE/RLIKE`, `GROUP BY`, `HAVING`, `JOIN` family + `/*+ MAPJOIN() */`, `ORDER BY`/`SORT BY`/`DISTRIBUTE BY`/`CLUSTER BY`, `CAST(x AS type)`, `TABLESAMPLE(BUCKET n OUT OF m ON rand())`, `UNION ALL`

**Streaming Ops:** `filter`, `map`, `reduce`, `window`, `groupByKey`, `windowedBy`, `count`, `join`

## Important Definitions Consolidated
HBase, Row Key, Column Family, Cell, Region, HMaster, RegionServer, ZooKeeper, Pig, Pig Latin, Grunt, PigUnit, Hive, HiveQL, Metastore, Partition, Bucket, Streaming, Bounded/Unbounded, Real-Time Processing, Kafka Topic/Partition/Broker/Producer/Consumer/Group, Spark Streaming DStream, Flink Event-Time, Message Queue, Event-Driven Architecture, Filtering, Aggregation, Enrichment, Window Types, Predicate Pushdown, Continuous Query, Execution Plan, Incremental Processing.

## Important Technical Keywords Master List
HBase, Bigtable, Column-Family, Linear Scalability, High Availability, Eventual Consistency, Fault Tolerance, HDFS, Row Key, Column Family, Column Qualifier, Cell, Timestamp, Version, Region, RegionServer, HMaster, ZooKeeper, HFile, WAL, MemStore, BlockCache, CRUD, Java API, Shell, REST, Thrift, Async, Bulk Load, Coprocessor, Pig, Pig Latin, HDFS blocks, Map, Shuffle, Reduce, TOKENIZE, FLATTEN, DAG, Dataflow, UDF, Grunt, local/cluster, fs, copyFromLocal, copyToLocal, rmr, exec/run, PigUnit, JUnit, PigTest, Hive, HiveQL, Metastore, Schema-on-read, Partition, Bucket, ORC, Parquet, Avro, RCFile, SequenceFile, TextFile, SerDe, DDL, DML, Partition Filter, Dynamic Partition, LOAD, INSERT, DIRECTORY, SELECT, JOIN, GROUP BY, HAVING, ORDER BY, SORT BY, DISTRIBUTE BY, CLUSTER BY, MAPJOIN, CAST, TABLESAMPLE, UNION ALL, Streaming, Continuous, High Velocity, Unbounded, Low Latency, Throughput, Scalability, Reliability, Fault Tolerance, Hard/Soft Real-Time, Ingestion, Processing, Storage, Visualization, Batch, Micro-batch, DStream, Spark Streaming, Flink, Event-Time, Stateful, Window, Tumbling, Sliding, Session, Stream Join, Message Queue, Producer, Queue/Broker, Consumer, Event, Event-Driven, Asynchronous, Decoupling, Filtering, Transformation, Aggregation, Enrichment, Data Cleaning, Real-Time ETL, Query Optimization, Predicate Pushdown, Index (Primary/Secondary/Time), Incremental, Window Optimization, Parallel Execution, Backpressure, Checkpointing.

---

# FINAL PRIORITY REVISION LIST

### Tier 1 — Must Study (Non-negotiable for 60%+)
1. **Q2 HBase Data Model** — sparse, region, versioning, retrieval
2. **Q1 HBase Architecture + Implementation** — often combined as single 15m
3. **Q10 Batch vs Stream** — guaranteed comparison table question
4. **Q11 Kafka Architecture** — Producer/Topic/Partition/Broker/Group/ZK vs KRaft
5. **Q4 Pig + Pig Latin + MapReduce/DAG** — word-count + top5 example
6. **Q7 Hive + HiveQL** — DDL/DML + partitions + joins + file formats
7. **Q16 Query Optimization** — predicate pushdown + incremental + parallel

### Tier 2 — Should Study (Strong Probability)
8. Q9 Streaming & Real-Time (foundation)
9. Q15 Data Manipulation (filter/trans/agg/enrich/join/window/ETL)
10. Q14 Applications (Fraud/Health/Smart City/E-commerce workflows)
11. Q6 Pig Data Model + Operators (operators table)
12. Q12 Spark Streaming (micro-batch + fault tolerance)
13. Q13 Flink (event-time + stateful)
14. Q8 Pig Development/Debug/PigUnit (DESCRIBE/EXPLAIN/ILLUSTRATE)

### Tier 3 — If Time Permits (Backup)
15. Q3 HBase Clients (Java/REST/Thrift/MapReduce/Spark)
16. Q5 Grunt (HDFS commands + exec vs run)
17. Q17 Message Queues & EDA
18. Q18 Real-Time Optimization Toolkit

---

# One-Day Revision Plan (8–10 Hours)

| Slot | Duration | Topic |
|---|---|---|
| 1 | 1.5h | Q1+Q2 HBase full (architecture + data model + 9 steps) |
| 2 | 1.5h | Q10 Batch vs Stream table + hybrid diagram |
| 3 | 1.5h | Q11 Kafka (diagram 2x) + ZK/KRaft |
| 4 | 1.5h | Q4 Pig Latin + MapReduce + Q6 Data Model |
| 5 | 1.5h | Q7 Hive (DDL/DML + 4 joins + file formats) |
| 6 | 1.5h | Q16 Query Optimization + Q15 Manipulation |
| 7 | 1h | Q9 + Q14 Applications (4 workflows) + Q12/13 Spark/Flink |
| 8 | 0.5h | Q8 + Q5 (DESCRIBE/EXPLAIN/ILLUSTRATE/PigUnit + Grunt) |

Include 10 min per hour to redraw one diagram from memory.

---

# Last-Minute 2-Hour Revision Plan

**Min 0–20:** Q2 HBase Data Model (Table→Region + Cell) + Q1 arch single diagram
**Min 20–40:** Q10 Table (latency, data bounded, storage, complexity, cost, examples) + hybrid
**Min 40–60:** Q11 Kafka (flow Producer→Partition→Broker→Consumer Group) + ZK/KRaft diff
**Min 60–80:** Q4 Pig word-count + top5 template + Q7 Hive partitioned vs external
**Min 80–100:** Q16 (predicate pushdown before join) + Q15 window types (tumbling/sliding/session)
**Min 100–120:** Q14 Fraud & Health workflow + Q12 micro-batch vs Flink event-time

---

# Important Diagrams to Practice (Exam-Mandatory)

1.  HBase Architecture (Client→ZK→HMaster→RegionServer→HDFS)
2.  HBase Data Model Hierarchy (Table→Region→RowKey→CF→Cell→Version)
3.  HBase Region Splitting / Distribution
4.  Pig on Hadoop (Pig→Compiler→MR Jobs →HDFS)
5.  Map-Shuffle-Reduce Phases (Mary word-count)
6.  Pig Latin DAG (LOAD→FILTER→JOIN→GROUP→FOREACH→ORDER→STORE)
7.  Grunt Interaction (User→Grunt→Compiler/HDFS/JobTracker)
8.  Pig Development Cycle (Check→Describe→Illustrate→Local→Explain→PigUnit)
9.  Hive Architecture (UI→Driver→Metastore→MR/Tez/Spark→HDFS)
10. Hive Query Workflow (Parse→Optimize→Execute)
11. Streaming 4-Layer Architecture (Source→Ingest→Process→Store→Visualize)
12. Real-Time 5-Step Workflow (Generate→Collect→Process→Analyze→Act)
13. Batch Workflow vs Stream Workflow (side-by-side)
14. Hybrid E-commerce Architecture
15. Kafka Architecture + Message Flow + Consumer Group
16. Spark Streaming Micro-batch
17. Flink JobManager→TaskManager with State
18. Filtering / Transformation / Aggregation / Enrichment / Joins single diagrams
19. Real-Time ETL (Extract→Transform→Load)
20. Predicate Pushdown Before vs After
21. Incremental Window vs Recompute
22. Parallel Execution by Partition
23. Message Queue (Producer→Broker→Consumers)
24. Event-Driven (Event→Broker→Multiple Services)

*Practice each in <2 min, label all arrows.*

---

# Important Commands and Syntax to Memorize

**HBase Shell:** `create 'tab','cf'`, `put 'tab','rk','cf:cq','val'`, `get 'tab','rk'`, `scan 'tab',{STARTROW=>'a',STOPROW=>'z'}`, `disable`/`drop`

**Pig Latin Core Template:**
```pig
data = LOAD 'file' USING PigStorage(',') AS (f1:int, f2:chararray);
flt = FILTER data BY f1 > 10;
grp = GROUP flt BY f2;
res = FOREACH grp GENERATE group, COUNT(flt);
STORE res INTO 'out';
```

**Pig Operators:** `FOREACH`, `FILTER`, `GROUP BY`, `JOIN ... BY`, `ORDER BY`, `DISTINCT`, `LIMIT`, `SAMPLE 0.1`, `PARALLEL 10`, `DESCRIBE`, `EXPLAIN`, `ILLUSTRATE`

**Hive DDL/DML:** `CREATE DATABASE ... LOCATION`, `CREATE TABLE ... PARTITIONED BY (...)`, `CREATE EXTERNAL TABLE ... LOCATION`, `SHOW PARTITIONS`, `ALTER TABLE ... ADD PARTITION`, `LOAD DATA LOCAL INPATH 'path' OVERWRITE INTO TABLE tab PARTITION(...)`, `INSERT OVERWRITE TABLE ... PARTITION ... SELECT ...`, `INSERT OVERWRITE LOCAL DIRECTORY '...' SELECT ...`

**Hive Queries:** `SELECT ... WHERE ... GROUP BY ... HAVING ...`, `JOIN ... ON ...`, `/*+ MAPJOIN(small) */`, `ORDER BY` (total) vs `SORT BY` (local), `DISTRIBUTE BY + SORT BY`, `CLUSTER BY`, `CAST(x AS FLOAT)`, `TABLESAMPLE(BUCKET n OUT OF m ON rand())`, `UNION ALL`

**Streaming:** `stream.filter(...).window(TumblingWindow.of(minutes(1))).aggregate(...)`, `kafka: topic partition`

---

# Important Comparison Tables

## Hive File Formats
See Q7 table: TextFile vs Sequence vs ORC vs Parquet vs Avro vs RCFile

## ORDER vs SORT vs DISTRIBUTE+ SORT vs CLUSTER
- ORDER BY = total order, single reducer, slow
- SORT BY = per reducer local order, fast
- DISTRIBUTE BY + SORT BY = control shuffle partition + sort within
- CLUSTER BY = shorthand for same columns DISTRIBUTE+SORT asc

## Spark vs Flink vs Kafka (Processing)
See Q13 comparison table

---

# Frequently Repeated Technical Keywords

HBase, Region, Row Key, Column Family, Cell, Version, HMaster, RegionServer, ZooKeeper, HDFS, Pig, Pig Latin, DAG, Grunt, PigUnit, Hive, HiveQL, Metastore, Partition, Bucket, ORC, Parquet, Batch, Streaming, Unbounded, Latency, Throughput, Kafka, Topic, Partition, Broker, Producer, Consumer, Consumer Group, Replication, Offset, Micro-batch, DStream, Flink, Event-Time, Stateful, Window, Tumbling/Sliding/Session, Stream Join, Message Queue, Event-Driven, Predicate Pushdown, Incremental, Parallel

*If you see these words in the question, recall the corresponding Q number diagram.*

---

# Ultra-Short Final Revision Notes (8–15 Bullets per Major Question)

**Q1 HBase:** NoSQL on HDFS | Bigtable model | Column-family sparse | Linear scale HA eventual+fault tolerant | HMaster manage RegionServer serve ZK协调 HDFS store | 9 steps Hadoop→install→config→start→design→create→interact→monitor→backup | Clients Java/Shell/REST/Thrift/Async/MR/Spark | Praxis model/ingest/retrieval/index/version/bulk/replication | Uses time-series IoT

**Q2 Data Model:** Table sparse unbounded | Row Key lexicographic unique design crucial | CF static grouping defined at create | Qualifier dynamic per row | Cell = rk+cf+cq+ts+val | Versions timestamped keep N | Region contiguous key range unit of distribution on one RS | Sparse no NULL cell | Sorting enables range scan | Get point Scan range Filter | Example rk001 cf:personal:name

**Q4 Pig:** Engine parallel on Hadoop | HDFS blocks replicated Pig uses for input/intermediate/output | MR map(shuffle)reduce | Word count Pig LOAD TOKENIZE FLATTEN GROUP COUNT DUMP | Dataflow DAG not control flow no if/for | SQL what vs Pig how (temp table problem) | Pig vs MR provides join/filter/etc handles skew optimization type system low cost | Top5 example Users→filter age 18-25 → join Pages → group url → count → order → limit

**Q5 Grunt:** Shell interactive grunt> | pig -x local / pig cluster | history Tab command not file | Pig Latin no exec until STORE/DUMP but syntax check | re-enter alias last wins | HDFS fs -ls -cat -mkdir -cp -mv -rm -rmr copyFromLocal copyToLocalDeprecated plus sh | kill jobid exec isolated run imported exec vs run

**Q6 Data Model:** Scalar int long float double chararray bytearray | Complex tuple() bag{} map[] | Null unknown viral | Schema lax AS truncation padding contagious | Casts (int) widening implicit | Ops LOAD STORE DUMP FOREACH FILTER GROUP ORDER DISTINCT JOIN LIMIT SAMPLE PARALLEL REGISTER UDF

**Q7 Hive:** Warehouse SQL on Hadoop Facebook | HiveQL schema-on-read metastore RDBMS partition bucket UDF UDA opt pushdown/joins | Primitive ranges + ARRAY MAP STRUCT UNIONTYPE | Formats Text Sequence ORC Parquet Avro RCFile anal ORC/Parquet | DDL CREATE DATABASE LOCATION COMMENT SHOW DESCRIBE USE DROP CASCADE ALTER DBPROPERTIES CREATE TABLE TBLPROPERTIES managed vs external LOCATION LIKE partitioned country/state partitioned external S3 distcp STORED AS SerDe INPUTFORMAT | DML LOAD DATA LOCAL INPATH OVERWRITE INTO PARTITION INSERT OVERWRITE SELECT dynamic PARTITION(...) CREATE AS SELECT DIRECTORY multiple INSERT FROM | Queries SELECT collection ops explode CASE WHERE LIKE/RLIKE GROUP HAVING JOIN types MAPJOIN ORDER/SORT/DISTRIBUTE/CLUSTER CAST TABLESAMPLE UNION | Avoid MR for SELECT * partition filter local.auto

**Q8 Pig Dev:** Highlight -check -dryrun DESCRIBE schema EXPLAIN logical→physical→MR ILLUSTRATE sample Statistics StartedAt FinishedAt DAG JobTracker logs local turn off feature PigUnit PigTest pigunit.jar ant jar pigunit-jar assertOutput | Workflow Check→Describe→Illustrate→Local→Explain→PigUnit→Cluster

**Q9 Streaming:** Continuous unbounded high velocity large volume time sensitivity | Examples social purchase credit IoT GPS stock surveillance health | Streaming definition endless sequence | RT goal low latency 5 steps generate→collect→process→analyze→act latencies ingest+process+response | Req low latency high throughput scalability reliability fault tolerance hard vs soft | Arch sources→ingest Kafka→process Flink/Spark→store→visualize | Adv instant Adv Chal complex state exactly-once | Apps banking fraud healthcare wearables transport smart city e-commerce recommend telecom

**Q10 Batch vs Stream:** Batch bounded accumulate store trigger batch process high latency min-hr | Stream unbounded per-event low ms-sec | Table latency/response data bound storage order complexity cost scalability examples payroll vs fraud | Use batch when latency tolerable | Stream when immediate | Hybrid speed layer stream approx + batch historical accurate serving merges e-commerce recommend

**Q11 Kafka:** Distributed streaming publish/subscribe store fault tolerant | Producer topic partition ordered immutable per partition Leader on Broker Followers replicate Cluster | Leader follower ISR failover | Consumer group partition assignment one per consumer offset committed replay | Flow producer hash partition append log replicate ack poll commit rebalance | ZK external coordination vs KRaft internal Raft simpler scalable | Adv high throughput replay decoupled | Ex order pipeline

**Q12 Spark Streaming:** Unified engine extend streaming | Need sources Kafka Flume Kinesis Socket | Micro-batch interval → RDD DStream/Structured Streaming micro-batch | Arch receiver micro-batch transformations map/filter/reduce/window output WAL checkpoint | Fault scalable via lineage checkpoint | Adv unified batch/stream | Lim micro-batch latency not per-event

**Q13 Flink:** True streaming low latency exactly-once | Architecture JobManager TaskManager state RocksDB checkpoint | Event-time via event timestamp vs processing time watermark late data | Stateful exact via snapshots | Windows tumbling sliding session joins | Low latency pipelined | Comparison table latency model state ordering

**Q14 Applications:** Fraud → Kafka → scoring → block/alert | Healthcare wearable HR/BP/O2/glucose → threshold → alert EHR | Smart City GPS/camera → congestion → signal reroute + environment | E-commerce click→recommend behavior | Also telecom/manuf/cyber/social

**Q15 Manipulation:** Filter relevant ↓volume | Transform convert UF | Aggregation sum/count/avg per window | Enrichment + reference lookup join | Joins stream-stream windowed stream-table lookup | Windows tumbling non-overlap sliding overlap session gap | Cleaning missing dup invalid format | Real-time ETL extract Kafka transform clean/filter/agg/enrich/window load sink | Kafka Streams DSL etc.

**Q16 Query Opt:** Streaming continuous never ends vs traditional once bounded plan operator sequence | Importance latency CPU mem throughput | Techniques predicate pushdown early filter before join | Index primary secondary time | Incremental update not recompute state RocksDB | Window size incremental state | Parallel by key partition | Before huge window join filter late After filter early indexed incremental parallel | Example avg amount>500 grouped incremental.

**Q17 MQ & EDA:** Message Queue async Producer→Queue/Broker durable→Consumer decoupled | Event occurrence payload producers consumers | EDA system communicates via events async loosely coupled | Workflow producer async queue broker decoupled consumers | Example OrderCreated → inventory/payment/notification | Adv decoupled scalable reliable extensible | Chal ordering exactly-once poison backpressure

**Q18 Optimization Toolkit:** Filter ↓lat ↑thr | Batching micro small↓lat large↑thr | Partitioning parallel ↓lat ↑thr | Parallelism scale out | Caching/state RocksDB ↓lat | Incremental window Avoid recompute | Windowing size tune latency vs accuracy | Query opt pushdown index | Scalability horizontal | Backpressure throttle downstream slow | Fault checkpoint WAL | Pipeline filter→partition→window incremental→query→scale.

---

> **Exam Tip:** For any 15-mark question, write: Definition (2m) → Diagram (2m) → Components/Working steps (5m) → One example with code/syntax (3m) → Table/Advantages/Limitations/Applications (3m). Time: 1.5 min per page, target 45 min per 15m.

*Generated from local extraction of 3 sources covering 58 PDF pages + 2 DOCX, covering all 18 questions. For 4–6 page answers, expand each bullet section with 2–3 explanatory sentences. Practice diagrams blind.*

  █▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█
  █  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀
  ▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀

  Session   Big Data Analytics Units IV-V Study Material
  Continue  opencode -s ses_f88f11796ffeCXXnhkCqWA92MB
