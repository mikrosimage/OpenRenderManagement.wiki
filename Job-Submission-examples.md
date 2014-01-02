### 1. Simple Graph

Let's write a graph to execute a single command.

```
# coding: utf-8
from puliclient import Task, Graph

# First we create a graph
graph = Graph( 'a simple graph' )

# To define a Task, we need 3 arguments :
#   - its name
#   - a runner is a python class that defines the workflow execution for a given job type. 
#     Here, we will use GenericRunner, which simply executes a command line.
#   - an arguments dict 
name      = "list job"
runner    = "puliclient.contrib.generic.GenericRunner"
arguments = {"cmd": "ls"}

# Then add a new task to the graph
graph.addNewTask( name, runner=runner, arguments=arguments )

# Finally submit the graph to the server
graph.submit("puliserver", 8004)
```

### 2. Sequence Graph

Let's write a graph to execute a sequence of commands.

This is useful to repeat a given process with several attributes changes.
For instance we might want to render frame sequence for an animated movie.

```
# coding: utf-8
from puliclient import Task, Graph

# Common arguments for a job are:
#  - cmd: String indicating command line to execute
#  - prod/shot: Strings indicating the production and shot names
#  - start/end: Integers indicating start and end frame number when rendering a sequence
#  - packetSize: An integer indicating the number of frames to "group" for rendering a sequence. 
#                 Each group of frame will be rendered on a single node
defaultArgs =  { "cmd":"sleep 30", "start":1, "end":10, "packetSize":1, "prod":"test", "shot":"test" }

# A decomposer will analyze the arguments and decompose the process into one or several commands.
# GenericDecomposer will take into account: start, end and packetSize values to create
# several sub commands. Commands will go from start to end grouped by packetSize frames.
defaultDecomposer = "puliclient.contrib.generic.GenericDecomposer"

# When creating a graph without a root task or taskgroup, a default taskgroup is created with the name 
# of the graph
graph = Graph('simpleGraph', poolName='default')

# A task is created, decomposed and have its resulting commands attached
graph.addNewTask( name="my task", arguments=defaultArgs, decomposer=defaultDecomposer )

# Finally submit the graph to the server
graph.submit("pulitest", 8004)
```



### 3. A chain of tasks

Let's create a graph with dependencies. The graph will have several tasks that will be executed in a specific order.

```
# coding: utf-8
from puliclient import Task, Graph

defaultArgs =  { "cmd":"sleep 15", "start":1, "end":5, "packetSize":1, "prod":"test", "shot":"test" }
defaultDecomposer = "puliclient.contrib.generic.GenericDecomposer"

graph = Graph('simpleGraph')
task1 = graph.addNewTask(name="task1", arguments=defaultArgs, decomposer=defaultDecomposer)
task2 = graph.addNewTask(name="task2", arguments=defaultArgs, decomposer=defaultDecomposer)
task3 = graph.addNewTask(name="task3", arguments=defaultArgs, decomposer=defaultDecomposer)    
task4 = graph.addNewTask(name="task4", arguments=defaultArgs, decomposer=defaultDecomposer)    
task5 = graph.addNewTask(name="task5", arguments=defaultArgs, decomposer=defaultDecomposer)    
task6 = graph.addNewTask(name="task6", arguments=defaultArgs, decomposer=defaultDecomposer)    

# Create a chain of dependencies, execution order will be: 
# task1 > task4 > task3 > task2 > task5 > task6
# A dependency is considered valid when a specific status is reached for the target task. 
# The default status value is DONE.
graph.addChain( [task1, task4, task3, task2, task5, task6] )

graph.submit(host="puliserver")
```