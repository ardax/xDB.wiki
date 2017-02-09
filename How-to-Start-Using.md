When you login to your account, it opens up at the home section of your account. Normally, it lists all experiments along with their latest and best results on existing evaluation file(s) in those experiments. However, when you login immediately after setting up the xDB, there won't be any experiment to list.

**1. First Create a New Experiment**

In your home tab, find the link button titled "Create a new Experiment" and then enter an appropriate name in the shown dialog. Pressing "Create" button will create your first experiment with given name and directly set it as the selected experiment. You can see the name of your experiment in the toolbar.

**2. Get to Experiment Settings**

In order to make your program input any result into the xDB, first you need to know the experiment ID and token for that experiment. Click on the experiment name which brings up the [[Experiment Menu|Experiment-Menu]]. Select the "Show Settings" option. This will opens up a dialog window showing the experiment ID and Token for that selected experiment.

**3. Use xDB API Calls in your Program**

Check [[API Calls|API-calls]] section to understand how you make an API call from your program. Specify required parameters for each call and this will make your program create a run instance under selected experiment and save the results for that run.