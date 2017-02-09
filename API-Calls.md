API call is made via URL call. Currently there are five API functions as described below.

### Create a New Run

When you start running your program, it first creates a run record in an experiment. Only after making this call, your program is able to successful use the report API calls.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=create_new_run&experiment_id=[id]&token=[experiment-token]&params=[list-of-parameters]&dev=[dev-file]&test=[test-file]`

Here is the description of each parameter in this call:

* **cmd**: Set its value 'create_new_run'
* **experiment_id**: Open up experiment settings dialog to get the ID of the experiment
* **token**: Open up experiment settings dialog to get the token of the experiment
* **params**: Create a list of parameters separated by semi-colon ';'. A parameter can be a plain string or (name, value) pair written in "name=value" format.
* **dev**: Set the name of the development file for this run
* **test**: Set the name of the test file for this run _(optional)_

When successful, returned response is the unique ID of that newly created run. By using this ID, you will be able to use the next three API calls.

### Report Starting to Run

Before starting to report, make this call in order to report the time of start.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=report_run_start&experiment_id=[id]&token=[experiment-token]&run_id=[id]`

Here is the description of each parameter in this call:

* **cmd**: Set its value 'report_run_start'
* **run_id**: Set the ID of the current run
* **token**: Set the token of current experiment

### Report Iteration Result

Generally machine learning programs run multiple iterations over the whole training data. Each iteration is also called epoch. You can evaluate your program's performance on the development and test file after finishing each epoch. By storing these values, you can observe how its performance changes over multiple epochs.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=report_iteration_result&run_id=[id]&experiment_id=[id]&token=[experiment-token]&is_test=[0/1]&is_best=[0/1]&epoch=[number]&fscore=[value]&precision=[value]&recall=[value]&accuracy=[value]&loss=[value]`

Here is the description of each parameter in this call:

* **cmd**: Set 'report_iteration_result'
* **run_id**: Set the ID of the current run.
* **token**: Set the token of the current experiment
* **is_test**: If reported result is for test file, set it to '1'; otherwise '0'
* **is_best**: It is up to your program to decide whether reported epoch has the best development or test score. If it is the best, then set it to '1'; otherwise '0' 
* **epoch**: Set the numeric index of the epoch
* **fscore**: Set evaluation score in fscore metric _(optional)_
* **precision**: Set evaluation score in precision metric _(optional)_
* **recall**: Set evaluation score in recall metric _(optional)_
* **accuracy**: Set evaluation score in accuracy metric _(optional)_
* **loss**: Set loss value _(optional)_

### Report Finished Running

When your program finishes iterating, make this call in order to report the finish time. This call also removes the originated task from the task queue, if there is any.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=report_run_finish&experiment_id=[id]&token=[experiment-token]&run_id=[id]`

Here is the description of each parameter in this call:

* **cmd**: Set its value 'report_run_finish'
* **run_id**: Set the ID of the current run
* **token**: Set the token of current experiment

### Get Next Task in the Queue

If you have a special program that looks for a new task in the task queue of xDB and automatically start your program with selected parameters given in that that, you can get that next task by calling this API function.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=get_new_task&experiment_id=[id]&token=[experiment-token]`

Here is the description of each parameter in this call:

* **cmd**: Set its value 'get_new_task'
* **token**: Set the token of the current experiment
* **experiment_id**: Set the ID of the current experiment
