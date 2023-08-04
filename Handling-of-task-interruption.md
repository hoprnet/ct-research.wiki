Some modules, the [`Netwatcher`](Netwatcher-and-Postman) and the [`EconomicHandler`](EconomicHandler), deeply rely on asynchronous method thanks to the `asyncio` library.

Those modules are executing methods in a continuous manner using:
```python
import asyncio
from someclass import SomeClass

instance = SomeClass()

loop = asyncio.new_event_loop()
loop.run_until_complete(instance.start())
```

The start method mentioned up-above schedules the execution of other instance's methods:
```python
import asyncio

async def start(self):
  self.tasks.add(asyncio.create_task(self.some_method()))

  await asyncio.gather(*self.tasks)
```

The methods similar to `self.some_method()` include an "infinite" while-loop, that will terminate only if some flag is set to `False`.
Once those method run, there's only three possibility to terminate them:
- a given flag is set to `False` which will naturally terminate the while-loop
- an unhandled error occurs and breaks the instance
- someone is "killing" the instance manually using `SIGINT` or `SIGTERM`

In the last case, it is desired to have the termination to be as quick as possible without breaking something else.
The `asyncio` documentation is quite vague on what is the best method to terminate a task manually, but community stated the following:
- each task should have a `done_callback` added before termination `task.add_done_callback(<callback>)`. This avoid task to have a pending status after cancellation.
- when the interruption is done, tasks needs to be cancelled using `task.cancel()`