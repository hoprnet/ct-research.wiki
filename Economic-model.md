### Introduction

The economic model presented here is a comprehensive framework that calculates the expected rewards for node runners in a decentralized network based on various parameters. These rewards are essential for incentivizing participants in the network and ensuring its privacy, stability and efficiency. The model also provides the flexibility to incentivize node runners with low stakes to increase their stakes and encourages those with high stakes to distribute their stakes among multiple nodes to decentralize privacy.

### Expected Reward Calculation

The model uses a function, denoted as $r(x_i)$, to calculate the expected reward for a specific node runner $i$ based on their stake $x_i \in \mathbb{R}^{+}$. Note that stake $x_i$ is the sum of wxHOPR tokens in the node's safe and payment channels. The formula for this calculation is as follows:

$$
r(x_i) = p(x_i) \cdot \text{budget}_t
$$

- $p(x_i) \in [0,1]$ denotes the probability of a node runner with stake $x_i$ being selected for cover traffic.  
- The `budget` parameter represents the total funds available to incentivize node runners over a specified distribution period $t$. The parameter is currently set to `100000` wxHOPR.

- The `budget_period` parameter `t` represents the distribution period of a given budget in seconds. The `budget_period` is currently set to `2628000` seconds (i.e. ~ 1 Month).

### Cover Traffic Probability

The probability $p(x_i)$ is the main component of the model, as it determines the likelihood of a node runner being chosen for cover traffic. This probability depends on the node's stake $x_i$ and is computed using a formula that takes into account the stakes of all node runners in the network (This ensures that probabilities sum to 1). The formula is as follows:
 
$$
p(x_i) = \frac{s(x_i)}{\sum\limits_{\substack{i = i}}^{n} s(x_i)} = \frac{s(x_i)}{n \cdot \bar{s}(x_i)} \quad \text{where}
\quad \bar{s}(x_i) = \frac{1}{n} \cdot \sum\limits_{\substack{i = i}}^{n} s(x_i)
$$

Note that $n$ denotes the total number of available nodes (e.g. pingable and with an incoming open payment channel from the ct-dapp). Furthermore, note that: 

$$
\sum\limits_{\substack{i = 1}}^{n} p(x_i) = 1
$$

The function $s(x_i)$ is used to transform a node runner's stake to calculate this probability. It introduces flexibility in incentivizing both low and high-stake node runners to increase or distribute their stake among multiple nodes:

$$
s(x_i) = \begin{cases}
f(x_i) = a \cdot x_i, & \quad \text{if } l \leq x_i \leq c \\
g(x_i) = a \cdot c + (x_i - c)^{\frac{1}{b}}, & \quad \text{if } x_i > c
\end{cases}
$$

- $l \in \mathbb{R}^{+}$ denotes the minimum required stake amount for nodes to participate in the ct distribution. The parameter is currently set to `10000` wxHOPR. 
- $c \in \mathbb{R}^{+}$ denotes the cutoff stake of the piecewise function $s(x_i)$. The cutoff determines when a node will be considered as a high or low stake node. The parameter is currently set to `75000` wxHOPR.
- $a \in \mathbb{R}^{+}$ controls the slope of $f(x_i)$. The higher $a$ the higher the incentives to stake more (i.e. dis-incentivice low staking amounts). The parameter is currently set to `1`.
- $b \in \mathbb{R}^{+}$ controls the curvature of $g(x_i)$. The higher $b$ the higher the incentives to spin-up another node and split the stake (i.e. dis-incentivice high stakes). The parameter is currently set to `1.4`.  

Note that the stake transformation formula is based on the assumption that one safe manages only one node. Once one safe will be allowed to manage multiple nodes the model must be adjusted. For example, stake in a node's safe  could be splitted uniformly between nodes to ensure model consistency.  

### Model Parameters

- `budget`: This parameter represents the total funds available to incentivize node runners over a specified distribution period. The parameter is currently set to `100000` HOPR.

- `budget_period`: This parameter represents the distribution period of a given budget in seconds. The parameter is currently set to `2628000` seconds (i.e. ~ 1 Month).


### Expected Rewards

The following function $r(x_i)$ calculates the expected reward for a given stake $x_i \in \mathbb{R}^{+}$ of node runner $i$: 

$$
r(x_i) = p(x_i) \cdot y \cdot \text{CtOutput}_t \cdot \text{TicketPrice} \cdot \text{TicketWinningProb}
$$

- $CtOutput_t \in \mathbb{Z}^{+}$ denotes the total number of 1 HOP messages that a single instance of the ct-dApp must send in a given period of time $t \in \mathbb{R}^{+}$. 
- $y \in \mathbb{Z}^{+}$ denotes the total number of ct-dApp instances.
- $TicketPrice \in \mathbb{R}^{+}$ denotes the ticket price. I.e. the reward that the node receives for relaying a message.  
- $TicketWinningProb \in (0,1]$ denotes the winning probability of a ticket. For now this is set to 100% at the hoprd level.
- $p(x_i) \in [0,1]$ denotes the probability to receive cover traffic given stake $x_i$.

### Cover Traffic Probability

The following function calculates the probability $p(x_i)$, which depends on stake $x_i$, that node runner $i$ gets selected for ct: 
 
$$
p(x_i) = \frac{s(x_i)}{\sum\limits_{\substack{i = i}}^{n} s(x_i)} = \frac{s(x_i)}{n \cdot \bar{s}(x_i)} \quad \text{where}
\quad \bar{s}(x_i) = \frac{1}{n} \cdot \sum\limits_{\substack{i = i}}^{n} s(x_i)
$$

Note that $n$ denotes the total number of available nodes (e.g. pingable and with an incoming open channel from the ct-dapp). Furthermore, note that: 

$$
\sum\limits_{\substack{i = 1}}^{n} p(x_i) = 1
$$

The function $s(x_i)$ takes the stake of a given node runner $x_i$ and transforms it. The goal of the transformation is to provide a flexible way to dis-incentivice low and large staking amounts:

$$
s(x_i) = \begin{cases}
f(x_i) = a \cdot x_i, & \quad \text{if } l \leq x_i \leq c \\
g(x_i) = a \cdot c + (x_i - c)^{\frac{1}{b}}, & \quad \text{if } x_i > c
\end{cases}
$$

- $l \in \mathbb{R}^{+}$ denotes the minimum required stake amount for nodes to participate in the ct distribution. 
- $c \in \mathbb{R}^{+}$ denotes the cutoff stake of the piecewise function $s(x_i)$. The cutoff determines when a node will be considered as a high or low stake node. 
- $a \in \mathbb{R}^{+}$ controls the slope of $f(x_i)$. The higher $a$ the higher the incentives to stake more (i.e. dis-incentivice low staking amounts). 
- $b \in \mathbb{R}^{+}$ controls the curvature of $g(x_i)$. The higher $b$ the higher the incentives to spin-up another node and split the stake (i.e. dis-incentivice high stakes).  

Note that the transformation of stake is based on the assumption that there is 1 node per address. For addresses that manage multiple nodes (i.e. multiple peer id's are linked to the same address) my suggestion is to simply split stake uniformly between addresses to ensure model consistency.  

### Relationship between Budget, CT-dApp output and the ticket price 

The output of a single instance of the CT-dApp $CtOutput_t$ can be denoted as follows, given the assumption that the CT-dApp uses 1 HOP messages to distribute funds:

$$
\text{CtOutput}_t = \frac{\text{Budget}_t}{\text{TicketPrice} \cdot \text{TicketWinningProb} \cdot y}
$$

Note that $t$ denotes the budget timeframe in **month**. For example, a two weeks budget implies that $t=0.5$. The following equation calculate the number of messages per second that a single ct-dApp instance must output:

$$
\text{MesPerSec} = \frac{\text{CtOutput}_t}{t\cdot30\cdot24\cdot60\cdot60}
$$

### Annual Percentage Yield (APY) Calculation 

Note that the following APY calculation assumes a budget that is given in **month** as a time unit $t$. For example, a two weeks budget implies that $t=0.5$.  

$$
APY\big(r(x_i), s(x_i)\big) = \frac{r(x_i) \cdot 12/t}{s(x_i)}       
$$

### Distribution frequency 

- `dist_freq`: The distribution frequency of a given `budget` in a given `budget_period`. The parameter is currently set to `180`. It follows that a distribution occurs approximately every `budget_period/dist_freq` seconds.

## Example 

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|
| Stake (wxHOPR)               |      10000      |      30000     |      50000     |      50000     |      75000     |
| CT probability (pct)         |      4.65       |      13.95     |      23.26     |      23.26     |      34.88     |
| Expected reward (wxHOPR)     |      465.12     |      1395.35   |      2325.58   |      2325.58   |      3488.37   |
| Expected tickets             |      465        |      1395      |      2326      |      2326      |      3488      |
| APY (pct)                    |      55.81      |      55.81     |      55.81     |      55.81     |      55.81     |


|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|
| Stake (wxHOPR)               |      10000      |      30000     |      50000     |      50000     |      76384.8   |
| CT probability (pct)         |      4.62       |      13.86     |      23.11     |      23.11     |      35.3      |
| Expected reward (wxHOPR)     |      462.14     |      1386.42   |      2310.7    |      2310.7    |      3530.04   |
| Expected tickets             |      462        |      1386      |      2311      |      2311      |      3530      |
| APY (pct)                    |      55.46      |      55.46     |      55.46     |      55.46     |      42.36     |

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|
| Stake (wxHOPR)               |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |
| CT probability (pct)         |      4.17       |      12.5      |      20.83     |      20.83     |      31.25     |      10.42     |
| Expected reward (wxHOPR)     |      416.67     |      1250.0    |      2083.33   |      2083.33   |      3125.0    |      1041.67   |
| Expected tickets             |      417        |      1250      |      2083      |      2083      |      3125      |      1042      |
| APY (pct)                    |      50.0       |      50.0      |      50.0      |      50.0      |      50.0      |      50.0      |

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |     Node G     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|----------------|
| Stake (wxHOPR)               |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |    174463.71   |
| CT probability (pct)         |      2.41       |      7.24      |     12.06      |     12.06      |     18.1       |      6.03      |      42.09     |
| Expected reward (wxHOPR)     |     241.28      |     723.83     |    1206.38     |    1206.38     |    1809.57     |     603.19     |     4209.38    |
| Expected tickets             |      241        |      724       |     1206       |     1206       |     1810       |      603       |      4209      |
| APY (pct)                    |      28.95      |      28.95     |     28.95      |     28.95      |     28.95      |     28.95      |       0.51     |

|                              |      Node A     |     Node B     |     Node C     |     Node D     |     Node E     |     Node F     |     Node G     |
|------------------------------|-----------------|----------------|----------------|----------------|----------------|----------------|----------------|
| Stake (wxHOPR)               |      10000      |      30000     |      50000     |      50000     |      75000     |      25000     |    2369373.43   |
| CT probability (pct)         |      0.38       |      1.15      |      1.92      |      1.92      |      2.87      |      0.96      |      90.8      |
| Expected reward (wxHOPR)     |      38.32      |     114.97     |     191.62     |     191.62     |     287.43     |      95.81     |     9080.24    |
| Expected tickets             |      38         |     115        |     192        |     192        |     287        |      96        |     9080       |
| APY (pct)                    |      4.6        |      4.6       |      4.6       |      4.6       |      4.6       |      4.6       |      1.09      |




  