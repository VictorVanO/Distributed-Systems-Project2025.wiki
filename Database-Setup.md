(replication, sharding, migration strategy)
# Goal
The goal of this part is to make our application scalable (it can handle more users) and fault-tolerant (it keeps working even if a database fails). We use 2 main database techniques:
1. Sharding → split the data into several databases so each one handles less load.
2. Replication → keep a real-time copy of each database, so if one fails, another one takes over.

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
When a new contact is created in the web app, Flask must decide which database will store it. This happens automatically in the function below:

def shard_from_email(email: str) -> int:
    h = hashlib.sha256(email.encode("utf-8")).hexdigest()
    return int(h, 16) % 2

To understand this function:
1) Flask takes the contact’s email address (for example: alice@gmail.com)
2) It calculates a hash number
3) It divides that number by 2 (% 2) → this gives either:
* 0 → store data in shard 0
* 1 → store data in shard 1

-->This ensures an even and automatic distribution of contacts across both databases.