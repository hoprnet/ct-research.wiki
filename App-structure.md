
## 2023-06-15 Proposition

### v1
<img src="https://github.com/hoprnet/ct-research/assets/61140535/fd42714f-c6bc-4a63-bced-83db17fcc4a7"  width="75%" height="75%">

### v2
*Comment: First inputs and propositions from Tino*
<img src="https://github.com/hoprnet/ct-research/assets/61140535/c2bfacd3-1030-42cf-bac9-8cdf40791121"  width="75%" height="75%">

Instructions to send messages to a node comes from the `EconomicHandler` which creates tasks in a queue. Here's an implementation sample for such a task:
- On the `EconomicHandler` side
```python
from celery import Celery

app = Celery('tasks', broker='amqp://guest@localhost//')

@app.task
def send_1hop_messages(peer_id: str, count: float):
    return await send_messages(peer_id, count)
```
- On the ct-dApp side:
```python
app = Celery('tasks', broker='amqp://guest@localhost//')

def client():
    res = send_1_hopr_message.delay("0xF7", 12)
    return res

def worker():
    app.worker_main()
```

### v3
*Comment: Added a queue from ct instances and `EconomicHandler` to deals with undelivered messages*
<img src="https://github.com/hoprnet/ct-research/assets/61140535/4403bc03-6d25-4862-a590-5dfad97ddaf6"  width="75%" height="75%">

### v4
*Comment: Added subgraph that allows us to establish the link between the safe address and the safe staking amount* 
<img src="https://github.com/hoprnet/ct-research/assets/43137759/713f1e0c-0c37-4eef-9e0d-397c31962c5a"  width="75%" height="75%">

### v5
*Comment: Added the AggTrigger that triggers every Xhours the Aggregator to store its data in the metricTable*
<img src="https://github.com/hoprnet/ct-research/assets/61140535/18d23c8d-9591-447d-842b-04095d06955e"  width="75%" height="75%">


### History
- [v1](App-Structure-V1), [v2](App-Structure-V2), [v3](App-Structure-V3), [v4](App-Structure-V4)