Welcome to the AssemblySoft.DevOps wiki!

The latest builds can be consumed via myGet using assemblysoft as the gallery search term.

## What does it do in plain english
The idea behind the DevOps project is that you can have your own client in the form of a custom .net project, whether web, windows or cloud and can easily run a set of your own tasks, simply by consuming the devops runner. Hook points allow complete independence to focus on writing the tasks, rather than thinking about getting the them run. This is achieved by writing .net libraries, scripts and processes which the task runner will take care of executing and reporting back status, errors and warnings. These tasks can run either in parallel or waiting for a specific order, to complete a set of tasks.

### What do i need to provide to get this thing cranked up
The task runner requires knowledge of where to load the tasks configuration file and it's root directory, in order to load assemblies and scripts, defined in the configuration file. The root path is provided in the constructor and the configuration file is passed in via the _Run_ method. Alternatively, tasks can be defined in code and passed to an overload of the _Run_ method.


## Example Usage

### WinForms example
The sample Winforms app provides an example of consuming the task runner and associated tasks by simulating the build of a software solution and associated dependencies.

### Asp.Net MVC example
The Sample web client provides an example of consuming the task runner via an asp.net mvc project.

_Note - The sample web client is running on a background thread in the sample using iisexpress. This is fine for a local project but be aware that any errors that cause the AppDomain to be brought down will also bring down the background thread._
_If you are serious about consuming on the web, consider using a webjob, windows service or framework capable of managing a long running process._


