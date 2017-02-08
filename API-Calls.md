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

**Report Starting to Run**

**Report Iteration Result**

**Report Finished Running**

**Get Next Task in the Queue**

