## Possible angles
- Transfer learning angle: 
   - Train on one corpus and see if we can detect sarcasm better on another corpus. Eg train on Onion vs Huffpost, see if we can detect sarcastic tweets (Is this domain adaptation?)
   - https://arxiv.org/pdf/1801.06146.pdf - Apply ULMfit to this task
- Sentiment analysis angle: Sarcasm is often the juxtaposition of positive and negative sentiment in the same sentence. "So thrilled, just got my positive Covid test result"
   - Could we use pretrained sentiment detector models somehow? 
- Data augmentation angle:
   - https://www.aclweb.org/anthology/2020.figlang-1.2.pdf had a novel data augmentation technique. Can we use this on other models? 