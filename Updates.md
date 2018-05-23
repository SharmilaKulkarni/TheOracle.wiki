## Updates
### May 22nd 2018
- We pre-processed the data to treat all characters whether lowercase or uppercase as the same character.
- We removed punctuation from the sentences such as ,.!'"
- We validated the data by splitting the training set into 80% training and 20% validation.
- We fed this data to a basic neural network and submitted the same to Kaggle.
- The results we got are as follows: 
1. Kaggle error 0.38374
2. Kaggle rank 492

- Using the entire training set to train the model we got an error of 0.36969 an Kaggle rank 452
 
***
### May 13th 2018
***

We decided to implement a simple model with bare minimum features in order to get a high level view of the training dataset. We used a linear regression model of the frequency of the various words found in the dataset. We performed cross validation to check the accuracy of the model. 

These are the results we obtained from the experiment.
***
- Implemented a simple model in R based on the frequency of the words
- Accuracy of the model was only 11.345% with no other feature selected but the frequency of words was selected
- The dataset is not big and just has 20,000 entries. This training set was split into 90% training and 10% training and validation set. Hence we could not get very high accuracy. 
- Another point to consider when taking the frequency of the words alone as the main features for classification, is that the smaller common words such as 'a', 'the', 'and' do not add any way to the features but add noise to the classification

- Getting familiar with TensorFlow and other tools required for the project
- Cleaning of the training data for starting the feature extraction process
- Installation of the libraries required for the data processing that has to be done

- Planning to implement two models for the purpose of prediction:
1. Recursive Neural Network with the sequence of the words being kept in mind
2. Pure Neural Network with the entire sentence fed into the network
***
