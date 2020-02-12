# Project Wiki

**Basic Task Flow **(create sub-pages as needed):

_Data Cleaning and Prep_
     *If needed, discuss how to deal with missing values
     *Split training/test data

_Exploratory Data Analysis_
     *Univariate statistics
     *Histograms
     *Look for covariance/interaction between numerical variables (ratings vs. helpful stats)
     *Summaries/analysis of features (e.g., most common words, most common products, most prolific reviewers, etc.)

_Determine Lexicon_
     *Pick an existing one?
     *Build our own?

_Determine Classification Approach_
     *Single classifier?  If so, which?
     *ID likely classifiers to try 
     *Ensemble approach? 
     ***Key Question** Since our motivation is to identify mis-rated reviews, how do we determine good/bad reviews for classification purposes? Treat it as an unsupervised task and go with the words/word combo valences?  Use the original number rating anyway since those reviews may end up as misclassified anyway?  Something else?  