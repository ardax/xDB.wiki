
**Experiment**

If you have a task like named entity recognition or sentiment analysis, each of such different class of tasks can be created as an experiment in the xDB.

**Evaluation Evaluation Files**

xDB assumes that you have an evaluation file to test your solution (eg. model) on an evaluation file and get the result of that evaluation. There can be two types of evaluation file: development and test. You are expected to improve your model on development set, as its name suggests and then apply the best model on the test set to get the final evaluation score. For each experiment, you can use multiple development files. When you want to use a test file, use it in pair with development file.

**Experiment Run**

In an experiment, you can run your program with input parameters and evaluation file. We assume that each such run first generates a model and then evaluates that model on a given evaluation file(s). In one experiment, you may consider to run your program with different combination of parameters.

**Experiment Run Parameters**

We assume that as your program runs each time, you consider different input parameters to generate your model and find the best model that scores the highest at the evaluation. In xDB environment, we assume parameters are (key, value) pairs. In other words, each parameter has a name and it may take multiple values. Nevertheless, parameter can also consists of just a name. In that case, xDB assigns NA (Not available) as its value.

**Experiment Results**

With xDB, you can currently store four evaluation result types for each experiment run: precision, recall, fscore and accuracy. Based on your experiment type, your program might generate one or all of them at the same time. 

**Experiment Token**

When you need to input experiment results via xDB API, token represents your login information. This is needed because API does not support login. When API call is made, instead of providing username and password, you use this token instead. This allows you keep your login information in secure. Anyone who has this token can insert a result into your experiment. Note that sharing this token publicly can cause abusive issues. Nevertheless, it also allows you to share it with trusted parties and let them enter new results into your experiment, which is especially useful when people work in groups on the same experiment.
