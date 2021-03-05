## Sarcasm detection datasets
* While there is a big self-annotated Reddit corpus, I doubt we will be able to use it because it comes from social media.
* https://www.kaggle.com/rmisra/news-headlines-dataset-for-sarcasm-detection has no user information so should be less triggering for the ethics board
  - We can also collect our own from Newsthump and BBC (for example)
* https://paperswithcode.com/dataset/isarcasm - this dataset was collected asking the authors explicitly to say whether it was sarcastic or not. It suggests that the authors knew their tweets would be used as data for NLP research, so not sure if this makes it ethically easier to get by
* https://metatext.io/datasets/self-annotated-reddit-corpus-(sarc) - TBD whether this can be used pending ethics review

## Fake reviews datasets
Our original possibility, Bing Liu's datasets, was flagged as a potential ethics issue by the lecturers.

We can:
1. See if we can mitigate this by anonymising the data somehow
2. Find another dataset
3. Find another project

Here are some possible alternative datasets:
1. https://www.kaggle.com/rtatman/deceptive-opinion-spam-corpus - this contains fake reviews that were generated from Mechanical Turk. 
2. http://shebuti.com/collective-opinion-spam-detection/ - I will get in touch with the person maintaining this and ask for it
   1. Someone already saved the dataset to https://drive.google.com/drive/folders/0B8JIKvhJUvRdfjBaaFB3TWQ1MEstQVpnb1ZDTUZkampJTUpQaEVZYVJmSUVZZS1xSkNJXzA
   2. https://medium.com/@zhiwei_zhang/yelp-review-classification-b2816d990429 is an example of something that uses this
3. https://github.com/aayush210789/Deception-Detection-on-Amazon-reviews-dataset - specifically, https://github.com/aayush210789/Deception-Detection-on-Amazon-reviews-dataset/blob/master/amazon_reviews.txt
   1. I have uploaded this at https://github.com/rekcahpassyla/nlp-project-2021/blob/main/datasets/amazon_reviews.txt and emailed the author to ask where it came from. 
   2. This dataset has no user details whatsover so hopefully it should be good, but I also don't know who tagged the items as real or fake.
   3. `__label1__` denotes fake and `__label2__` denotes real