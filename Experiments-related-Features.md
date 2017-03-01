**Create a new experiment**

Experiment is place where you keep all your runs under. Check [[Experiments|Experiments]] section for more description. In order to create a new experiment, you can use "Create a new Experiment" link in the home tab. Or, you can click the xDB logo on the toolbar and then use menu option under that drop-down main menu. As you press the link or select menu option, a new dialog window will pop up, where you enter the name of this new experiment. If you enter the same name with already existing experiment, system will not accept and return an error message. When new experiment is created successfully, then page is set to the new experiment page. From there you can set its settings, manage its features and do other things specific to the experiments.

**Open experiment settings**

In order to edit settings of experiment, you need to open the settings window of the experiment. From the toolbar, open the [[experiment menu|Experiment-menu]] by clicking on the toolbar section where the name of the experiment is shown. As you click, drop-down menu becomes visible. From that menu, select "Show Settings" option, which opens up the settings window.

<center>
![](https://github.com/ardax/xDB/blob/master/doc/imgs/ExperimentSettings.png)
</center>

**Change experiment name**

You can rename an experiment after you created it. In order to do that, open the settings window of that experiment. There will be input field where you can change the existing title of the experiment. Edit it and press "Update" button to save the changes.

**Delete whole experiment or results**

You may need to delete the whole experiment with all its runs, if you don't want to keep it on your computer. To do that, you need to open the experiment menu from the toolbar and then select "Delete This Experiment". Since this is an irreversible operation, it will show a popup window asking whether you are sure about that or not. If you confirm that, then whole experiment will be deleted from the database completely. 

You can also delete all results without deleting the experiment itself. In order to do that, you again open the experiment menu and then select "Delete All Results" option. Again, since this is an irreversible operation, it asks you whether you are sure or not. As you say yes, it will delete all the results.

**Set which score type (eg. accuracy) to see in the listing**

Different experiments can be evaluated based on different metrics. Having said that, you may need to see only relevant metric scores on the results listing. In order to select certain metrics and hide the others, you need to open the experiment settings. Then, you will see available metrics; precision, recall, f-score and accuracy. Select the ones you need by checking the corresponding checkbox listed at their sides. Then press "Update" button. As the page reloads, those selected metrics will become only the visible scores in the results listing.

**Let other people insert new results by sharing exp. token**

You can allow other people to insert new experiment results by giving them the experiment ID and token of the experiment. Then they can use the [[xDB API|API-Calls]] without even needing to open an account in the xDB environment. You can reach the experiment ID and its token by opening the settings panel of that experiment.