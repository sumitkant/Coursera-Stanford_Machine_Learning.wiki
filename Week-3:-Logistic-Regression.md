# Classification and Representation
## Classification
Examples of two class classification problems. the `y` value is either `0` or `1`, where `0` generally refers to _Negative Class_ while `1` to _Postitive Class_.
* Emails: Spam/Not Spam?
* Tumor: malignant/benign?
 
### How do we develop a classification algorithm?
To attempt classification, one method is to use linear regression and map all predictions greater than 0.5 as a 1 and all less than 0.5 as a 0. However, this method doesn't work well because classification is not actually a linear function.

The classification problem is just like the regression problem, except that the values y we now want to predict take on only a small number of discrete values. For now, we will focus on the **binary classification problem** in which `y` can take on only two values, `0 and 1`. (Most of what we say here will also generalize to the multiple-class case.) For instance, if we are trying to build a spam classifier for email, then `x(i)` may be some features of a piece of email, and `y `may be `1` if it is a piece of spam mail, and `0` otherwise. Hence, `y∈{0,1}`. 0 is also called the negative class, and 1 the positive class, and they are sometimes also denoted by the symbols `“-”` and `“+.”` Given **`x(i)`**, the corresponding y(i) is also called the label for the training example.