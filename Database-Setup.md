# Goal
The goal of this part is to make our application scalable (it can handle more users) and fault-tolerant (it keeps working even if a database fails). We use 2 main database techniques:
1. Sharding → split the data into several databases so each one handles less load.
2. Replication → keep a real-time copy of each database, so if one fails, another one takes over.

# MySQL
We chose MySQL as our database system because it is:
* Easy to use and integrate with Flask
* Supports replication and sharding
* Well suited for scalable distributed systems

Each MySQL server runs inside a Docker container.All containers are connected inside the same Docker network, so they can communicate by name (e.g. mysql_s0_primary).

# Architecture Overview
Each shard has the same table (contacts), but stores different data. The Flask app decides which shard to use depending on the user’s email address. Every shard has 2 servers:
* Primary → receives new insertions (writes)
* Replica → automatically copies the data from the Primary (reads)

                     ┌─────────────────────────────┐
                     │        Flask App            │
                     │   (app.py - web server)     │
                     └──────────────┬──────────────┘
                                    │
                    ┌───────────────┴────────────────┐
                    │                                │
            ┌──────────────────┐             ┌──────────────────┐
            │     Shard 0      │             │     Shard 1      │
            │ (mysql_s0)       │             │ (mysql_s1)       │
            ├──────────────────┤             ├──────────────────┤
            │ Primary + Replica│             │ Primary + Replica│
            └──────────────────┘             └──────────────────┘

## Sharding
When a new contact is created in the web app, Flask must decide which database will store it. This happens automatically in the function below:

```
def shard_from_email(email: str) -> int:
    h = hashlib.sha256(email.encode("utf-8")).hexdigest()
    return int(h, 16) % 2
```

To understand this function:
1) Flask takes the contact’s email address (for example: alice@gmail.com)
2) It calculates a hash number
3) It divides that number by 2 (% 2) → this gives either:
* 0 → store data in shard 0
* 1 → store data in shard 1

-->This ensures an even and automatic distribution of contacts across both databases.

## Replication
Each shard uses MySQL replication. <br>
The Primary server is used for insertions and updates and the Replica automatically copies every change made on the Primary.


# Setup Steps
## To start all containers
```
docker compose up -d
```
This starts: 4 MySQL containers (s0_primary, s0_replica, s1_primary, s1_replica) and the Flask web app container (scalable-project-app)

## Configuration of the Primary databases
* For the Shard 0:
```
docker exec -it mysql_s0_primary mysql -uroot -proot -e "
CREATE DATABASE IF NOT EXISTS contactsdb;
USE contactsdb;
CREATE TABLE IF NOT EXISTS contacts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name  VARCHAR(200) NOT NULL,
  email VARCHAR(255) NOT NULL,
  phone VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;"

```
* For the Shard 1:
```
docker exec -it mysql_s1_primary mysql -uroot -proot -e "
CREATE DATABASE IF NOT EXISTS contactsdb;
USE contactsdb;
CREATE TABLE IF NOT EXISTS contacts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name  VARCHAR(200) NOT NULL,
  email VARCHAR(255) NOT NULL,
  phone VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;"

```

## Configuration of the Replica Databases
* For the Shard 0 Replica:

```
docker exec -it mysql_s0_replica mysql -uroot -proot -e "
STOP REPLICA;
RESET REPLICA ALL;
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='mysql_s0_primary',
  SOURCE_USER='repl',
  SOURCE_PASSWORD='replpass',
  SOURCE_AUTO_POSITION=1;
CHANGE REPLICATION FILTER REPLICATE_WILD_IGNORE_TABLE=('mysql.%');
START REPLICA;"
```

* For the Shard 1 Replica:
```
docker exec -it mysql_s1_replica mysql -uroot -proot -e "
STOP REPLICA;
RESET REPLICA ALL;
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='mysql_s1_primary',
  SOURCE_USER='repl',
  SOURCE_PASSWORD='replpass',
  SOURCE_AUTO_POSITION=1;
CHANGE REPLICATION FILTER REPLICATE_WILD_IGNORE_TABLE=('mysql.%');
START REPLICA;"

```

-->To make sure replication is active:
```
docker exec -it mysql_s0_replica mysql -uroot -proot -e "SHOW REPLICA STATUS\G" | grep Running
docker exec -it mysql_s1_replica mysql -uroot -proot -e "SHOW REPLICA STATUS\G" | grep Running

```

# Check where the contacts are stored
After creating a few contacts from the web app, you can check which shard they were stored in and verify that replication works.

```
# Check data in both Primaries
docker exec -it mysql_s0_primary mysql -uuser -ppass contactsdb -e "SELECT * FROM contacts;"
docker exec -it mysql_s1_primary mysql -uuser -ppass contactsdb -e "SELECT * FROM contacts;"

# Check data in both Replicas
docker exec -it mysql_s0_replica mysql -uuser -ppass contactsdb -e "SELECT * FROM contacts;"
docker exec -it mysql_s1_replica mysql -uuser -ppass contactsdb -e "SELECT * FROM contacts;"
```

