This is a living document that will be updated as questions are asked and answered.

### How would I handle a multiclass dataset where the number of labels increases over time?

The `--csoaa_ldf` and `--wap_ldf` modes use label dependent features, which allow you to specify a dynamic set of labels on each example. 

### How can I see what model weights are assigned to my features?

See [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Feature-Hashing-and-Extraction)

### Where can I find examples of the most popular reductions in use?

See tutorials page [here](https://vowpalwabbit.org/docs/vowpal_wabbit/python/latest/index.html)

### What does MTR stand for and why is it the default update rule for many exploration algorithms?

MTR stands for Multi Task Regression and more information can be found in the [CB Bakeoff paper](https://arxiv.org/pdf/1802.04064.pdf).

The reason it is set as the default is that in an action dependent features settings, the update rule is usually more efficient relative to IPS/DR:
- In MTR, only the weights of the chosen action are updated (rather than updating all weights assuming 0 reward for non-chosen actions for IPS)
- In MTR, the propensity (i.e., the probability of the chosen action) is directly used in the regression cost formula as a weight rather than only be used in the estimator of loss (in the CB Bakeoff paper, compare eq. 6 for MTR versus eq. 5 where the estimator of the loss is in eq. 3 for IPS and in eq. 4 for DR).

### I have historical data without probabilities, how can I use contextual bandits?

This can't really work. CB is based on having the probabilities and if they are missing there are things that you can do but there is no guarantee that they will work. One option is to start implementing an A/B test where you randomize your campaigns. There is a relevant discussion [here](https://github.com/VowpalWabbit/vowpal_wabbit/issues/3910)