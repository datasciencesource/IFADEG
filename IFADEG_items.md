# IFADEG Research Instrument – Evaluation Items

The IFADEG Research Instrument contains **26 evaluation items** in three parts:

- **Part 1 – Deployment (D1–D10)**: used for the Deployment Score (DS), Eq. (1)
- **Part 2 – Component verification (C1–C8)**: used for the Component Verification Score (CVS), Eq. (2)
- **Part 3 – Workflow validation (W1–W8)**: used for the Workflow Validation Score (WVS), Eq. (3)

## Scoring

Each item receives a graded score:

| Score | Meaning |
|:---:|---|
| 2 | Passed at the first attempt / fully met |
| 1 | Passed after a retry / partly met |
| 0 | Failed |
| NR | Not reached (an earlier stage failed after three attempts) |

The maximum total is 52 points (20 + 16 + 16).

## Part 1 – Deployment (D1–D10)

| Item | Check | Verification method | Success criterion |
|---|---|---|---|
| D1 | Hadoop installed | `hadoop version`; installation directory | Hadoop 2.10.2 reported |
| D2 | NiFi installed | `nifi.sh` and `nifi-api-1.28.1.jar` present | Both files exist |
| D3 | Connector/J installed | JAR in NiFi driver directory | File exists, not empty |
| D4 | MySQL installed | `mysql --version` | Version 8.x |
| D5 | phpMyAdmin installed | `dpkg -s phpmyadmin` | `install ok installed` |
| D6 | Hadoop daemons running | `jps` | All five daemons listed (NameNode, DataNode, SecondaryNameNode, ResourceManager, NodeManager) |
| D7 | NiFi service running | `nifi.sh status` | Reports running |
| D8 | MySQL service running | `systemctl is-active mysql` | `active` |
| D9 | NiFi web UI reachable | HTTPS request to `https://localhost:8443/nifi/` | HTTP 200 or 302 |
| D10 | phpMyAdmin web UI reachable | HTTP request to `http://localhost/phpmyadmin/` | HTTP 200 |

## Part 2 – Component verification (C1–C8)

| Item | Check | Verification method | Success criterion |
|---|---|---|---|
| C1 | HDFS healthy | `hdfs dfsadmin -report`; `hdfs dfsadmin -safemode get` | ≥ 1 live DataNode and safe mode OFF |
| C2 | HDFS read/write works | Write and read a test file in `/big_data` | Content returned |
| C3 | NiFi API accepts login | `POST /nifi-api/access/token` | HTTP 201 |
| C4 | MySQL accepts user connections | `mysql -u usertest -e "SELECT 1"` | Returns 1 |
| C5 | Database exists | `SHOW DATABASES LIKE 'dbtest'` | 1 row |
| C6 | Table exists | `SHOW TABLES IN dbtest LIKE 'table_stock'` | 1 row |
| C7 | phpMyAdmin login works | Browser login as `usertest` at `http://localhost/phpmyadmin/` | Dashboard shown |
| C8 | NiFi GUI login works | Browser login as `admin` at `https://localhost:8443/nifi/` | Canvas shown |

## Part 3 – Workflow validation (W1–W8)

| Item | Check | Verification method | Success criterion |
|---|---|---|---|
| W1 | Source records ingested | ExecuteSQLRecord statistics | FlowFiles out > 0 |
| W2 | Data written to HDFS | `hdfs dfs -ls /big_data` | Non-empty file present |
| W3 | Data read back from HDFS | ListHDFS and FetchHDFS statistics | Success > 0 |
| W4 | Records parsed for export | PutDatabaseRecord input (JSON reader) | FlowFiles in > 0 |
| W5 | Data exported to local MySQL | PutDatabaseRecord statistics | All records written |
| W6 | Record count matches | `COUNT(*)` on source and target\* | Both 125 |
| W7 | Data accuracy | MD5 checksum over all rows on source and target\* | Checksums equal |
| W8 | No processor errors | Bulletin board; failure queues | No ERROR bulletins; queues empty |

\* Source = remote MySQL table `table_stock`; target = local MySQL table `dbtest.table_stock`.

## Workflow

Remote MySQL → ExecuteSQLRecord → PutHDFS (`/big_data`) → ListHDFS + FetchHDFS → PutDatabaseRecord → Local MySQL (phpMyAdmin)
