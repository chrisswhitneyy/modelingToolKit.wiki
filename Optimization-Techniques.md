# Example Workflow 
An example workflow of optimizing a model with very little initial information can be the following, 
1. Evaluate the model using a large scale random sampling experiment (parameter sets > 100,000)
2. Run a testing training experiment to see which data set is the best training set 
3. Rerun random sampling if needed 
4. Optimize using GA or Fmincon to obtain an optimal parameter set for all the data sets

# Random Sampling 
When dealing with a large hyper dimensional search space (many parameters with wide bounds) one does not want to using usual optimization techniques until they throughly search the space. The random sampling experiment is one possible solution. At a high level it works by generating many parameter sets of random numbers then run the model on each of these sets and returns the best parameter set. 

This technique is accomplished using the SAFE toolbox **model_evaluation** and **model_evaluation_par** to evaluate the model. It also use the function **AAT_Sampling** to generate the random parameter sets.  