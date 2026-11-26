# EDAB2724 Assignments

Three data analytics projects covering probabilistic modelling, machine learning and natural language processing.

## Assignment 1: Bayesian Networks on Subsistence Retail Data
Explores a subsistence retail dataset to find which factors drive purchase intention. It starts with a correlation heatmap (Pearson r, with p-values shown in the cells) to pick one variable from each of nine categories. I then build an expert-designed DAG and compare it to one learned from the data, learn the parameters to create a Bayesian Network, and run six inference scenarios to see how the chosen variables affect purchase intention.

## Assignment 2: Credit Scoring under Class Imbalance
Predicts mortgage defaults on a highly imbalanced dataset, where only about 0.26% of loans default. I compare a main model against at least two benchmarks, handle the imbalance explicitly, tune hyperparameters, and choose a decision threshold using validation data only. The final model is tested on both out-of-sample and out-of-time data using precision, recall, F1, ROC-AUC and PR-AUC, with a significance test against the strongest benchmark. It closes with business recommendations and a monitoring plan.

## Assignment 3: Topic Modelling of Bitcoin Tweets
Discovers the main themes in Bitcoin-related tweets and how they shift over time. The tweets are cleaned and explored (volume over time, word clouds, bigrams), then modelled with LDA and NMF for 4 to 8 topics. Topic quality is judged by coherence, diversity and how interpretable the topics are, and stability is checked with a second random seed. Each tweet is assigned a dominant topic, topic prevalence is tracked by hour, and the results are turned into evidence-based insights.

## Running the Notebooks
Open each notebook in Google Colab, load the data as instructed in the first cell, and run all cells from top to bottom.
