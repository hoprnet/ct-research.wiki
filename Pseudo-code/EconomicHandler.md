![simple_economichandler_alpha](https://github.com/hoprnet/ct-research/assets/61140535/13dd62de-9b7a-417a-b7c9-c749575fa6d2)

### Global purpose

The `EconomicHandler` is a Python module  that runs as a side-car to a `hoprd_node`. The `EconomicHandler` reads the set of unique peers from the postgreSQL database and calls the network topology API endpoint to gather information about the staking amount of nodes. 

The `EconomicHandler` applies the [Financial Distribution Strategy](https://github.com/hoprnet/ct-research/wiki/Financial-distribution-strategy) and computes the expected rewards for each node. It stores the expected reward distribution in a `.csv` file for manual distribution of rewards. It creates jobs for the `Netwatchers` to execute and stores this feedback in the `rewardTable`.

Only one instance at a time is running, but a backup instance will take-over if necessary.

### Functionalities 
- Runs only a specified number of times per day
- Reads metrics from the `metricTable`
- Reads parameters and equations used for the economic model from a parameters file 
- Requests the network topology from the API endpoint
- Blacklists node addresses that are available but not eligible for rewards
- Calculates the probability distribution for a node to receive cover-traffic
- Outputs the expected reward distribution as a .csv file  
- Creates tasks for `Netwatchers` that are added to a outgoing message queue according to the probability distribution
- Reads the task distribution of failed executions from the incoming message queue 
- Stores metrics in the `rewardTable`

### Parameter file
Contains the economic model: equations and parameters (e.g. budget)

### CSV file
Contains a list of safe-id and expected rewards. Used for airdropping tokens instead of distributing via the `Netwatcher`s.

### Methodology
1. Read metrics from the metricDB
    1. Read metrics from the metricDB
    1. Mock metrics until DB is ready
1. EconomicHandler runs only a specified number of times per day
1. Read parameters and equations used in the economic model from a parameters file. 
1. Requests the network topology from the api endpoint and generates the output dictionary 
1. Blacklist node addresses that are available but not eligible for rewards
1. Calculate the probability distribution for a node to receive ct 
1. Outputs the expected reward distribution as a .csv file
1. Creates tasks for Netwatchers that are added to the celery out-queue using the probability distribution 
1. Reads the task distribution from the celery in-queue
1. Store metrics in the reward database 