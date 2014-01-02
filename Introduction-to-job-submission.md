A job consists of a set of processes that will be submitted on Puli server. The processes will be handled by the server and dispatched to specific render nodes (workers) across the network.  
Depending on the construction of the job, several processes might be run in parallel in order to make the better use of a renderfarm.

A job is represented with a Directed Acyclic Graph (or DAG). Each vertex is a **Task** or a **Taskgroup** (commonly named "node"), each edge is a **dependency** between two nodes.  

A **TaskGroup** represents a group of tasks, a taskgroup has no execution of itself, it is only a 'folder' container.  
A **Task** is a logical element having one or more commands to execute on a render node.  
A **Command** is the lowest execution level, it is ultimately a computer command to be started on the worker machine, for instance: `ls`, `kick myfile.ass`, `ffmpeg -i myfile.avi -vc h263 out.avi` ...

Graph:
- name
- pool

TaskGroup:
- name

Task:
- name
- runner
- decomposer
- dictionnary of arguments
- dictionnary of tags

Command:
- arguments

### A simple example 

Let's write a job that will execute the 'ls' command :

```
# coding: utf-8
from puliclient import Task, Graph

# To define a Task, we need 3 arguments :
# - its name
name = "list job"

# - a runner is a python class that defines the workflow execution for a given job type. Here, we will use GenericRunner, which simply executes a command line.
runner = "puliclient.contrib.generic.GenericRunner"

# - an arguments dict 
arguments = {"cmd": "ls"}

task = Task(name, runner=runner, arguments=arguments)

# Then, we define the submission Graph with the previously defined task
graph = Graph(name, task)

# Finally submit the graph to the server
graph.submit("puliserver", 8004)
```

### How to specify the need of a rendering license

You must specify the argument `lic` for the Task :

`task = Task(name, runner=runner, arguments=arguments, lic=”maya”)`

This will tell Puli that in order to allow the attribution of a command of this task to a rendernode, it will first need to check if there is a license available.
The max number of available licenses is set by the renderfarmer. Every time a command is sent to a rendernode, the counter of the relevant license is incremented. 
When no more license is available, Puli will wait until a command that uses a token terminates.

To specify the need of multiple licenses on a single task :

`task = Task(name, runner=runner, arguments=arguments, lic=”maya&shave”)`

### Write more complex jobs

If you want to dispatch a job composed of 4 tasks, rather than submit 4 graphs, you can regroup these tasks under a TaskGroup and add this TaskGroup to the Graph :

```
# coding: utf-8
from puliclient import Task, TaskGroup, Graph

runner = "puliclient.contrib.generic.GenericRunner"

# Create the tasks A, B, C and D
nameA = "hello world task A"
argumentsA = {"cmd": "echo Hello, A-World!"}
taskA = Task(nameA, runner=runner, arguments=argumentsA)

nameB = "hello world task B"
argumentsB = {"cmd": "echo Hello, B-World!"}
taskB = Task(nameB, runner=runner, arguments=argumentsB)

nameC = "hello world task C"
argumentsC = {"cmd": "echo Hello, C-World!"}
taskC = Task(nameC, runner=runner, arguments=argumentsC)

nameD = "hello world task D"
argumentsD = {"cmd": "echo Hello, D-World!"}
taskD = Task(nameD, runner=runner, arguments=argumentsD)

# Create the TaskGroup that will hold all 4 tasks
taskGroup = TaskGroup("complex job")
taskGroup.addTask(taskA)
taskGroup.addTask(taskB)
taskGroup.addTask(taskC)
taskGroup.addTask(taskD)

# Create and submit the graph to the dispatcher
graph = Graph("complex job", taskGroup)
graph.submit("puliserver", 8004)
```

### Write jobs with dependencies

If you need to have a job wait for the outcome of another job, here's how to do it :

```
# coding: utf-8
from puliclient import Task, TaskGroup, Graph, DONE

# Create the tasks A, B, C and D
nameA = "hello world task A"
runnerA = "puliclient.contrib.generic.GenericRunner"
argumentsA = {"cmd": "echo Hello, A-World! && sleep 10"}
taskA = Task(nameA, runner=runnerA, arguments=argumentsA)

nameB = "hello world task B"
runnerB = "puliclient.contrib.generic.GenericRunner"
argumentsB = {"cmd": "echo Hello, B-World! && sleep 10"}
taskB = Task(nameB, runner=runnerB, arguments=argumentsB)

nameC = "hello world task C"
runnerC = "puliclient.contrib.generic.GenericRunner"
argumentsC = {"cmd": "echo Hello, C-World! && sleep 10"}
taskC = Task(nameC, runner=runnerC, arguments=argumentsC)

nameD = "hello world task D"
runnerD = "puliclient.contrib.generic.GenericRunner"
argumentsD = {"cmd": "echo Hello, D-World! && sleep 10"}
taskD = Task(nameD, runner=runnerD, arguments=argumentsD)

# Declare the dependencies: D depends on B and C which themselves depend on A
#
#   +---+---+---+
#   |   | B |   |
#   | D +---+ A |
#   |   | C |   |
#   +---+---+---+
#
taskB.dependsOn(taskA, [DONE])
taskC.dependsOn(taskA, [DONE])
taskD.dependsOn(taskB, [DONE])
taskD.dependsOn(taskC, [DONE])
 
# Create the TaskGroup
taskGroup = TaskGroup("complex job")
taskGroup.addTask(taskA)
taskGroup.addTask(taskB)
taskGroup.addTask(taskC)
taskGroup.addTask(taskD)

# Submit the graph
graph = Graph("complex job", taskGroup)
url, message = graph.submit("puliserver", 8004)
```
