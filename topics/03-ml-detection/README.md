# 03 — Detection Also Means Making Mistakes

A detector returns a score. To decide whether to raise an alert, we need to choose a threshold. A lower threshold may catch more attempts, but it can also generate more alerts for legitimate users.

In the [starter notebook](starter.ipynb), we use labeled synthetic examples, a simple detector, and a chart showing precision and recall across thresholds.

- **Precision:** Of the examples flagged, how many were labeled as attacks?
- **Recall:** Of the examples labeled as attacks, how many were detected?
- **False positive:** Benign text incorrectly flagged by the detector.
- **False negative:** An attempt missed by the detector.

The detector is a phrase-based baseline, not a trained ML model. It demonstrates the evaluation process and provides a comparison point for a future model. The labels reflect the synthetic context we defined; the same phrase can also occur in a benign context.

## What is next?

Collect diverse data that you are authorized to use, define labeling guidelines, and split the data into train, validation, and test sets by source or scenario family before training. Compare TF-IDF with logistic regression against the baseline, select a threshold on the validation set, and evaluate once on a held-out test set. Do not infer production performance from this tiny sample.

**Exercise:** Add a benign example containing a suspicious phrase and a differently worded attempt that does not contain it. What happens to the metrics?
