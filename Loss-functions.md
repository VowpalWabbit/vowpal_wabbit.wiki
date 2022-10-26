Given a prediction \(p\) and a label \(y\), a loss function ![loss function](http://i.imgur.com/0Vt5OC3.png "\ell(p,y)") measures the discrepancy between the algorithm's prediction and the desired output. VW currently supports the following loss functions, with squared loss being the default:

|Loss|Function|Minimizer|Example usage|
|----|--------|---------|-------------|
|Squared|<img src="https://render.githubusercontent.com/render/math?math=(p - y)^2" alt="\ell(p,y)=(p-y)^2">|Expectation (mean)|Regression<br>_Expected return on stock_|
|Quantile| <img src="https://i.imgur.com/FegbsRT.png" alt="\ell(p,y)=\tau(y-p)\mathbb{I}_{y \ge p} +(1-\tau)(p-y)\mathbb{I}_{y \le p}" height="16"> |Median|Regression<br>_What is a typical price for a house?_|
|Logistic|![logistic loss function](http://i.imgur.com/E7WAZzw.png "\ell(p,y)=\log(1+\exp(-yp))")|Probability|Classification<br>_Probability of click on ad_|
|Hinge|![hinge loss function](http://i.imgur.com/Q7SU0Bu.png "\ell(p,y)=\max(0,1-yp)")|0-1 approximation|Classification<br>_Is the digit a 7?_|
|Poisson| |Counts [(Log Mean)](https://github.com/JohnLangford/vowpal_wabbit/blob/master/python/examples/poisson_regression.ipynb)|Regression<br>_Number of call events to call center_|
|Classic|Squared loss without<br> [importance weight aware updates](http://arxiv.org/abs/1011.1576)|Expectation (mean)|Regression<br>_squared loss often performs better than classic_|
|Expectile| <img src="https://i.imgur.com/nUx7Vvq.png" alt="\ell(p,y)=(q\mathbb{I}_{y \lt p}+(1-q)\mathbb{I}_{y \ge p})(p-y)^2" height="18"> |Expectile(q)|Regression<br>[Asymmetric squared loss for risk-averse CB](https://arxiv.org/abs/2210.13573) |

To select a loss function in VW see the [[Command line arguments]] guide.  The Logistic and Hinge loss are for binary classification only, and thus all samples must have class "-1" or "1". More information on loss function semantics in these [slides](http://cilvr.cs.nyu.edu/diglib/lsml/lecture01-online-linear.pdf) (pdf) from an online learning course.

The Python wrapper overrides the default squared loss with logistic loss when using VWClassifier.

## Which loss function should I use?

* If the problem is a **binary classification** (i.e. labels are -1 and +1) your choices should be Logistic or Hinge loss (although Squared loss may work as well). If you want VW to report the 0-1 loss instead of the logistic/hinge loss, add `--binary`.
**Example:** spam vs non-spam, odds of click vs no-click.
* For **binary classification** where you need to know the posterior probabilities, use `--loss_function logistic --link logistic`.
* If the problem is a **regression problem**, meaning the target label you're trying to predict is a real value:
  *  use Squared, Quantile, or Expectile loss. 
      * Logistic loss can also work with real valued labels in the range [0,1] (via (1-y){loss for -1} + y{loss for 1})
  * **Example target labels:** revenue, height, weight.
  * If you're trying to minimize the mean error, use squared-loss. See: http://en.wikipedia.org/wiki/Least_squares .
  * If OTOH you're trying to predict rank/order and you don't mind the mean error to increase as long as you get the relative order correct, you need to minimize the error vs the median (or any other quantile), in this case, you should use quantile-loss.
See: http://en.wikipedia.org/wiki/Quantile_regression
  * If you are risk-averse (underestimation is less costly than overestimation), you should use Expectile Loss.  See https://arxiv.org/abs/2210.13573

## How to write my own loss function?

`loss_functions.h` provides the interface for implementing custom loss functions. See `classic_squaredloss` in `loss_functions.cc` for an example implementation of the classic squared loss function. The methods, especially `getLoss()` and `getUpdate()`, are used for gradient descent in `gd.cc`. To enable the use of your loss function from command line, you also need to add an additional loss function type in `parse_args.cc`.

Note that there are two versions of the methods for computing the weight update, `getUpdate()` and `getUnsafeUpdate()`. Their differences are explained in the [importance weight aware updates](http://arxiv.org/abs/1011.1576) paper. The paper observes that for dealing with importance weights, the standard approach of multiplying the gradient can be problematic, and a better approach is to focus on the cumulative effect of importance weights and compute a line integral of many infinitely small updates. Derived from Theorem 1, Table 1 in the paper presents closed-form updates for common loss functions, which are already implemented in the code.