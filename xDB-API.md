API call is made via URL call. Currently there are five API functions as described below.

**Create a New Run**

When you start running your program, it first creates a run record in an experiment. Only after making this call, your program is able to successful use the report API calls.

Example call:
[XDB-Address]/php/reportEngine.php?cmd=create_new_run&experiment_id=[id]&token=[experiment-token]&params=[list-of-parameters]&dev=[dev-file]&test=[test-file]

**Report Starting to Run**

**Report Iteration Result**

**Report Finished Running**

**Get Next Task in the Queue**

