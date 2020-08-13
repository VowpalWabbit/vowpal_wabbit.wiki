# Overview
[SquareCB](https://arxiv.org/abs/2002.04926) is a new algorithm for efficient contextual bandit exploration which works by reducing contextual bandits to regression. It is the first reduction of this type that provably has optimal performance for contextual bandits, and has comparable runtime to other basic exploration algorithms such as epsilon-greedy. Empirically, we have found that it has competitive performance on the large-scale evaluation setup from the [bake-off paper](https://arxiv.org/abs/1802.04064).

### How it works

### When to Use

* 

### Things to be aware of

As with all contextual bandit algorithms based on regression (e.g., [LinUCB](http://proceedings.mlr.press/v15/chu11a/chu11a.pdf) or [RegCB](http://proceedings.mlr.press/v80/foster18a/foster18a.pdf)), SquareCB will only perform well if the regression model used by the base learner is flexible enough to model the rewards/losses in the contextual bandit problem. If performance is lacking, adding more features or switching to a more powerful base learner (e.g., turning on boosting or bootstrapping) may help.

The `--elim` option generally leads to better contextual bandit performance, but---because this option eliminates actions more aggressively---the resulting logged data may be less useful for [counterfactual evaluation/offline policy optimization](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Logged-Contextual-Bandit-Example).

# Example Usage in VW

## Stationary action set with fixed semantics

When the number of actions is known ahead of time, suppose we have a file train.dat consisting of examples in the contextual bandit format discussed [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Logged-Contextual-Bandit-Example). Then we train VW on this data by invoking:

`vw -d [data_file] --cbify [n actions] --cb_explore_adf --cb_type mtr --squarecb`

### Basic invocation

`vw -d [data_file] --cbify [n actions] --cb_explore_adf --cb_type mtr --squarecb --gamma_scale 1000`

`vw -d [data_file] --cbify [n actions] --cb_explore_adf --cb_type mtr --squarecb --elim ----gamma_scale 10`

### Options

## Changing action set
For contextual bandit problems with changing action sets in the multiline format described [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Contextual-Bandit-algorithms), the invocation and options are the same as above, but with the `--cbify` argument removed.

`vw -d [data_file] --cb_explore_adf --cb_type mtr --squarecb --gamma_scale 1000`

`vw -d [data_file] --cb_explore_adf --cb_type mtr --squarecb --elim ----gamma_scale 10`