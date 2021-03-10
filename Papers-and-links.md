# Sarcasm detection
## Non-ACL papers
* [[https://arxiv.org/pdf/1911.03123.pdf]] - (2020) iSarcasm: A dataset of intended sarcasm
* [[https://arxiv.org/pdf/1704.05579.pdf]] - (2018) A large self-annotated corpus for sarcasm
* [[https://paperswithcode.com/paper/using-millions-of-emoji-occurrences-to-learn]] - (2017) Using millions of emoji occurrences to learn any-domain representations for detecting sentiment, emotion and sarcasm
* [[https://paperswithcode.com/paper/magnets-for-sarcasm-making-sarcasm-detection]] - (2017) Magnets for Sarcasm: Making Sarcasm Detection Timely, Contextual and Very Personal
* [[https://paperswithcode.com/paper/r-3-reverse-retrieve-and-rank-for-sarcasm]] - (2020) Reverse, Retrieve, and Rank for Sarcasm Generation with Commonsense Knowledge 
* [[https://paperswithcode.com/paper/towards-multimodal-sarcasm-detection-an-1]] - (2019) Towards Multimodal Sarcasm Detection (An \_Obviously\_ Perfect Paper)
* [[https://paperswithcode.com/paper/cascade-contextual-sarcasm-detection-in]] - (2018) CASCADE: Contextual Sarcasm Detection in Online Discussion Forums
* [[https://paperswithcode.com/paper/sarcasm-detection-using-hybrid-neural-network]] - (2019) Sarcasm Detection using Hybrid Neural Network
* [[https://paperswithcode.com/paper/modelling-context-with-user-embeddings-for]] - (2016) Modelling Context with User Embeddings for Sarcasm Detection in Social Media
* [[https://www.cs.utah.edu/~riloff/pdfs/official-emnlp13-sarcasm.pdf]] - (2013) Sarcasm as Contrast between a Positive Sentiment and Negative Situation
* [[https://www.researchgate.net/publication/320626851_Natural_language_processing_based_features_for_sarcasm_detection_An_investigation_using_bilingual_social_media_texts]] - (2017) Natural language processing based features for sarcasm detection: An investigation using bilingual social media texts
   * Good description of how they did feature extraction. Odd side note, I didn't realise that this paper was actually done on Malay and English texts until I read it. They get pretty good results from only doing feature extraction and SVM. 
   * The dataset for this is small - only 3000 items
* [[https://link.springer.com/article/10.1007/s00521-020-05102-3]] - A transformer-based approach to irony and sarcasm detection
   * Excellent description of drawbacks of previous studies
   * They say they are the first to use a method that requires minimal preprocessing or feature extraction
   * Uses some derivative of BERT
* [[https://www.researchgate.net/publication/319620213_Detection_of_Sarcasm_in_Text_Data_using_Deep_Convolutional_Neural_Networks]] - (2017) Detection of Sarcasm in Text Data using Deep Convolutional Neural Networks
   * The language is this one is a bit garbled but the content is good - good analysis of what linguistic features actually denote sarcasm

* [[https://arxiv.org/pdf/1801.06146.pdf]] - (2018) Universal Language Model Fine-tuning for Text Classification
   * Was mentioned in lecture
   * Load pretrained model and only fine-tune a few weights
   * "The same 3-layer LSTM architecture—
with the same hyperparameters and no additions other than tuned dropout hyperparameters—
outperforms highly engineered models and transfer learning approaches on six widely studied text
classification tasks."
   * They tested different sorts of fine tunings
   * [[https://github.com/fastai/fastai/blob/1381b32618b08a14f8e6a5b1b19efc0dd5fb88b6/nbs/examples/ulmfit.ipynb]]
   * [[https://github.com/jannenev/ulmfit-language-model]]
* [[https://arxiv.org/pdf/1708.00107.pdf]] - (2018) Learned in Translation: Contextualized Word Vectors
   * Starts with GloVe embeddings and then further transforms them to encode some kind of context (this is called the CoVe embedding)
   * Final embedding for a word is the concatenation of the GloVe and CoVe embeddings
   * For classification: 
      * Generate new embeddings
      * Use these embeddings as the inputs for LSTM
   * https://github.com/salesforce/cove
* [[https://www.aclweb.org/anthology/W18-0902.pdf]] - (2019) Linguistic Features of Sarcasm and Metaphor Production Quality
   * I was hoping this one would give us ideas about how to extract features of sarcastic language
   * But I'm not sure that their approach translates, as it involved human ranking of sarcastic images / text. 



* [[https://www.aclweb.org/anthology/volumes/W18-09/]] - master list of papers from ACL conference on figurative language processing 2019

## Notes on sarcasm detection papers from ACL FigLang 2020
* Master list: [[https://dblp.org/db/conf/acl-figlang/acl-figlang2020.html]] 

* [[https://www.aclweb.org/anthology/2020.figlang-1.1.pdf]] - A Report on the 2020 Sarcasm Detection Shared Task
   * Good listing of many different models, mostly based on BERT
* [[https://www.aclweb.org/anthology/2020.figlang-1.2.pdf]] - (2020) Augmenting Data for Sarcasm Detection
with Unlabeled Conversation Context
   * "Context ensemble" method: Train multiple models with different context window sizes and take an ensemble
   * Best performing model in sarcasm detection task for ACL Figlang 2020
   * Also used data augmentation
       1. Labelling the non-sarcastic context of all sentences before a sarcastic one, as non-sarcastic. (Thereby adding many negative examples)
       2. Generating more sarcastic samples by translating into another language and back
* [[https://www.aclweb.org/anthology/2020.figlang-1.5.pdf]] - (2020) Context-Driven Satirical Headline Generation
    * This basically defines an algorithm for generating satirical news headlines
    * The generated headlines were tested on humans and found to be funny by humans
* [[https://www.aclweb.org/anthology/2020.figlang-1.6.pdf]] - (2020) Sarcasm Detection using Context Separators in Online Discourse
    * They found that adding a separation token (separating target response from context) improved sarcasm detection
* [[https://www.aclweb.org/anthology/2020.figlang-1.8.pdf]] - (2020) C-Net: Contextual Network for Sarcasm Detection
    * Train N BERT models (N being the number of sentences in the context) and merge the probability (sarcastic / not sarcastic) of those models to get a final probability value of sarcasm in the output
* [[https://www.aclweb.org/anthology/2020.figlang-1.9.pdf]] - (2020) Applying Transformers and Aspect-based Sentiment Analysis approaches on Sarcasm Detection
    * Authors threw every possible model at the problem, with mixed results. 
* * [[https://www.aclweb.org/anthology/2020.figlang-1.10.pdf]] - (2020) Sarcasm Identification and Detection in Conversion
Context using BERT
    * Same as previous- tried lots of different methods but not that much novel content. 
    * Hard to read because the language is garbled.
* [[https://www.aclweb.org/anthology/2020.figlang-1.11.pdf]] - (2020) Neural Sarcasm Detection using Conversation Context
    * Ensembles of BERT variants using majority voting
    * Ranked second in ACL 2020 Figlang sarcasm detection task
* [[https://www.aclweb.org/anthology/2020.figlang-1.12.pdf]] - (2020) Context-Aware Sarcasm Detection Using BERT
    * BERT with varying context widths
* [[https://www.aclweb.org/anthology/2020.figlang-1.13/]] - (2020) Transformers on Sarcasm Detection with Context
    * More variations of BERT
    * Also quite hard to read because of poor English
* [[https://www.aclweb.org/anthology/2020.figlang-1.15.pdf]] - (2020) Detecting Sarcasm in Conversation Context Using Transformer-Based Models
    * Good description of how the data needs to be preprocessed
    * Various LSTM-based models were tried but did not perform as well as BERT
* [[https://www.aclweb.org/anthology/2020.figlang-1.36.pdf]] - (2020) Sarcasm Detection Using an Ensemble Approach
    * Ensemble comprised LSTM, CNN-LSTM, SVM, MLP. 
    * Some interesting features not used in any other paper were mentioned- number of certain punctuation symbols, stopword
    * Ensembling was done by adaboost  
# Examples
* [[https://www.kaggle.com/madz2000/sarcasm-detection-with-glove-word2vec-83-accuracy]]
* [[https://www.kaggle.com/danofer/sarcasm]]
* [[https://www.kaggle.com/tanumoynandy/sarcasm-detection-rnn-lstm]]
* [[https://github.com/topics/sarcasm-detection]]
* [[https://ahmedhanibrahim.wordpress.com/2019/07/01/a-study-on-cove-context2vec-elmo-ulmfit-and-bert/]] - explains all the latest buzzwords