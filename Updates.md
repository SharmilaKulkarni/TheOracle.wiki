## Updates
### June 3rd 2018
- LSTM model was found to be overfitting the training data
- Hence, number of neurons for each layer was reduced and the number of epochs were also reduced
- Tested with hidden layer size of 12, 15, 18, 20, 30
- The results were found to be best in the case when the number of neurons were 15 with a loss of 0.64. 
- Other preprocessing techniques were also employed before feeding the Neural Network such as Stemming, Lemmatization and removal of Stopwords.
- Tokenization was used to convert the words to integers
***
### May 29th 2018
- Instead of the Neural network we implemented Recurrent Neural Network specifically Long Short Term Memory (LSTM) network.
- The data was fed to the network as raw sentences.
- The number of hidden layers for the LSTM was first taken as 50 and then 100.
- For when the number of layers was 50, we found that the training loss was 0.0709 but the actual score produced by Kaggle for the same was 0.87524.
***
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
