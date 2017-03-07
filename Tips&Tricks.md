## Hide default parameters to reduce the clutter in the results listing

xDB allows you to select certain parameters from the available ones and make them hidden in the results listing. This is useful when there are unnecessary parameters and showing them might not be that important. Another use case is to hide default parameters, while keeping specialized versions of them still visible. 

To give an example, in a machine learning application, batch_size can be a parameter and it can take scalar values like 64, which is shown as batch_size=64 on the results listing. If there can be variant of that, like batch_size=128. Assume that most of the time you use its default value, that is 64. In such case, it is better to hide this parameter because when you see it is not listed, then you can assume that it is set to default value. 
