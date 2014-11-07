### Presentation

A job consists of a set of processes that will be submitted on Puli server. The processes will be handled by the server and dispatched to specific render nodes (workers) across the network.  
Depending on the construction of the job, several processes might be run in parallel in order to make the better use of a renderfarm.

A job is represented with a Directed Acyclic Graph. Each vertex is a **Task** or a **Taskgroup** (commonly named "node"), each edge is a **dependency** between two nodes.  

A **TaskGroup** represents a group of tasks, a taskgroup has no execution of itself, it is only a 'folder' container.  
A **Task** is a logical element having one or more commands to execute on a render node.  
A **Command** is the lowest execution level, it is ultimately a computer command to be started on the worker machine, for instance: `ls`, `kick myfile.ass`, `ffmpeg -i myfile.avi -vc h263 out.avi` ...
**Commands** are usally not created directly in the submission script, there are more often created by a _decomposer_ object (related to a **Task**)

For a common pipeline, users will create and use graphs like this one: 
```
* MyShot
  - preprocess (a task with a single command creating an aggregated scene file)
  - render (a task containing the actual rendering commands)
    - command: render frame 1
    - command: render frame 2
      ...
    - command: render frame n
  - postprocess ( a task with an ffmpeg command to create a movie from the rendered sequence)
```

**The top-level node (a task group or a task) usually has a particular meaning in the pipe.**
**It is commonly defined with the following tags (see later for tags definition):**  
- **type**: used by the production management and eventuelly defines a specific icon in Puli's GUI  
- **prod/shot**: production and shot names  
- **nbFrames**: the number of frames in the whole graph  
- **imageFolder**: the destination folder for output data  

### A simple example 

Let's write a job that will execute the 'ls' command :

```python
# coding: utf-8
from puliclient import Task, Graph

# First we create a graph
tags= { "type": "JobType", "prod":"prodName", "shot":"shotName" }
graph = Graph( 'a simple graph', tags=tags )

# To define a Task, we need 3 arguments :
#   - its name
#   - a runner is a python class that defines the workflow execution for a given job type. 
#     Without special definition, we will use the DefaultCommandRunner, which simply executes a 
#     command line.
#   - an arguments dict 
name      = "list job"
arguments = {"cmd": "ls"}

# Then add a new task to the graph
graph.addNewTask( name, arguments=arguments )

# Finally submit the graph to the server
graph.submit("puliserver", 8004)
```


### API general presentation

Full documentation available in the `Puli/docs` folder of the repository.

**Graph**  
Data structure to submit to Puli server. It describes one or several tasks that will be executed on the renderfarm.  
Most important graph attributes are:
- an optionnal root task or taskgroup
- an optionnal pool of workers to be executed on
- an optionnal maxRN: the maximum number of workers to use in parallel for the graph.

**TaskGroup**  
A node of a graph that can contain other nodes: taskgroups or tasks
It has a name and other arguments similar to the task's arguments.

**Task**  
A node of the node that can contain commands i.e. processes that will be executed on a rendernode.  
Important properties are:

Property | Type | Role
---|---|:---
**runner**| string | name of the class defining the workflow execution for a given job type
**decomposer**| string | name of the class creating actual commands for a new task (using its arguments dict)
**arguments**| dict | a dictionnary containing useful values for the decomposer to generate appropriate commands (start/end frames, timeout value if needed...)
**tags**| dict | a dictionnary of values, some of wich are used by _Puli_ and the GUI _FeedBack_
**dispatchKey**| int | the priority of this task
**ramUse**| int | the minimum amount (in **MB**) of memory needed to handle this task
**lic**| string | one or several licences constraint separated by **&**
**timer**| int | a timestamp indicating when a job is allowed to start
**minNbCores**| int | the minimum number of cores needed to handle this task
**maxNbCores**| int | the maximum number of cores needed to handle this task



### How to setup common values of the **tags** dict
This dictionnary can hold custom tags but some _specific_ tags are used by Puli and its GUI tool FeedBack.  

|Name | Role |
| ------- | :--- |
| **type** | allows to sort and filter jobs in GUI (supported jobs include: mtoa, nuke, mentalray, maya, katana, playblast...). This value will be used to display an informationnal icon for each task |
| **prod** | a production name, allows to sort/filter jobs by production |
| **shot** | a shot name (previously "plan"), used to sort jobs  |
| **plan** | DEPRECATED, use shot instead | 
| **nbFrames** | uses in GUI when estimating average frame time and ETA | 
| **imageFolder** | if specified, allows to open resulting images in a sequence viewer from GUI |
| **paused** | allows to submit a job whith a default status = "PAUSE" |

Here is an example of a task created with a **tags** dict:  
`task = Task( name, runner=runner, arguments=arguments, tags={“prod”:”blah”, ...} )`

>**Note**: Feedback (Puli's GUI) expects to find several tags for each job to display useful information.  
>To avoid having annoying warnings in Feedback, it is recommended to set the following tags:  
>**prod**, **shot** and **nbFrames**

### How to specify the need of a rendering license

You must specify the argument `lic` for the Task :

`task = Task(name, runner=runner, arguments=arguments, lic=”maya”)`

This will tell Puli that in order to allow the attribution of a command of this task to a rendernode, it will first need to check if there is a license available.  
The max number of available licenses is set by the renderfarmer. Every time a command is sent to a rendernode, the counter of the relevant license is incremented.   
When no more license is available, Puli will wait until a command that uses a token terminates.  

To specify the need of multiple licenses on a single task :

`task = Task(name, runner=runner, arguments=arguments, lic=”maya&shave”)`


### Write more complex jobs

Several examples are given in the [following guide](submission-examples).



### NOTES
- timeout can be handled via the runner class