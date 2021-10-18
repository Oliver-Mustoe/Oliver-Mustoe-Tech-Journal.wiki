In this page I detail how I setup a scheduled task on A Windows 10 VM

# Notes

**The examples given are for this specific lab, but these steps can be taken with any task**

First I logged in as a administrator and used the "run" program, with the command "taskschd.msc", opened Task Scheduler. I then right-clicked on Task Scheduler Library > Create Task which brought up a configuration screen for the task.  

In the general tab I filled out the Name tab with a name, for example "ping", for the task as well as configured, in the security options, for the task to be run with highest privileges.  

In the triggers tab I set a trigger for the task, for example "On a schedule", along with when it would start, for example "One time." I also went into the Advanced settings and configured the triggers settings, for example repeat every 5 minutes indefinitely.  

In the 