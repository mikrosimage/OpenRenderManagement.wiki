### A Simple sequence Graph

A graph is created with only a name attribute (a default taskgroup will be created).
Graph's method addNewTask() will create a 'sleep' task, decompose it to be executed as a sequence and attach it to the graph. Finally the graph is submitted on the server.

```
# coding: utf-8
from puliclient import Task, Graph, GraphDumper

# Common arguments for a job are:
#  - cmd: String indicating command line to execute
#  - prod/shot: Strings indicating the production and shot names
#  - start/end: Integers indicating start and end frame number when rendering a sequence
#  - packetSize: An integer indicating the number of frames to "group" for rendering a sequence. 
#                 Each group of frame will be rendered on a single node
defaultArgs =  { "cmd":"sleep 30", "start":1, "end":10, "packetSize":1, "prod":"test", "shot":"test" }

# A decomposer will analyze the arguments and decompose the process into one or several commands.
# GenericDecomposer will take into account: **start**, **end** and **packetSize** values to create several sub commands. Commands will go from **start** to **end** grouped by **packetSize** frames.
defaultDecomposer = "puliclient.contrib.generic.GenericDecomposer"

# When creating a graph without a root task or taskgroup, a default taskgroup is created with the name of the graph
graph = Graph('simpleGraph', poolName='default')

# A task is created, decomposed and have its resulting commands attached
graph.addNewTask( name="my task", arguments=defaultArgs, decomposer=defaultDecomposer )

# Finally submit the graph to the server
graph.submit("pulitest", 8004)
```