**Filter listed runs by selected parameters**

When there are many experiment runs to list, you may need to see only the ones that use particular feature. There are two directly ways of doing that. First under the [[experiment menu|Experiment-menu]], you can select “Fix a Feature” option and then in shown dialog you can select the feature name and its specific value. Note that in xDB, features are mostly (key, value) pairs. 

![](https://github.com/ardax/xDB/blob/master/doc/imgs/FixFeatureDialog.png)

If you like to fix all active features of a run, you can click “fix” link button in the command column of the results listing. This allows you to list all other runs that share the same parameters with that run. However, keep in mind that most of the time the listing only includes the selected run because no other run may share the same parameters.

**Group shared parameters of listed runs and show them together**

The results listing can be crowded with list of parameters. And sometimes all the listed runs in the page may share one or more parameters. In order to clear some space, such shared parameters are listed at the top of the listing highlighted in yellow color as shown in the sample screenshot below.

![](https://github.com/ardax/xDB/blob/master/doc/imgs/SharedParameterListing.png)

**Hide selected parameters in the results listing**

Results listing page shows all given input parameters for each experiment run. Note that we use feature and parameter interchangeably. However, sometimes your program uses certain features that have no or little significance and as you use more and more parameters, each row in the results listing gets crowded. In order to tidy things up, you can make such insignificant parameters be hidden. Under the [[experiment menu|Experiment-menu]], use “Hide Features in Listing” to get a dialog which lists all features seen in the experiment and then select those.

**Order results by best score or recency**

**Delete results taken on certain evaluation file or all**

**Delete results that have score less than given value**

Sometime resulting score of the experiment run might be very low and you may not like to keep them in the database. Such entries create crowded listing and consume space in the database. In order to delete such results quickly, use the menu option under the [[evaluation file menu|evaluation-file-menu]] and then first select the metric such as accuracy and then the threshold score. As you press “Delete” button all experiment runs having lower than given threshold score will be deleted automatically.

**Add baseline(s) to easily distinguish which runs achieve better than them**

For each experiment evaluation file, you can add one or more baseline scores. Under the [[evaluation file menu|Evaluation-File-Menu]], select "Add a New Baseline" option. Then give an appropriate name to the baseline and enter the score(s). You may choose to enter score for one or more metric types such as accuracy.

![](https://github.com/ardax/xDB/blob/master/doc/imgs/AddNewBaseline.png)

**Share results on eval. file with another user**

Other result-related features include
 * Page-by-page navigation
