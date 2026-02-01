The contextual bandit learning algorithms in VW consist of two broad classes. The first class consists of settings where the maximum number of actions is known ahead of time, and the semantics of these actions stay fixed across examples. A more advanced setting allows potentially changing semantics per example. In this latter setting, the actions are specified via features, different features associated with each action. We refer to this setting as the ADF setting for action dependent features.

See [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Conditional-Contextual-Bandit) for documentation on Conditional Contextual Bandit.

### Stationary set of actions with fixed semantics

When the number of actions is known ahead of time, suppose we have a file train.dat consisting of examples in the contextual bandit format discussed [here](https://github.com/JohnLangford/vowpal_wabbit/wiki/Logged-Contextual-Bandit-Example). Then we train VW on this data by invoking:

    ./vw -d train.dat --cb_explore 4 

Here `--cb_explore` indicates that we are training a contextual bandit algorithm, and its argument is the (fixed) maximum number of actions. Providing no further arguments uses defaults for the exploration strategy, which is epsilon-greedy (`epsilon = 0.05`). In general, we support a number of exploration algorithms defined below:

1. **Explore-first:** This simplest scheme takes in a parameter `tau`. On the first `tau` examples, we take each of the `k` actions with probability `1/k`. This data is then used to learn a good predictor, which is used to pick actions for the remaining examples. 

        Usage: ./vw -d train.dat --cb_explore 4 --first 2

2. **Epsilon-greedy:** This default exploration strategy trains a good policy online as it sees examples. At each example, the prediction of the current learned policy is taken with probability `1-epsilon`, and with the remaining `epsilon` probability an action is chosen uniformly at random. 

        Usage: ./vw -d train.dat --cb_explore 4 --epsilon 0.1

3. **Bagging Explorer:** This exploration rule is based on an ensemble approach. It takes in an argument `m` and trains `m` different policies. The policies differ by being trained on different random subsets of the data, with each example going to a subset of the `m` policies. The precise details of training are done using the bootstrap feature of VW described [here](https://github.com/JohnLangford/vowpal_wabbit/wiki/Zhen's-Presentation-Slides-on-enhancements-to-vw). The exploration algorithm picks the action from one of these policies uniformly at random. _This is a simple and effective approach that rules out obviously bad actions, while exploring amongst the plausibly good ones_ when the variation amongst the `m` policies is adequate. 

        Usage: ./vw -d train.dat --cb_explore 4 --bag 5

4. **Online Cover:** This is a theoretically optimal exploration algorithm based on this [paper](http://arxiv.org/abs/1402.0555). Like bagging, many different policies are trained, with the number specified as an argument `m`. Unlike bagging, the training of these policies is explicitly optimized to result in a diverse set of predictions, choosing all the actions which are not already learned to be bad in a given context. _This is the most sophisticated of the available options for contextual bandit learning_. 

        Usage: ./vw -d train.dat --cb_explore 4 --cover 3

### Changing action set or featurized actions

In many applications, the set of actions is richer in that it changes over time or we have rich information regarding each action. In either of these cases, it is a good idea to create features for every `(context, action)` pair rather than features associated only with context and shared across all actions. We call this setting ADF, and it builds on the `csoaa_ldf` learner that supports cost-sensitive classification with label-dependent features. An example dataset for this setting might look like:

    | a:1 b:0.5
    0:0.1:0.75 | a:0.5 b:1 c:2
     
    shared | s_1 s_2
    0:1.0:0.5 | a:1 b:1 c:1
    | a:0.5 b:2 c:1

Each example now spans multiple lines, with one line per action. For each action, we have the label information `(a,c,p)`, if known, as before. The action field `a` is ignored now since actions are identified by line numbers, and typically set to 0. The semantics of cost and probability are same as before. Each example is also allowed to specify the label information on precisely one action. A newline signals end of a multiline example. Additionally, we can specify contextual features which are shared across all actions in a line at the beginning of an example, which always has a tag `shared`, as in the second multiline example above. Since the shared line is not associated with any action, it should never contain the label information. 

The ADF learning mode is enabled by invoking VW as follows on the above file train_adf.dat:

    ./vw -d train_adf.dat --cb_explore_adf 

Note that unlike `--cb_explore`, we do not specify the number of actions in `--cb_explore_adf` as they are inferred from the number of lines in each example. We again have a number of choices for the exploration algorithms:

1. **Explore-first:** Same as before, it takes in a parameter `tau`. On the first `tau` examples, we take each of the actions with equal probability. This data is then used to learn a good predictor, which is used to pick actions for the remaining examples. 

        Usage: ./vw -d train_adf.dat --cb_explore_adf --first 2

2. **Epsilon-greedy:** _This is the default strategy again._ At each example, the prediction of the current learned policy is taken with probability `1-epsilon`, and with the remaining `epsilon` probability an action is chosen uniformly at random. 

        Usage: ./vw -d train_adf.dat --cb_explore_adf --epsilon 0.1

3. **Bagging Explorer:** Again same as before

        Usage: ./vw -d train_adf.dat --cb_explore_adf --bag 5

4. **Softmax Explorer:** This explorer converts predicted action scores into a probability distribution using the softmax (Boltzmann) function, providing smooth exploration that focuses on promising actions while still exploring alternatives.

    **How it works:**

    1. **Action Quality Prediction:** The underlying cost-sensitive regression learner (trained via online SGD) predicts an expected cost/score for each action given the context. Lower scores indicate better actions.

    2. **Softmax Transformation:** Scores are converted to probabilities using:
       ```
       P(action_a) = exp(-λ × score_a) / Σ exp(-λ × score_i)
       ```
       The negative sign converts costs (lower=better) to preferences (higher=better).

    3. **Minimum Exploration:** If `--epsilon` is specified, each action is guaranteed at least `ε/num_actions` probability.

    **Lambda parameter (`--lambda`, default=1.0):**
    - `λ = 0`: Uniform random exploration (all actions equally likely)
    - `λ → ∞`: Greedy exploitation (always pick lowest-cost action)
    - Higher λ means more exploitation, lower λ means more exploration

    _This provides a smooth knob for controlled exploration based on the confidence in predicted action quality._

        Usage: ./vw -d train_adf.dat --cb_explore_adf --softmax --lambda 10

        # With minimum exploration guarantee:
        Usage: ./vw -d train_adf.dat --cb_explore_adf --softmax --lambda 5 --epsilon 0.1

5. **RND Explorer**:  Inspired by [Random Network Distillation](https://arxiv.org/abs/1810.12894), this explorer constructs an auxiliary prediction problem whose expected target value is zero and uses the prediction magnitude to construct a confidence interval.  In the contextual bandit case this is equivalent to a randomized approximation to the [LinUCB bound](https://dl.acm.org/doi/pdf/10.1145/1772690.1772758).  Simulation on hundreds of datasets suggests mixing in a small amount of uniform exploration (via `--epsilon`) stabilizes the technique.  Hyperparameters are the number of RND predictors, `--rnd_alpha` (increase for more exploration on a repeated example) and `--rnd_invlambda` (increase for more exploration on examples with new features/actions).

        Usage: ./vw -d train_adf.dat --cb_explore_adf --rnd 3 --epsilon 0.025

### Cost estimation methods (`--cb_type`)

Independently of the exploration strategy, the `--cb_type` option controls how counterfactual rewards are estimated from logged bandit data. This applies to both `--cb_explore` and `--cb_explore_adf`.

| Option | Method | Description |
|--------|--------|-------------|
| `ips` | Inverse Propensity Scoring | Reweights observed rewards by 1/(logging probability). Unbiased but high variance, especially when the logging policy assigns low probability to the chosen action. |
| `dm` | Direct Method | Fits a regression model to predict rewards directly for each action. Lower variance than IPS but can be biased if the reward model is misspecified. |
| `dr` | Doubly Robust | Combines IPS and DM: uses the DM estimate as a control variate for IPS. If either the propensity scores or the reward model is correct, the estimate is consistent. Generally a good middle ground. |
| `mtr` | Multi-Task Regression | Decomposes the problem into per-action regression tasks, training each only on examples where that action was chosen. **Default and generally recommended.** |
| `sm` | Supervised Method | Uses the logged reward as a direct supervised label. |

The default is `mtr`. Example usage:

    ./vw -d train.dat --cb_explore_adf --cb_type dr --epsilon 0.1

Not all reductions support all options: `--cb_explore_adf --cover` supports only `ips`, `dr`, and `mtr`; the `regcb` and `squarecb` reductions only support `mtr`.

For more details, see [Dudik et al., "Doubly Robust Policy Evaluation and Optimization"](https://arxiv.org/abs/1503.02834) and [Agarwal et al., "Making Contextual Decisions with Low Technical Debt"](https://arxiv.org/abs/1606.03966).