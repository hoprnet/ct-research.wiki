
## The Model 

The economic model presented here is a comprehensive framework that calculates the expected rewards for node runners in a decentralized network based on various parameters. These rewards are essential for incentivizing participants in the network and ensuring its privacy, stability and efficiency. The model also provides the flexibility to incentivize node runners with low stakes to increase their stakes and encourages those with high stakes to distribute their stakes among multiple nodes to decentralize privacy.

## Expected Rewards

The model uses a function, denoted as $r(x_i)$, to calculate the expected reward for a specific node runner $i$ based on their stake $x_i \in \mathbb{R}^{+}$. Note that stake $x_i$ is the sum of wxHOPR tokens in the node's safe and payment channels. The formula for this calculation is as follows:

$$
r(x_i) = p(x_i) \cdot \text{budget}_t
$$

- $p(x_i) \in (0,1]$ denotes the probability of a node runner with stake $x_i$ being selected for cover traffic.  
- The `budget` parameter represents the total funds available to incentivize node runners over a specified distribution period $t$. The parameter is currently set to `100000` wxHOPR.

- The `budget_period` parameter `t` represents the distribution period of a given budget in seconds. The `budget_period` is currently set to `2628000` seconds (i.e. ~ 1 Month).

## Cover Traffic Probability

The probability $p(x_i)$ is the main component of the model, as it determines the likelihood of a node runner being chosen for cover traffic. This probability depends on the node's stake $x_i$ and is computed using a formula that takes into account the stakes of all node runners in the network (This ensures that probabilities sum to 1). The formula is as follows:
 
$$
p(x_i) = \frac{s(x_i)}{\sum\limits_{\substack{i = i}}^{n} s(x_i)} = \frac{s(x_i)}{n \cdot \bar{s}(x_i)} \quad \text{where}
\quad \bar{s}(x_i) = \frac{1}{n} \cdot \sum\limits_{\substack{i = i}}^{n} s(x_i)
$$

Note that $n$ denotes the total number of available nodes (e.g. pingable and with an incoming open payment channel from the ct-dapp). Furthermore, note that probabilities sum to `1`: 

$$
\sum\limits_{\substack{i = 1}}^{n} p(x_i) = 1
$$

The function $s(x_i)$ is used to transform a node runner's stake to calculate this probability. It introduces flexibility in incentivizing both low- and high-stake node runners to increase or distribute their stake among multiple nodes:

$$
s(x_i) = \begin{cases}
f(x_i) = a \cdot x_i, & \quad \text{if } l \leq x_i \leq c \\
g(x_i) = a \cdot c + (x_i - c)^{\frac{1}{b}}, & \quad \text{if } x_i > c
\end{cases}
$$

- $l \in \mathbb{R}^{+}$ denotes the minimum required stake amount for nodes to participate in the ct distribution. The parameter is currently set to `10000` wxHOPR. 
- $c \in \mathbb{R}^{+}$ denotes the cutoff stake of the piecewise function $s(x_i)$. The cutoff determines when a node will be considered as a low- or high-stake node. The parameter is currently set to `75000` wxHOPR.
- $a \in \mathbb{R}^{+}$ controls the slope of $f(x_i)$. The higher $a$ the higher the incentives to stake more (i.e. dis-incentivice low staking amounts). The parameter is currently set to `1`.
- $b \in \mathbb{R}^{+}$ controls the curvature of $g(x_i)$. The higher $b$ the higher the incentives to spin-up another node and split the stake (i.e. dis-incentivice high stakes). The parameter is currently set to `1.4`.  

Note that the stake transformation formula is based on the assumption that one safe manages only one node. Once one safe will be allowed to manage multiple nodes the model must be adjusted. For example, stake in a node's safe  could be splitted uniformly between nodes to ensure model consistency.  

## Metrics

### CT-App Throughput  

We can calculate the throughput of a single ct-app instance, denoted by $CtOutput_t$. The throughput metric can be used to assess the performance limits of a HOPRd node with respect to the throughput that a ct-app instance is expected to output conditional on the parameters of the model. We can denote this as follows given the assumption that ct-app uses 1 HOP messages to distribute tokens:

$$
\text{CtOutput}_t = \frac{\text{budget}_t \cdot s}{p \cdot w \cdot y}
$$

- `ticket_price`, denoted by `p`, is the price of a ticket that nodes receive as a reward for relaying messages in the network. The `ticket_price` parameter is currently set to `0.1`.

- `winning_prob`, denoted by `w` $\in (0,1]$, is the winning probability of a ticket. The `winning_prob` parameter is currently set to `1`. This means each relayed ticket is a winning ticket and, therefore, has a value. 

- $s \in [0,1]$ denotes the ratio of rewards distributed via the hopr protocol compared to airdroped. `s` is currently set to `1`, which means that all rewards are distributed via the hopr protocol. Note that `s` can be used to balance ct-app throughput and parameter changes that have implication for throughput (e.g. changes in the ticket price).  

- $y \in \mathbb{R}^{+}$ denotes the number of ct-app instances. Currently there are `4` instances running in production.

Remember that the `budget_period` parameter `t` represents the distribution period of a given budget in seconds. This can be used to calculate the number of messages per second that the ct-app must output:

$$
\text{MesPerSec} = \frac{\text{CtOutput}_t}{t}
$$

### Annual Percentage Rate (APR)  

The APR calculation is a key aspect of the model as it helps node runners to understand their potential annual returns based on their stake and expected rewards. The APR fromula takes into account the expected reward $r(x_i)$ and the node's stake $x_i$ over a specified `budget_period`:

$$
\text{APR}\big(r(x_i), x_i)\big) = \frac{r(x_i)}{x_i} \cdot \frac{31536000}{t}       
$$

where `31536000` are the number of seconds of a year with `365` days. 

### Distribution Frequency 

A final parameter of the model is the distribution frequency, denoted by `dist_freq`. It determines the distribution frequency of a given `budget` in a given `budget_period`. The parameter is currently set to `180`. It follows that a distribution occurs approximately every `budget_period/dist_freq` seconds.

## Model Parameter Overview

```json
{
    "parameters": {
        "a": {
            "value": 1,
            "comment": "slope coefficient of linear equation f(x)"
        },
        "b": {
            "value": 1.4,
            "comment": "denominator of the exponent of nonlinear function g(x)"
        },
        "c": {
            "value": 75000,
            "comment": "threshold value defining the cutoff for when f(x) ends and g(x) starts"
        },
        "l": {
            "value": 10000,
            "comment": "lower limit of linear function (i.e. minimum required stake)"
        }
    },
    "equations": {
        "f_x": {
            "formula": "a * x",
            "condition": "l <= x <= c"
        },
        "g_x": {
            "formula": "a * c + (x - c) ** (1 / b)",
            "condition": "x > c"
        }
    },
    "budget_param": {
        "budget": {
            "value": 100000,
            "comment": "budget for the given distribution period"
        },
        "budget_period": {
            "value": 2628000,
            "comment": "budget period in seconds"
        },
        "s": {
            "value": 1,
            "comment": "split ratio between automated and airdrop mode"
        },
        "dist_freq": {
            "value": 180,
            "comment": "distribution frequency of rewards via the automatic distribution"
        },
        "ticket_price": {
            "value": 0.1,
            "comment": "Price of a ticket issued for relaying a packet"
        },
        "winning_prob": {
            "value": 1,
            "comment": "Probability that a ticket has a value"
        }
    }
}
```
 

## Examples 

The following examples illustrate the mechanics of the model. The examples are based on a network of size `n = 5` to `n = 7` labeled `A-G` respectively. The following parameters are used to illustrate the model: `a = 1`, `b = 1.4`, `c = 75000`, `l = 10000`, `budget = 10000`, `p = 1`, `w = 1`, `t = 2628000`, `s = 1`. 

### Baseline Example 

The following table contains the baseline example that builds the foundation for the ones that follow. In this example, the network is of size `n = 5` and contains nodes labeled `A-E`. Row number `1` shows how much each node has staked as a sum of stake in payment channels and the node's safe. For example, node `A` has a stake of `10000` wxHOPR. Row number `2` shows the transformed stake $s_i$ of a node. However, as each node has a stake smaller or equal to the threshold `c = 75000` stake is equal to transformed stake for each node. Row number `3` illustrates the probability to receive ct $p(x_i)$ given the parameters of the model. In essence, the more a node has staked the higher the probability to receive ct at each distribution. Note that probabilites sum to `1` which is an important property of the model. Row number `4` shows how this translates into expected rewards for each node (i.e. budget multiplied by ct probability for each node). As the ct-app is not able to issue fractional tickets we round the expected reward which is displayed in row number `5`. The resulting APR for each node is displayed in the last row.  

|                                         |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |
|-----------------------------------------|-----------------|----------------|----------------|----------------|----------------|
| wxHOPR stake $(x_i)$                    |      10000      |      30000     |      50000     |      50000     |      75000     |
| Transformed stake $(s_i)$               |      10000      |      30000     |      50000     |      50000     |      75000     |
| CT probability $p(x_i)$ in pct.         |      4.65       |      13.95     |      23.26     |      23.26     |      34.88     |
| Expected reward $r(x_i)$ in wxHOPR      |      465.12     |      1395.35   |      2325.58   |      2325.58   |      3488.37   |
| Expected tickets                        |      465        |      1395      |      2326      |      2326      |      3488      |
| APR in pct.                             |      55.81      |      55.81     |      55.81     |      55.81     |      55.81     |

### Node E Raises Stake Above The Threshold  

Imagine that `Node E` raises its stake above the threshold to `100000` wxHOPR, which means that stake will be transformed. The transformed stake of `Node E` that counts towards the probability of receiving ct increases from `75000` wxHOPR to `76385` wxHOPR. Therefore, the expected reward and expected number of tickets increase. However, `Node E` staked additional `25000` wxHOPR which, due to the transformation, only counts as additional `1385` wxHOPR. Therefore, the `APR` of `Node E` decreases as it is caluclated based on the stake of `100000` wxHOPR. How about the other nodes in the network? Since we are in a network each action of a single node imapcts the entire network. Because of the increased transformed stake and the constraint that probabilities must sum to `1`, `Node E` secures a larger portion of the probability, resulting in reduced expected rewards for all other nodes in the network compared to the `baseline example`. 

|                                         |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |
|-----------------------------------------|-----------------|----------------|----------------|----------------|----------------|
| wxHOPR stake $(x_i)$                    |      10000      |      30000     |      50000     |      50000     |      100000    |
| Transformed stake $(s_i)$               |      10000      |      30000     |      50000     |      50000     |      76384.8   |
| CT probability $p(x_i)$ in pct.         |      4.62       |      13.86     |      23.11     |      23.11     |      35.3      |
| Expected reward $r(x_i)$ in wxHOPR      |      462.14     |      1386.42   |      2310.7    |      2310.7    |      3530.04   |
| Expected tickets                        |      462        |      1386      |      2311      |      2311      |      3530      |
| APR in pct.                             |      55.46      |      55.46     |      55.46     |      55.46     |      42.36     |

### Node E Spins Up A Second Node 

Now imagine that `Node E` does not increase its stake above `75000` wxHOPR but instead spins up another node `Node F` with a stake of `25000` wxHOPR. First, note that due to the fact that the network increases to a size of `n=6` the APR of all nodes dropes compared to the `baseline example`. The reason being that there is an additional node that takes a share of the probability to receive ct. Second, note that the situation for `Node E` by spinning up another node `Node F` improves compared to the second example described above. The combined expected reward of `Node E` and `Node F` is `4166` wxHOPR compared to `3530` wxHOPR that `Node E` received with a stake of `100000` wxHOPR. However, note that compared to the `baseline example` staking everything into one node or splitting it up between two nodes increased rewards. Therfore, increasing stake always increases rewards. Note that the example does not consider the postentially higher cost for a node runner to maintain two instead of one node.  

|                                           |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |
|-------------------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|
| wxHOPR stake $(x_i)$                      |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |
| Transformed stake $(s_i)$                 |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |
| CT probability $p(x_i)$ in pct.           |      4.17       |      12.5      |      20.83     |      20.83     |      31.25     |      10.42     |
| Expected reward $r(x_i)$ in wxHOPR        |      416.67     |      1250.0    |      2083.33   |      2083.33   |      3125.0    |      1041.67   |
| Expected tickets                          |      417        |      1250      |      2083      |      2083      |      3125      |      1042      |
| APR in pct.                               |      50.0       |      50.0      |      50.0      |      50.0      |      50.0      |      50.0      |

### A Whale Enters The Network 

Lets consider the situation where a whale `Node G` with a stake of `10000000` wxHOPR enters the network. The take-away from this example is that only `174464` wxHOPR of the total stake of `10000000` wxHOPR, due to the stake transformation, counts for the ct probability calculation. Thanks to the stake transformation, the APR of all other nodes in the network stays at a high level of `29`% even though `Node G` joins the network with a disproportionately high stake compared to all other nodes.     

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |     Node G     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|----------------|
| wxHOPR stake $(x_i)$         |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |      10000000  |
| Transformed stake $(s_i)$    |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |     174463.71   |
| CT probability $p(x_i)$ in pct.|      2.41       |      7.24      |     12.06      |     12.06      |     18.1       |      6.03      |      42.09     |
| Expected reward $r(x_i)$ in wxHOPR|     241.28      |     723.83     |    1206.38     |    1206.38     |    1809.57     |     603.19     |     4209.38    |
| Expected tickets   |      241        |      724       |     1206       |     1206       |     1810       |      603       |      4209      |
| APR in pct.        |      28.95      |      28.95     |     28.95      |     28.95      |     28.95      |     28.95      |       0.51     |

### The Key To Decentralized Privacy

What happens if we decrease parameter `b=1.4` to `b=1.1`? In other words, we reduce the penalty applied to high stakes. One can see that in this case the reward of all nodes drops below `5`% and the whale `Node G` takes almost all the rewards. In this situation, all other nodes have no to little incentive to relay messages and the whale node almost relays all messages. This is a privacy problem as it is easy for an adversary to distinguish `real traffic` from `cover traffic` in such a situation. Therefore, parameter `b` is critical to ensure that all nodes are incentiviced to relay messages and to ensure privacy via a decentralized distribution.  

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |     Node G     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|----------------|
| wxHOPR stake $(x_i)$         |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |      10000000  |
| Transformed stake $(s_i)$               |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |    2369373.43   |
| CT probability $p(x_i)$ in pct.         |      0.38       |      1.15      |      1.92      |      1.92      |      2.87      |      0.96      |      90.8      |
| Expected reward $r(x_i)$ in wxHOPR     |      38.32      |     114.97     |     191.62     |     191.62     |     287.43     |      95.81     |     9080.24    |
| Expected tickets             |      38         |     115        |     192        |     192        |     287        |      96        |     9080       |
| APR in pct.                    |      4.6        |      4.6       |      4.6       |      4.6       |      4.6       |      4.6       |      1.09      |

## Model Summary 

In summary, this economic model provides a comprehensive framework for understanding and optimizing the incentives and rewards for node runners in a decentralized network. It takes into account various parameters and considerations to ensure the network's stability and growth while incentivizing participation.


  