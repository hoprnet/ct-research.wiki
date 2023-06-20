This page contains pseudo-code that describes how a `NetWatcher` works, and it's relations to the other classes.

## Global purpose
`NetWatcher` is a python class with a HOPRd node attached. It act as a pod in a K8s architecture.

The purpose of this instance is to ping all the available peers around it, gather some metrics that could help to analyse the network, and create channels between each visible peer and itself.

## Functionality requirements 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- `gather_peers()` and retrieves (at least) the connection latency
- opens channels to its connected peer
- every `param_delay` minutes, its peer list is sent to the Aggregator via HTTP POST request, and the list is wiped out.
- implements a channel management strategy for opening and closing channels 
- implements a funding strategy to fund open channels
- execute tasks stored in a Celery Queue (send messages to peers)
- generate tasks in a Celery Queue (store successful/unsuccessful tasks)

## Unit tests 
- test execution logic
- test react to Celery queue's tasks
- test create Celery tasks


## Implementation snippets

### HTTP implementation
```python
import requests

url = 'aws.randomroute.hoprnet/ct/financial_distribution/aggregator/send_list'
json_object = {'peer_list': [[0xF4, 121ms], [0xA9, 54ms]]}

x = requests.post(url, json=json_object)

print(x.text)
```
