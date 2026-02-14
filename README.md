## Purpose of the Lab

The purpose of this lab was to explore and compare the performance of 
K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) classifiers using 
the Wine dataset from the scikit-learn library. The objective was to 
analyze how different parameter values (k for KNN and radius for RNN) 
affect classification accuracy and model behavior.

## Key Insights

From the KNN experiments, I observed that model accuracy varies with 
different values of k. Smaller k values tend to be more sensitive to 
individual data points, while moderate values provide better stability 
and generalization.

For the Radius Neighbors model, accuracy depended strongly on the 
selected radius. Smaller radius values sometimes resulted in outlier 
predictions, while larger radii included too many neighbors and reduced 
model selectivity. Overall, KNN showed more consistent performance 
across parameter choices.

## Challenges and Decisions

One important consideration was handling cases where Radius Neighbors 
produced no neighbors within the specified radius. I addressed this 
by using the outlier_label parameter. Additionally, I ensured proper 
train-test splitting and evaluated model performance using accuracy 
to maintain fair comparison between both classifiers.
