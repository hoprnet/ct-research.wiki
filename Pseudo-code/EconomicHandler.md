This page contains pseudo-code that describes how the `EconomicHandler` works, and it's relations to the other elements of the dApp. The `EconomicHandler` is a python script `economic_handler.py` that runs on top of a `hoprd node`.  

## Functionality requirements 
 
- reads metrics from the `metricDB` (metrics will be mocked until DB is ready)
- wakes-up only a specified number of times per day
- reads parameters used for the economic model from a parameters.txt file 
- requests the network topology from the api endpoint 
- uses node peer_id, safe_address, safe_stake to calculate the probability for a node to receive ct according to the economic model 
- creates tasks for `Netwatchers` that are added to the celery out-queue using the probability distribution 
- calculates the expected reward distribution for the given set of nodes and a given timeframe. Outputs this as an `[Current Timestamp]_expected_rewards.csv` each time the `economic_handler.py` script executes. 
- reads the task distribution from the celery in-queue 
- stores metrics in the `rewardDB`
  

## Unit tests 

- test execution logic of the economic handler
- test the topology api endpoint 

## Implementation Logic 

### 1. Reads metrics from the `metricDB`
```python
import psycopg2

conn = psycopg2.connect(
    host="your_host",
    database="your_database",
    user="your_username",
    password="your_password"
)

cursor = conn.cursor()

query = "SELECT COUNT(*) FROM my_table;"
cursor.execute(query)

count = cursor.fetchone()[0]
print("Number of rows:", count)

cursor.close()
conn.close()
```

### 2. Mock metrics until DB is ready


