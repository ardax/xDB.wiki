API call is made via URL call. Currently there are five API functions as described below.

### Create a New Run

When you start running your program, it first creates a run record in an experiment. Only after making this call, your program is able to successful use the report API calls.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=create_new_run&experiment_id=[id]&token=[experiment-token]&params=[list-of-parameters]&dev=[dev-file]&test=[test-file]`

Here is the description of each parameter in this call:

* **cmd**: In order to create a new run in the experiment, set its value 'create_new_run'
* **experiment_id**: Open up experiment settings dialog to get the ID of the experiment
* **token**: Open up experiment settings dialog to get the token of the experiment
* **params**: Create a list of parameters separated by semi-colon ';'. A parameter can be a plain string or (name, value) pair written in "name=value" format.
* **dev**: Enter the name of the development file for this run
* **test**: Enter the name of the test file for this run (optional)

When successful, returned response is the unique ID of that newly created run. By using this ID, you will be able to use the next three API calls.

### Report Starting to Run

Before starting to report, make this call in order to report the time of start.

### Report Iteration Result

Generally machine learning programs run multiple iterations over the whole training data. Each iteration is also called epoch. You can evaluate your program's performance on the development and test file after finishing each epoch. By storing these values, you can observe how its performance changes over multiple epochs.

_URL Format:_

`[XDB-WebAddress]/php/reportEngine.php?cmd=report_iteration_result&run_id=[id]&experiment_id=[id]&token=[experiment-token]&is_test=[0/1]&is_best=[0/1]&epoch=[number]&fscore=[value]&precision=[value]&recall=[value]&accuracy=[value]&loss=[value]`

Here is the description of each parameter in this call:

* **run_id**: Set the ID of the current run.
* **token**: Set the token of the current experiment
* **is_test**: If reported result is for test file, set it to '1'; otherwise '0'
* **is_best**: 
* **epoch**: Set the numeric index of the epoch
* **fscore**: Set evaluation score in fscore metric (optional)
* **precision**: Set evaluation score in precision metric (optional)
* **recall**: Set evaluation score in recall metric (optional)
* **accuracy**: Set evaluation score in accuracy metric (optional)
* **loss**: Set loss value (optional)

### Report Finished Running

When your program finishes iterating, make this call in order to report the finish time. This call also removes the originated task from the task queue, if there is any.

### Get Next Task in the Queue

