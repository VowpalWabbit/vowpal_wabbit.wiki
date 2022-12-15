This is a living document that will be updated as questions are asked and answered.

### How would I handle a multiclass dataset where the number of labels increases over time?

The `--csoaa_ldf` and `--wap_ldf` modes use label dependent features, which allow you to specify a dynamic set of labels on each example. 

### How can I see what model weights are assigned to my features?

See [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Feature-Hashing-and-Extraction)

### Where can I find examples of the most popular reductions in use?

See tutorials page [here](https://vowpalwabbit.org/docs/vowpal_wabbit/python/latest/index.html)

### What does MTR stand for and why is it the default update rule for many exploration algorithms?

MTR stands for Multi Task Regression and more information can be found about it in [this paper](https://arxiv.org/pdf/1802.04064.pdf).

The reason it is set as the default is that in an action dependent features settings, the update rule is more efficient since only the chosen action updates. The other is that relative to IPS/DR, it's somewhat more efficient due to being a lower variance update. The key thing which MTR does is push the importance weight coming from the inverse probability down to the update rule where it can be dealt with more directly.

### I have historical data without probabilities, how can I use contextual bandits?

This can't really work. CB is based on having the probabilities and if they are missing there are things that you can do but there is no guarantee that they will work. One option is to start implementing an A/B test where you randomize your campaigns. There is a relevant discussion [here](https://github.com/VowpalWabbit/vowpal_wabbit/issues/3910)