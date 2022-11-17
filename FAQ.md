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