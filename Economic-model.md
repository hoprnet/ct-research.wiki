# Financial Distribution Model

The financial distribution model calculates the reward that a node runner can expect given a budget that last for a given period of time. The distribution model defines relationships between the following parameters: 

- total budget (in HOPR) for a given time period
- RPCh ticket price
- Number of packets the CT-dApp needs to output per second
- APY for node operators (for various sizes of nodes)
- Number of deployed CT-dApp instances
- Number of node runners  

Furthermore, the model allows to: 

- incentivize node runners with a low stake to stake more 
- incentivize node runners with a high stake to split their stake between multiple nodes 
- define a threshold that defines whether the stake of a node runner should be considered as high or low 

## Expected Rewards

The following function $r(x_i)$ calculates the expected reward for a given stake $x_i \in \mathbb{R}^{+}$ of node runner $i$: 

$$
r(x_i) = p(x_i) \cdot y \cdot \text{CtOutput}_t \cdot \text{TicketPrice} \cdot \text{TicketWinningProb}
$$

- $CtOutput_t \in \mathbb{Z}^{+}$ denotes the total number of 1 HOP messages that a single instance of the ct-dApp must send in a given period of time $t \in \mathbb{R}^{+}$. 
- $y \in \mathbb{Z}^{+}$ denotes the total number of ct-dApp instances.
- $TicketPrice \in \mathbb{R}^{+}$ denotes the ticket price. I.e. the reward that the node receives for relaying a message.  
- $TicketWinningProb \in (0,1]$ denotes the winning probability of a ticket. For now this is set to 100% at the hoprd level.
- $p(x_i) \in [0,1]$ denotes the probability to receive cover traffic given stake $x_i$.

## Cover Traffic Probability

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

## Relationship between Budget, CT-dApp output and the ticket price 

The output of a single instance of the CT-dApp $CtOutput_t$ can be denoted as follows, given the assumption that the CT-dApp uses 1 HOP messages to distribute funds:

$$
\text{CtOutput}_t = \frac{\text{Budget}_t}{\text{TicketPrice} \cdot \text{TicketWinningProb} \cdot y}
$$

Note that $t$ denotes the budget timeframe in **month**. For example, a two weeks budget implies that $t=0.5$. The following equation calculate the number of messages per second that a single ct-dApp instance must output:

$$
\text{MesPerSec} = \frac{\text{CtOutput}_t}{t\cdot30\cdot24\cdot60\cdot60}
$$

## Annual Percentage Yield (APY) Calculation 

Note that the following APY calculation assumes a budget that is given in **month** as a time unit $t$. For example, a two weeks budget implies that $t=0.5$.  

$$
APY\big(r(x_i), s(x_i)\big) = \frac{r(x_i) \cdot 12/t}{s(x_i)}       
$$

# Example 

Assume that $c=0$, $a=1$, $b=1$ so that $s(x_i) = x_i$. Furthermore, assume $n=3$ node runners $i \in {1,2,3}$ with stake $x_1 = 10$, $x_2 = 20$, $x_3 = 70$ and one CT-dApp instance $y=1$.  

**Cover Traffic Probability:**
Given these assumptions $p(x_1) = 0.1$, $p(x_2) = 0.2$, and $p(x_3) = 0.7$. 

**Rewards:**
For the calculation of expected rewards $r(x_i)$ assume that the ticket price is $TicketPrice=0.1$, the winning probability of a ticket is $TicketWinningProb=1$, and the maximum amount of messages that the ct-dapp is able to sent in a month $t=1$ is $CtOutput_1=100$.  

- $r(x_1) = 0.1 \cdot 100 \cdot 0.01 \cdot 1 = 0.1$ HOPR
- $r(x_2) = 0.2 \cdot 100 \cdot 0.01 \cdot 1 = 0.2$ HOPR
- $r(x_3) = 0.7 \cdot 100 \cdot 0.01 \cdot 1 = 0.7$ HOPR

**Budget:** 
The above example implies a budget of $1$ HOPR token ($100 \cdot 0.01$) that the ct-dapp distributes in a month.  

**APY:**
In this example, the expected rewards imply an APY of 12% for each of the 3 node runners.   