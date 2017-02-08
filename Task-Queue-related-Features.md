**Show Tasks in the Task Queue**

Use the [[experiment menu|Experiment-Menu]] to get the "Show TaskQueue" option. Clicking on that will list all the active and waiting tasks in the queue. Note that as each task is finished, they are removed from the list.

**Create a New Run in the Task Queue**

Use he [[experiment menu|Experiment-Menu]] to get the "Create a New Run" option. It will show a list of all available parameters to be used for selected experiment. Select the ones by checking corresponding boxes and then press "Create Run" button. If you like to continue create similar run by switching on other parameters, then press "Create Run & Cont." button which will create a new run with selected parameters and keep the dialog open with already selected parameters so that you can continue selecting new parameters and create another new run in the task queue.

**Create a New Run Similar to Existing Run**

If you like to create a run by tweaking one or two features of an existing run listed in the results listing, you can use the “run” link button of that run in the commands column of the results listing and get a feature selection dialog where all active features of that selected run is already selected. Then you can switch on and off certain features and hit the “Create Run” button.

**Manage Features**

When you update your program by adding new or removing existing parameters, since there is no direct link between your program and xDB, you may need to add or remove those parameters in the xDB manually so that you can create a new run with updated parameter set. Use the [[experiment menu|experiment-menu]] to get "Manage Features" options. This will open a dialog where you can freely edit all available parameters for selected experiment. Also keep in mind that if you run your program manually with new parameters and uses xDB API to input those experiment results, xDB automatically adds newly seen parameters from that run into the experiment so that you don’t have to enter them manually.