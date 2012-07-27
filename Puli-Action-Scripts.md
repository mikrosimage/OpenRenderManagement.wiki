A rendering action in Puli is composed of 2 classes : a decomposer and a runner.

## The Decomposer

With Puli, tasks are split in one or more commands that will be executed concurrently on several machines.
A `Decomposer` is a python class that generates these commands from a task.
For example, say we want to split a Task that has a `START` and `END` into chunks of `PACKET_SIZE`, here's our Decomposer :

```
# coding: utf-8
from puliclient.jobs import TaskDecomposer
from puliclient.contrib.helper.helper import PuliActionHelper

class TestDecomposer(TaskDecomposer):
   def __init__(self, task):
       self.task = task

       # The decompose method will split the task from start to end in packet_size and call the addCommand method below for each chunk
       PuliActionHelper().decompose(task.arguments["START"], task.arguments["END"],
                                    task.arguments["PACKET_SIZE"], self)

   def addCommand(self, packetStart, packetEnd):
       # get all arguments from the Task
       cmdArgs = self.task.arguments.copy()

       # change values of start and end
       cmdArgs["START"] = packetStart
       cmdArgs["END"] = packetEnd
       cmdName = "%s_%s_%s" % (self.task.name, str(packetStart), str(packetEnd))

       # Add the command to the Task
       self.task.addCommand(cmdName, cmdArgs)
```

Now that we have our Decomposer, we will set it on the Task like this :

```
name = "25 commands with 4 frames per command"
args = {"START": 1, "END": 100, "PACKET_SIZE": 4}
task = Task(name, arguments=args, decomposer="test.TestDecomposer")
```

## The Runner

It's a class that defines the execution workflow for each command.

```
class TestRunner(CommandRunner):
    def execute(self, arguments, updateCompletion, updateMessage):
        helper = PuliActionHelper()

        # arguments corresponds to the dict that we added to the command in the Decomposer (cmdArgs)

        # if necessary, we can map path (for cross platform rendering)
        prodPath = helper.mapPath(arguments[PROJECT])

        # here we get the appropriate env for our rendering process
        env = helper.getEnv(am_version=arguments[ARNOLD_VERSION],       
                            maya_version=arguments[MAYA_VERSION],       
                            shave_version=arguments[SHAVE_VERSION],
                            crowd_version=’’,
                            home=os.environ["HOME"], 
                            job=os.path.basename(prodPath), 
                            jobdrive=os.path.dirname(prodPath), 
                            applis=helper.mapPath("/s/apps/lin"),
                            use_shave=0)

        # tells Puli that we are at 10% completion :
        updateCompletion(0.1)

        # 
        argsList = []
        for arg, value in arguments.items():
            argsList += [arg, value]
                         
        helper.execute(argsList, env=env)

        # tells Puli that this command is now done
        updateCompletion(1)    
```

## The helper module
