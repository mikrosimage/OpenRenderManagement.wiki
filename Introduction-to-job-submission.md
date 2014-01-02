### Presentation

A job consists of a set of processes that will be submitted on Puli server. The processes will be handled by the server and dispatched to specific render nodes (workers) across the network.  
Depending on the construction of the job, several processes might be run in parallel in order to make the better use of a renderfarm.

A job is represented with a Directed Acyclic Graph (or DAG). Each vertex is a **Task** or a **Taskgroup** (commonly named "node"), each edge is a **dependency** between two nodes.  

A **TaskGroup** represents a group of tasks, a taskgroup has no execution of itself, it is only a 'folder' container.  
A **Task** is a logical element having one or more commands to execute on a render node.  
A **Command** is the lowest execution level, it is ultimately a computer command to be started on the worker machine, for instance: `ls`, `kick myfile.ass`, `ffmpeg -i myfile.avi -vc h263 out.avi` ...
**Commands** are usally not created directly in the submission script, there are more often created by a _decomposer_ object (related to a **Task**)

For a common pipeline, users will create and use graphs like this one:  
* MyShot
  - preprocess (a task with a single command creating an aggregated scene file)
  - render (a task containing the actual rendering commands)
    - command: render frame 1
    - command: render frame 2
      ...
    - command: render frame n
  - postprocess ( a task with an ffmpeg command to create a movie from the rendered sequence)

### A simple example 

Let's write a job that will execute the 'ls' command :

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


### Definition of the API elements

Full documentation available in the `Puli/docs` folder of the repository.

**Graph**:  
Data structure to submit to Puli server. It describes one or several tasks that will be executed on the renderfarm.  
Most important graph attributes are:
- an optionnal root task or taskgroup
- an optionnal pool of workers to be executed on
- an optionnal maxRN: the maximum number of workers to use in parallel for the graph.

**TaskGroup**:  
A node of a graph that can contain other nodes: taskgroups or tasks
It has a name and other arguments similar to the task's arguments.

**Task**:  
A node of the node that can contain commands i.e. processes that will be executed on a rendernode.
Important attributes are:

Attribute | Role
---|:---
runner | a class defining the workflow execution for a given job type
decomposer|a class creating actual commands for a new task (using its arguments dict)
arguments|a dictionnary containing useful values for the decomposer to generate apprpriate commands
tags|a dictionnary of values, some of wich are used by _Puli_ and the GUI _FeedBack_
dispatchKey|the priority of this task
ramUse|the minimum amount of memory needed to handle this task
lic|one or several licences constraint
timer|a timer to delay the beginning of this task
minNbCores|the minimum number of cores needed to handle this task
maxNbCores|the maximum number of cores needed to handle this task

**Command**:  
- arguments

### How to setup common values of the **tags** dict
This dictionnary can hold custom tags but some _specific_ tags are used by Puli and its GUI tool FeedBack.  

|Name | Role |
| --- | :--- |
| **type** | allows to sort and filter jobs in GUI (supported jobs include: mtoa, nuke, mentalray, maya, katana, playblast...) |
| **prod** | a production name, allows to sort/filter jobs by production |
| **shot** | a shot name (previously "plan"), used to sort jobs  |
| **plan** | DEPRECATED, use shot instead | 
| **nbFrames** | uses in GUI when estimating average frame time and ETA | 
| **imageFolder** | if specified, allows to open resulting images in a sequence viewer from GUI |
| **paused** | allows to submit a job whith a default status = "PAUSE" |

Here is an example of a task created with a **tags** dict:  
`task = Task( name, runner=runner, arguments=arguments, tags={“prod”:”blah”, ...} )`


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