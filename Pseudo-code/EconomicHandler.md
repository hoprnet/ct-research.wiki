This page contains pseudo-code that describes how the `EconomicHandler` works, and it's relations to the other elements of the CT-dApp.   

## Global purpose

The `EconomicHandler` is a Python module  that runs as a side-car to a `hoprd_node`. The `EconomicHandler` reads the set of unique peers from the postgreSQL database and calls the network topology API endpoint to gather information about the staking amount of nodes. 

The `EconomicHandler` applies the [Financial Distribution Strategy](https://github.com/hoprnet/ct-research/wiki/Financial-distribution-strategy) and computes the expected rewards for each node. It stores the expected reward distribution in a `.csv` file for manual distribution of rewards. It creates jobs for the `Netwatchers` to execute and stores this feedback in the `rewardDB`.

Only one instance at a time is running, but a backup instance will take-over if necessary.

## Functionality requirements 

### Requirements for the semi-automated mode  
- Read metrics from the `metricDB` (metrics will be mocked until DB is ready)
- The `EconomicHandler` runs only a specified number of times per day
- Read parameters and equations used for the economic model from a parameters file 
- Request the network topology from the api endpoint
- Blacklist node addresses that are available but not elidgible for rewards
- Calculate the probability distribution for a node to receive ct
- Output the expected reward distribution as a .csv file  
 
### Additional requirements for the fully-automated mode  
- Create tasks for `Netwatchers` that are added to the celery out-queue using the probability distribution
- Read the task distribution of failed executions from the celery in-queue 
- Store metrics in the `rewardDB`
  
## Unit tests 

- test execution logic of the economic handler
- test the topology api endpoint 


#### Parameter file
Contains the economic model: equations and parameters (e.g. budget)

#### CSV file
Contains a list of safe-id and expected rewards. Used for airdroping tokens instead of distributing via the NWs

## Implementation

### 1. Read metrics from the metricDB (metrics will be mocked until DB is ready)

#### a. Read metrics from the metricDB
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

#### b. Mock metrics until DB is ready
```python
metrics_dict = {
    "nw_id1": {
        "peer_id1": {
            "metric1": ["value1", "value2", "value3"],
            "metric2": ["value4", "value5"]
        },
        "peer_id2": {
            "metric1": ["value6"],
            "metric2": ["value7", "value8"]
        }
    },
    "nw_id2": {
        "peer_id3": {
            "metric1": ["value9", "value10"],
            "metric2": ["value11", "value12", "value13"]
        },
        "peer_id4": {
            "metric1": ["value14"],
            "metric2": ["value15", "value16"]
        }
    }
}
```
### 2. EconomicHandler runs only a specified number of times per day

The `EconomicHandler` runs a fixed number of times per day as it needs to wait for the execution of jobs by the `netwatchers` before it wakes-up and starts an iteration. Furthermore, we might not need to update in continuous time in the short term as users do not have the tools to re-stake earned rewards continuously.  

```python 
import time

def script_logic():
    # Script's logic
    print("Executing script...")

def execute_script(num_executions):
    interval_seconds = 60 * 60 * 24 // num_executions

    for i in range(num_executions):
        script_logic()
        time.sleep(interval_seconds)

# Specify the number of times the script should execute per day
num_executions_per_day = some_number

# Execute the script
execute_script(num_executions_per_day)
```

### 3. Read parameters and equations used in the economic model from a parameters file. 

We store parameters and equations in a separate file as it allows us to configure and modify them without modifying the code itself.
```python
import configparser

def read_parameters(file_path):
    config = configparser.ConfigParser()
    config.read(file_path)
    parameters = dict(config['DEFAULT'])
    return parameters

parameters = read_parameters('parameters.ini')
```

### 4. Requests the network topology from the api endpoint and generates the output dictionary 

Note that the output dictionary should establish the link between a node's `peer_id`, the `safe_address` and `safe_stake`

a.) Request the network topology from the network topology api endpoint 

```python
async def channel_topology():
    """Retrieves the channel topology of the monte rosa network"""
    node = wrapper.HoprdAPI(api_url, api_token)
    response = await node.get_channel_topology(True)
    response_text = response.text

    return response_text
```

b.) Create the following output using the channel topology api endpoint 

```python
node_dict = {
    "peer_id1": {
        "safe_address": "0x1234567890abcdef",
        "safe_stake": 1000
    },
    "peer_id2": {
        "safe_address": "0xabcdef1234567890",
        "safe_stake": 500
    },
    "peer_id3": {
        "safe_address": "0x0987654321fedcba",
        "safe_stake": 2000
    }
}
```

### 5. Blacklist node addresses that are available but not elidgible for rewards

We want to have the ability to exclude addresses from the reward distribution. For example, we want to exclude RPCh nodes or other HOPR controlled nodes, for example the netwatchers or the EconomicHandler node itself, to reduce their workload. 

### 6. Calculate the probability distribution for a node to receive ct 

This step implements the [economic model](https://github.com/hoprnet/ct-research/wiki/Financial-distribution-strategy). To make the calculation the economic model uses the link between a node's `peer_id`, `safe_address` and `safe_stake`. The function takes the parameters from the parameters file and the probability distribution for nodes receiving ct. 

### 7. Outputs the expected reward distribution as a .csv file
 
We calculate the expected reward distribution for the given set of nodes and a given timeframe and outputs this as an `[Current Timestamp]_expected_rewards.csv`file each time the `economic_handler.py` script executes.

### 8. Creates tasks for Netwatchers that are added to the celery out-queue using the probability distribution 

```python
import random
from celery import Celery

app = Celery('netwatchers', broker='something//guest@localhost//')

def create_netwatcher_tasks(num_tasks, probability_distribution):
    """Creates Netwatcher tasks based on a given probability distribution."""
    tasks = []
    
    for _ in range(num_tasks):
        task = determine_netwatcher_task(probability_distribution)
        tasks.append(task)
        
    return tasks

def determine_netwatcher_task(probability_distribution):
    """Determines a Netwatcher task based on the provided probability distribution."""
    tasks = list(probability_distribution.keys())
    probabilities = list(probability_distribution.values())
    peer_id = some_random_selection_criterium(tasks, probabilities)
    app.send_task('netwatcher_queue', args=[peer_id])
    return peer_id
```

### 9. Reads the task distribution from the celery in-queue

Here we read the celery in-queue to gather tasks that failed. 

```python
from celery import Celery

app = Celery('netwatchers', broker='something//guest@localhost//')

def read_task_result(task_id):
    """Reads the result of a Celery task from the queue."""
    result = app.AsyncResult(task_id)
    
    if result.ready():
        task_result = result.result
        print(f"Task result: {task_result}")  # Process the task result
    else:
        print("Task is not ready yet")  # Task is still pending or in progress

# Specify the task ID to read from the queue
task_id = "12345"

# Read the task result
read_task_result(task_id)
```
### 10. Store metrics in the reward database 

```python 
import psycopg2

def write_to_database(data):
    """Writes a record to a PostgreSQL database."""
    # Connect to the PostgreSQL database
    conn = psycopg2.connect(
        host="your_host",
        port="your_port",
        database="your_database",
        user="your_username",
        password="your_password"
    )

    try:
        # Create a cursor object to execute SQL queries
        cursor = conn.cursor()

        # Define the SQL query to insert the data into the table
        query = "INSERT INTO table_name (column1, column2) VALUES (%s, %s)"

        # Execute the SQL query with the corresponding values
        cursor.execute(query, (data['value1'], data['value2']))

        # Commit the changes to the database
        conn.commit()
        print("Record successfully written to the database.")

    except (Exception, psycopg2.Error) as error:
        print("Error writing record to the database:", error)

    finally:
        # Close the cursor and database connection
        if cursor:
            cursor.close()
        if conn:
            conn.close()

# Example usage: Data to be written
data = {
    'value1': 'Hello',
    'value2': 'World'
}

# Write the data to the database
write_to_database(data)
```