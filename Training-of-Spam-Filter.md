Spamassassin includes a Bayes filter that can be used after some training with spam mails and ham mails. More information can be found in the [official documentation](https://wiki.apache.org/spamassassin/BayesInSpamAssassin). We want to use a [sytem-wide Setup](https://wiki.apache.org/spamassassin/SiteWideBayesSetup) for all users.

After an initial training with 100 mails, this filter needs continuous training that should be done which we want to simplify with some scripts. Every user can create training folders `train_spam` and `train_ham` where he can put false-positive or false-negative mails. A script will collect all these mails and pass it to the spamassassin.

sa-lern [Documentation](https://spamassassin.apache.org/full/3.2.x/doc/sa-learn.html)

script:
* collect mails from folders train_spam and train_ham
* pass through sa-learn
* delete files
* put script into cronjob
* information for admin