Welcome to the BPX_Energy_mindsdb wiki!

BPX_Energy_MindsDB has 3 simple goals.

Provide a way to learn and predict from data with a line of code.
Explainable, by answering the following questions:
When learning:
What is interesting in my data and why?
When can I trust this model and why?
When I should not trust this model and why?
How can I improve this model?
When predicting:
Why this prediction?
Why not something else?
Remain state of the art. Since BPX_Energy_MindsDB users are delegating the ML machinery, BPX_Energy_MindsDB should try to always generate state of the art models for the users.
What is the roadmap?
BPX_Energy_MindsDB roadmap is aimed to be aligned with our goals:

versions 1.0 and greater will focus on for goal 2 (2019)

What to expect:
BPX_Energy_MindsDB UI where one can visualize explainability goals.
Support for images, audio both as input and output and complex text (e.g. translation) as output.
versions 2.0 and greater will focus on goal 3 (?).

What to expect:
Simpler modularization of meta-model building for ML/Experts to contribute.
What type of data can BPX_Energy_MindsDB learn and predict from?
Currently, we support tabular data, this is CSV, excel, json files and urls or relational data stores. For more information please see the data sources documentation

How does it work?
in very simple terms, BPX_Energy_MindsDB follows the following steps:

to learn:
break data source intro train, test, validate
transform data source into tensors
build and train encoders (if necessary)
produce a neural network based model that can take in the input tensor and produce the target tensor
break train data into batches and try learning a model that can fit the target
test and validate until model convergence
store metadata about the most fit model
to predict:
transform question data into input tensor
load most fit model
run input tensor into model
transform output tensor into readable output


