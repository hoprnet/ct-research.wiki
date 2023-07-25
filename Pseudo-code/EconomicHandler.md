![simple_economichandler_alpha](https://github.com/hoprnet/ct-research/assets/61140535/13dd62de-9b7a-417a-b7c9-c749575fa6d2)

### Global purpose

The `EconomicHandler` is a Python module  that runs as a side-car to a `hoprd_node`. The `EconomicHandler` reads the set of unique peers from the postgreSQL database and calls the network topology API endpoint to gather information about the staking amount of nodes. 

The `EconomicHandler` applies the [Financial Distribution Strategy](https://github.com/hoprnet/ct-research/wiki/Financial-distribution-strategy) and computes the expected rewards for each node. It stores the expected reward distribution in a `.csv` file for manual distribution of rewards. It creates jobs for the `Netwatchers` to execute and stores this feedback in the `rewardDB`.

Only one instance at a time is running, but a backup instance will take-over if necessary.

### Functionalities 
- Read metrics from the `metricDB` (metrics will be mocked until DB is ready)
- The `EconomicHandler` runs only a specified number of times per day
- Read parameters and equations used for the economic model from a parameters file 
- Request the network topology from the api endpoint
- Blacklist node addresses that are available but not elidgible for rewards
- Calculate the probability distribution for a node to receive ct
- Output the expected reward distribution as a .csv file  
 - Create tasks for `Netwatchers` that are added to the celery out-queue using the probability distribution
- Read the task distribution of failed executions from the celery in-queue 
- Store metrics in the `rewardDB`

### Parameter file
Contains the economic model: equations and parameters (e.g. budget)

### CSV file
Contains a list of safe-id and expected rewards. Used for airdroping tokens instead of distributing via the NWs

### Implementation

#### 1. Read metrics from the metricDB (metrics will be mocked until DB is ready)

##### a. Read metrics from the metricDB

##### b. Mock metrics until DB is ready

#### 2. EconomicHandler runs only a specified number of times per day

#### 3. Read parameters and equations used in the economic model from a parameters file. 

#### 4. Requests the network topology from the api endpoint and generates the output dictionary 

#### 5. Blacklist node addresses that are available but not elidgible for rewards

#### 6. Calculate the probability distribution for a node to receive ct 

#### 7. Outputs the expected reward distribution as a .csv file
 
#### 8. Creates tasks for Netwatchers that are added to the celery out-queue using the probability distribution 

#### 9. Reads the task distribution from the celery in-queue

#### 10. Store metrics in the reward database 