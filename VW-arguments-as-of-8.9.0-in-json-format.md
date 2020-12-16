```json
{
  "OjaNewton": [
    [
      "OjaNewton options",
      [
        {
          "_name": "OjaNewton",
          "_help_str": "Online Newton with Oja's Sketch",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "sketch_size",
          "_help_str": "size of sketch",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 10,
          "_value_supplied": false,
          "_default_value": 10,
          "_default_value_supplied": true
        },
        {
          "_name": "epoch_size",
          "_help_str": "size of epoch",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "alpha",
          "_help_str": "mutiplicative constant for indentiy",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "alpha_inverse",
          "_help_str": "one over alpha, similar to learning rate",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "learning_rate_cnt",
          "_help_str": "constant for the learning rate 1/t",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 2.0,
          "_value_supplied": false,
          "_default_value": 2.0,
          "_default_value_supplied": true
        },
        {
          "_name": "normalize",
          "_help_str": "normalize the features or not",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "random_init",
          "_help_str": "randomize initialization of Oja or not",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "active": [
    [
      "Active Learning",
      [
        {
          "_name": "active",
          "_help_str": "enable active learning",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "simulation",
          "_help_str": "active learning simulation mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "mellowness",
          "_help_str": "active learning mellowness parameter c_0. Default 8",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 8.0,
          "_value_supplied": false,
          "_default_value": 8.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "active_cover": [
    [
      "Active Learning with Cover",
      [
        {
          "_name": "active_cover",
          "_help_str": "enable active learning with cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "mellowness",
          "_help_str": "active learning mellowness parameter c_0. Default 8.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 8.0,
          "_value_supplied": false,
          "_default_value": 8.0,
          "_default_value_supplied": true
        },
        {
          "_name": "alpha",
          "_help_str": "active learning variance upper bound parameter alpha. Default 1.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "beta_scale",
          "_help_str": "active learning variance upper bound parameter beta_scale. Default std::sqrt(10).",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 3.1622776985168457,
          "_value_supplied": false,
          "_default_value": 3.1622776985168457,
          "_default_value_supplied": true
        },
        {
          "_name": "cover",
          "_help_str": "cover size. Default 12.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 12,
          "_value_supplied": false,
          "_default_value": 12,
          "_default_value_supplied": true
        },
        {
          "_name": "oracular",
          "_help_str": "Use Oracular-CAL style query or not. Default false.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "audit_regressor": [
    [
      "Audit Regressor",
      [
        {
          "_name": "audit_regressor",
          "_help_str": "stores feature names and their regressor values. Same dataset must be used for both regressor training and this mode.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "autolink": [
    [
      "Autolink",
      [
        {
          "_name": "autolink",
          "_help_str": "create link function with polynomial d",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "baseline": [
    [
      "Baseline options",
      [
        {
          "_name": "baseline",
          "_help_str": "Learn an additive baseline (from constant features) and a residual separately in regression.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "lr_multiplier",
          "_help_str": "learning rate multiplier for baseline model",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "global_only",
          "_help_str": "use separate example with only global constant for baseline predictions",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "check_enabled",
          "_help_str": "only use baseline when the example contains enabled flag",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "bfgs": [
    [
      "LBFGS and Conjugate Gradient options",
      [
        {
          "_name": "conjugate_gradient",
          "_help_str": "use conjugate gradient based optimization",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "LBFGS and Conjugate Gradient options",
      [
        {
          "_name": "bfgs",
          "_help_str": "use conjugate gradient based optimization",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "hessian_on",
          "_help_str": "use second derivative in line search",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "mem",
          "_help_str": "memory in bfgs",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 15,
          "_value_supplied": false,
          "_default_value": 15,
          "_default_value_supplied": true
        },
        {
          "_name": "termination",
          "_help_str": "Termination threshold",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0010000000474974513,
          "_value_supplied": false,
          "_default_value": 0.0010000000474974513,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "binary": [
    [
      "Binary loss",
      [
        {
          "_name": "binary",
          "_help_str": "report loss as binary classification on -1,1",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "boosting": [
    [
      "Boosting",
      [
        {
          "_name": "boosting",
          "_help_str": "Online boosting with <N> weak learners",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "gamma",
          "_help_str": "weak learner's edge (=0.1), used only by online BBM",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "alg",
          "_help_str": "specify the boosting algorithm: BBM (default), logistic (AdaBoost.OL.W), adaptive (AdaBoost.OL)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "BBM",
          "_value_supplied": false,
          "_default_value": "BBM",
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "bootstrap": [
    [
      "Bootstrap",
      [
        {
          "_name": "bootstrap",
          "_help_str": "k-way bootstrap by online importance resampling",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "bs_type",
          "_help_str": "prediction type {mean,vote}",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cats": [
    [
      "Continuous action tree with smoothing",
      [
        {
          "_name": "cats",
          "_help_str": "Continuous action tree with smoothing",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "cats_pdf",
          "_help_str": "Continuous action tree with smoothing (pdf)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cats_pdf": [
    [
      "Continuous action tree with smoothing",
      [
        {
          "_name": "cats_pdf",
          "_help_str": "Continuous action tree with smoothing (pdf)",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "pmf_to_pdf",
          "_help_str": "Convert pmf to pdf",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "cats_tree",
          "_help_str": "Continuous action tree",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cats_tree": [
    [
      "CATS Tree Options",
      [
        {
          "_name": "cats_tree",
          "_help_str": "CATS Tree with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "bandwidth",
          "_help_str": "bandwidth for continuous actions in terms of #actions",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "link",
          "_help_str": "Specify the link function: identity, logistic, glf1 or poisson",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb": [
    [
      "Contextual Bandit Options",
      [
        {
          "_name": "cb",
          "_help_str": "Use contextual bandit learning with <k> costs",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "cb_type",
          "_help_str": "contextual bandit method to use in {ips,dm,dr}",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "eval",
          "_help_str": "Evaluate a policy rather than optimizing.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_adf": [
    [
      "Contextual Bandit with Action Dependent Features",
      [
        {
          "_name": "cb_adf",
          "_help_str": "Do Contextual Bandit learning with multiline action dependent features.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "rank_all",
          "_help_str": "Return actions sorted by score order",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "no_predict",
          "_help_str": "Do not do a prediction when training",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "clip_p",
          "_help_str": "Clipping probability in importance weight. Default: 0.f (no clipping).",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_type",
          "_help_str": "contextual bandit method to use in {ips, dm, dr, mtr, sm}. Default: mtr",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_dro": [
    [
      "CB Distributionally Robust Optimization",
      [
        {
          "_name": "cb_dro",
          "_help_str": "Use DRO for cb learning",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cb_dro_alpha",
          "_help_str": "Confidence level for cb dro",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.05,
          "_value_supplied": false,
          "_default_value": 0.05,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_dro_tau",
          "_help_str": "Time constant for count decay for cb dro",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.999,
          "_value_supplied": false,
          "_default_value": 0.999,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_dro_wmax",
          "_help_str": "maximum importance weight for cb_dro",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": Infinity,
          "_value_supplied": false,
          "_default_value": Infinity,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore": [
    [
      "Contextual Bandit Exploration",
      [
        {
          "_name": "cb_explore",
          "_help_str": "Online explore-exploit for a <k> action contextual bandit problem",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "first",
          "_help_str": "tau-first exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.05000000074505806,
          "_value_supplied": false,
          "_default_value": 0.05000000074505806,
          "_default_value_supplied": true
        },
        {
          "_name": "bag",
          "_help_str": "bagging-based exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "cover",
          "_help_str": "Online cover based exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "nounif",
          "_help_str": "do not explore uniformly on zero-probability actions in cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "psi",
          "_help_str": "disagreement parameter for cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore_adf_bag": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "bag",
          "_help_str": "bagging-based exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "greedify",
          "_help_str": "always update first policy once in bagging",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "first_only",
          "_help_str": "Only explore the first action in a tie-breaking event",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_explore_adf_cover": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cover",
          "_help_str": "Online cover based exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "psi",
          "_help_str": "disagreement parameter for cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "nounif",
          "_help_str": "do not explore uniformly on zero-probability actions in cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "first_only",
          "_help_str": "Only explore the first action in a tie-breaking event",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cb_type",
          "_help_str": "contextual bandit method to use in {ips,dr,mtr}. Default: mtr",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.05000000074505806,
          "_value_supplied": false,
          "_default_value": 0.05000000074505806,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore_adf_first": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "first",
          "_help_str": "tau-first exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_explore_adf_greedy": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "first_only",
          "_help_str": "Only explore the first action in a tie-breaking event",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_explore_adf_regcb": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "regcb",
          "_help_str": "RegCB-elim exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "regcbopt",
          "_help_str": "RegCB optimistic exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "mellowness",
          "_help_str": "RegCB mellowness parameter c_0. Default 0.1",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_min_cost",
          "_help_str": "lower bound on cost",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_max_cost",
          "_help_str": "upper bound on cost",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "first_only",
          "_help_str": "Only explore the first action in a tie-breaking event",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cb_type",
          "_help_str": "contextual bandit method to use in {ips,dr,mtr}. Default: mtr",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_explore_adf_rnd": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "minimum exploration probability",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "rnd",
          "_help_str": "rnd based exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "rnd_alpha",
          "_help_str": "ci width for rnd (bigger => more exploration on repeating features)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "rnd_invlambda",
          "_help_str": "covariance regularization strength rnd (bigger => more exploration on new features)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore_adf_softmax": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "softmax",
          "_help_str": "softmax exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "lambda",
          "_help_str": "parameter for softmax",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore_adf_squarecb": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "squarecb",
          "_help_str": "SquareCB exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "gamma_scale",
          "_help_str": "Sets SquareCB greediness parameter to gamma=[gamma_scale]*[num examples]^1/2",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 10.0,
          "_value_supplied": false,
          "_default_value": 10.0,
          "_default_value_supplied": true
        },
        {
          "_name": "gamma_exponent",
          "_help_str": "Exponent on [num examples] in SquareCB greediness parameter gamma.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "elim",
          "_help_str": "Only perform SquareCB exploration over plausible actions (computed via RegCB strategy)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "mellowness",
          "_help_str": "Mellowness parameter c_0 for computing plausible action set. Only used with --elim",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0010000000474974513,
          "_value_supplied": false,
          "_default_value": 0.0010000000474974513,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_min_cost",
          "_help_str": "Lower bound on cost. Only used with --elim",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_max_cost",
          "_help_str": "Upper bound on cost. Only used with --elim",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_type",
          "_help_str": "contextual bandit method to use in {ips,dr,mtr}. Default: mtr",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_explore_adf_synthcover": [
    [
      "Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "cb_explore_adf",
          "_help_str": "Online explore-exploit for a contextual bandit problem with multiline action dependent features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "synthcover",
          "_help_str": "use synthetic cover exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "synthcoverpsi",
          "_help_str": "exploration reward bonus",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "synthcoversize",
          "_help_str": "number of policies in cover",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 100,
          "_value_supplied": false,
          "_default_value": 100,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cb_explore_pdf": [
    [
      "Continuous actions",
      [
        {
          "_name": "cb_explore_pdf",
          "_help_str": "Sample a pdf and pick a continuous valued action",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.05000000074505806,
          "_value_supplied": false,
          "_default_value": 0.05000000074505806,
          "_default_value_supplied": true
        },
        {
          "_name": "min_value",
          "_help_str": "min value for continuous range",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "max_value",
          "_help_str": "max value for continuous range",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "first_only",
          "_help_str": "Use user provided first action or user provided pdf or uniform random",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cb_sample": [
    [
      "CB Sample",
      [
        {
          "_name": "cb_sample",
          "_help_str": "Sample from CB pdf and swap top action.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cbify": [
    [
      "Make Multiclass into Contextual Bandit",
      [
        {
          "_name": "cbify",
          "_help_str": "Convert multiclass on <k> classes into a contextual bandit problem",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "cbify_cs",
          "_help_str": "Consume cost-sensitive classification examples instead of multiclass",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cbify_reg",
          "_help_str": "Consume regression examples instead of multiclass and cost sensitive",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cats",
          "_help_str": "Continuous action tree with smoothing",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "cb_discrete",
          "_help_str": "Discretizes continuous space and adds cb_explore as option",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "min_value",
          "_help_str": "Minimum continuous value",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "max_value",
          "_help_str": "Maximum continuous value",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "loss_option",
          "_help_str": "loss options for regression - 0:squared, 1:absolute, 2:0/1",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "loss_report",
          "_help_str": "loss report option - 0:normalized, 1:denormalized",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "loss_01_ratio",
          "_help_str": "ratio of zero loss for 0/1 loss",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "loss0",
          "_help_str": "loss for correct label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "loss1",
          "_help_str": "loss for incorrect label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "cbify_ldf": [
    [
      "Make csoaa_ldf into Contextual Bandit",
      [
        {
          "_name": "cbify_ldf",
          "_help_str": "Convert csoaa_ldf into a contextual bandit problem",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "loss0",
          "_help_str": "loss for correct label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "loss1",
          "_help_str": "loss for incorrect label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "ccb_explore_adf": [
    [
      "EXPERIMENTAL: Conditional Contextual Bandit Exploration with Action Dependent Features",
      [
        {
          "_name": "ccb_explore_adf",
          "_help_str": "EXPERIMENTAL: Do Conditional Contextual Bandit learning with multiline action dependent features.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "all_slots_loss",
          "_help_str": "Report average loss from all slots",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "classweight": [
    [
      "importance weight classes",
      [
        {
          "_name": "classweight",
          "_help_str": "importance weight multiplier for class",
          "_short_name": "",
          "_keep": false,
          "_necessary": true,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "confidence": [
    [
      "Confidence",
      [
        {
          "_name": "confidence",
          "_help_str": "Get confidence for binary predictions",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "confidence_after_training",
          "_help_str": "Confidence after training",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "cs_active": [
    [
      "Cost-sensitive Active Learning",
      [
        {
          "_name": "cs_active",
          "_help_str": "Cost-sensitive active learning with <k> costs",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "simulation",
          "_help_str": "cost-sensitive active learning simulation mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "baseline",
          "_help_str": "cost-sensitive active learning baseline",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "domination",
          "_help_str": "cost-sensitive active learning use domination. Default 1",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "mellowness",
          "_help_str": "mellowness parameter c_0. Default 0.1.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "range_c",
          "_help_str": "parameter controlling the threshold for per-label cost uncertainty. Default 0.5.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "max_labels",
          "_help_str": "maximum number of label queries.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 18446744073709551615,
          "_value_supplied": false,
          "_default_value": 18446744073709551615,
          "_default_value_supplied": true
        },
        {
          "_name": "min_labels",
          "_help_str": "minimum number of label queries.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 18446744073709551615,
          "_value_supplied": false,
          "_default_value": 18446744073709551615,
          "_default_value_supplied": true
        },
        {
          "_name": "cost_max",
          "_help_str": "cost upper bound. Default 1.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "cost_min",
          "_help_str": "cost lower bound. Default 0.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "csa_debug",
          "_help_str": "print debug stuff for cs_active",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "csoaa": [
    [
      "Cost Sensitive One Against All",
      [
        {
          "_name": "csoaa",
          "_help_str": "One-against-all multiclass with <k> costs",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "csoaa_ldf": [
    [
      "Cost Sensitive One Against All with Label Dependent Features",
      [
        {
          "_name": "csoaa_ldf",
          "_help_str": "Use one-against-all multiclass learning with label dependent features.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "ldf_override",
          "_help_str": "Override singleline or multiline from csoaa_ldf or wap_ldf, eg if stored in file",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "csoaa_rank",
          "_help_str": "Return actions sorted by score order",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "probabilities",
          "_help_str": "predict probabilites of all classes",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Cost Sensitive One Against All with Label Dependent Features",
      [
        {
          "_name": "wap_ldf",
          "_help_str": "Use weighted all-pairs multiclass learning with label dependent features.  Specify singleline or multiline.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "ect": [
    [
      "Error Correcting Tournament Options",
      [
        {
          "_name": "ect",
          "_help_str": "Error correcting tournament with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "error",
          "_help_str": "errors allowed by ECT",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "link",
          "_help_str": "Specify the link function: identity, logistic, glf1 or poisson",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "identity",
          "_value_supplied": false,
          "_default_value": "identity",
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "explore_eval": [
    [
      "Explore evaluation",
      [
        {
          "_name": "explore_eval",
          "_help_str": "Evaluate explore_eval adf policies",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "multiplier",
          "_help_str": "Multiplier used to make all rejection sample probabilities <= 1",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "ftrl": [
    [
      "Follow the Regularized Leader",
      [
        {
          "_name": "ftrl",
          "_help_str": "FTRL: Follow the Proximal Regularized Leader",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "coin",
          "_help_str": "Coin betting optimizer",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "pistol",
          "_help_str": "PiSTOL: Parameter-free STOchastic Learning",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "ftrl_alpha",
          "_help_str": "Learning rate for FTRL optimization",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "ftrl_beta",
          "_help_str": "Learning rate for FTRL optimization",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "gd": [
    [
      "Gradient Descent options",
      [
        {
          "_name": "sgd",
          "_help_str": "use regular stochastic gradient descent update.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "adaptive",
          "_help_str": "use adaptive, individual learning rates.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "adax",
          "_help_str": "use adaptive learning rates with x^2 instead of g^2x^2",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "invariant",
          "_help_str": "use safe/importance aware updates.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "normalized",
          "_help_str": "use per feature normalized updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "sparse_l2",
          "_help_str": "use per feature normalized updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "l1_state",
          "_help_str": "use per feature normalized updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "l2_state",
          "_help_str": "use per feature normalized updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "general": [
    [
      "VW options",
      [
        {
          "_name": "ring_size",
          "_help_str": "size of example ring",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 256,
          "_value_supplied": false,
          "_default_value": 256,
          "_default_value_supplied": true
        },
        {
          "_name": "strict_parse",
          "_help_str": "throw on malformed examples",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Update options",
      [
        {
          "_name": "learning_rate",
          "_help_str": "Set learning rate",
          "_short_name": "l",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "power_t",
          "_help_str": "t power value",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "decay_learning_rate",
          "_help_str": "Set Decay factor for learning_rate between passes",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "initial_t",
          "_help_str": "initial t value",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "feature_mask",
          "_help_str": "Use existing regressor to determine which parameters may be updated.  If no initial_regressor given, also used for initial weights.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Weight options",
      [
        {
          "_name": "initial_regressor",
          "_help_str": "Initial regressor(s)",
          "_short_name": "i",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "initial_weight",
          "_help_str": "Set all weights to an initial value of arg.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "random_weights",
          "_help_str": "make initial weights random",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "normal_weights",
          "_help_str": "make initial weights normal",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "truncated_normal_weights",
          "_help_str": "make initial weights truncated normal",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "sparse_weights",
          "_help_str": "Use a sparse datastructure for weights",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "input_feature_regularizer",
          "_help_str": "Per feature regularization input file",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Parallelization options",
      [
        {
          "_name": "span_server",
          "_help_str": "Location of server for setting up spanning tree",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "unique_id",
          "_help_str": "unique id used for cluster parallel jobs",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "total",
          "_help_str": "total number of nodes used in cluster parallel job",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "node",
          "_help_str": "node number in cluster parallel job",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "span_server_port",
          "_help_str": "Port of the server for setting up spanning tree",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 26543,
          "_value_supplied": false,
          "_default_value": 26543,
          "_default_value_supplied": true
        }
      ]
    ],
    [
      "Diagnostic options",
      [
        {
          "_name": "version",
          "_help_str": "Version information",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "audit",
          "_help_str": "print weights of features",
          "_short_name": "a",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "progress",
          "_help_str": "Progress update frequency. int: additive, float: multiplicative",
          "_short_name": "P",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "quiet",
          "_help_str": "Don't output disgnostics and progress updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "dry_run",
          "_help_str": "Parse arguments and print corresponding metadata. Will not execute driver.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": true,
          "_value_supplied": true,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "help",
          "_help_str": "Look here: http://hunch.net/~vw/ and click on Tutorial.",
          "_short_name": "h",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Randomization options",
      [
        {
          "_name": "random_seed",
          "_help_str": "seed random number generator",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Feature options",
      [
        {
          "_name": "hash",
          "_help_str": "how to hash the features. Available options: strings, all",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "hash_seed",
          "_help_str": "seed for hash function",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "ignore",
          "_help_str": "ignore namespaces beginning with character <arg>",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "ignore_linear",
          "_help_str": "ignore namespaces beginning with character <arg> for linear terms only",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "keep",
          "_help_str": "keep namespaces beginning with character <arg>",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "redefine",
          "_help_str": "redefine namespaces beginning with characters of std::string S as namespace N. <arg> shall be in form 'N:=S' where := is operator. Empty N or S are treated as default namespace. Use ':' as a wildcard in S.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "bit_precision",
          "_help_str": "number of bits in the feature table",
          "_short_name": "b",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "noconstant",
          "_help_str": "Don't add a constant feature",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "constant",
          "_help_str": "Set initial value of constant",
          "_short_name": "C",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "ngram",
          "_help_str": "Generate N grams. To generate N grams for a single namespace 'foo', arg should be fN.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "skips",
          "_help_str": "Generate skips in N grams. This in conjunction with the ngram tag can be used to generate generalized n-skip-k-gram. To generate n-skips for a single namespace 'foo', arg should be fN.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "feature_limit",
          "_help_str": "limit to N features. To apply to a single namespace 'foo', arg should be fN",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "affix",
          "_help_str": "generate prefixes/suffixes of features; argument '+2a,-3b,+1' means generate 2-char prefixes for namespace a, 3-char suffixes for b and 1 char prefixes for default namespace",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "spelling",
          "_help_str": "compute spelling features for a give namespace (use '_' for default namespace)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "dictionary",
          "_help_str": "read a dictionary for additional features (arg either 'x:file' or just 'file')",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "dictionary_path",
          "_help_str": "look in this directory for dictionaries; defaults to current directory or env{PATH}",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "interactions",
          "_help_str": "Create feature interactions of any level between namespaces.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "permutations",
          "_help_str": "Use permutations instead of combinations for feature interactions of same namespace.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "leave_duplicate_interactions",
          "_help_str": "Don't remove interactions with duplicate combinations of namespaces. For ex. this is a duplicate: '-q ab -q ba' and a lot more in '-q ::'.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "quadratic",
          "_help_str": "Create and use quadratic features",
          "_short_name": "q",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "q:",
          "_help_str": "DEPRECATED ':' corresponds to a wildcard for all printable characters",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "cubic",
          "_help_str": "Create and use cubic features",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Example options",
      [
        {
          "_name": "testonly",
          "_help_str": "Ignore label information and just test",
          "_short_name": "t",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "holdout_off",
          "_help_str": "no holdout data in multiple passes",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "holdout_period",
          "_help_str": "holdout period for test only",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 10,
          "_value_supplied": false,
          "_default_value": 10,
          "_default_value_supplied": true
        },
        {
          "_name": "holdout_after",
          "_help_str": "holdout after n training examples, default off (disables holdout_period)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "early_terminate",
          "_help_str": "Specify the number of passes tolerated when holdout loss doesn't decrease before early termination",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 3,
          "_value_supplied": false,
          "_default_value": 3,
          "_default_value_supplied": true
        },
        {
          "_name": "passes",
          "_help_str": "Number of Training Passes",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "initial_pass_length",
          "_help_str": "initial number of examples per pass",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "examples",
          "_help_str": "number of examples to parse",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "min_prediction",
          "_help_str": "Smallest prediction to output",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "max_prediction",
          "_help_str": "Largest prediction to output",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "sort_features",
          "_help_str": "turn this on to disregard order in which features have been defined. This will lead to smaller cache sizes",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "loss_function",
          "_help_str": "Specify the loss function to be used, uses squared by default. Currently available ones are squared, classic, hinge, logistic, quantile and poisson.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "squared",
          "_value_supplied": false,
          "_default_value": "squared",
          "_default_value_supplied": true
        },
        {
          "_name": "quantile_tau",
          "_help_str": "Parameter \\tau associated with Quantile loss. Defaults to 0.5",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "l1",
          "_help_str": "l_1 lambda",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "l2",
          "_help_str": "l_2 lambda",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "no_bias_regularization",
          "_help_str": "no bias in regularization",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "named_labels",
          "_help_str": "use names for labels (multiclass, etc.) rather than integers, argument specified all possible labels, comma-sep, eg \"--named_labels Noun,Verb,Adj,Punc\"",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Output model",
      [
        {
          "_name": "final_regressor",
          "_help_str": "Final regressor",
          "_short_name": "f",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "readable_model",
          "_help_str": "Output human-readable final regressor with numeric features",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "invert_hash",
          "_help_str": "Output human-readable final regressor with feature names.  Computationally expensive.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "save_resume",
          "_help_str": "save extra state so learning can be resumed later with new data",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "preserve_performance_counters",
          "_help_str": "reset performance counters when warmstarting",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "save_per_pass",
          "_help_str": "Save the model after every pass over data",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "output_feature_regularizer_binary",
          "_help_str": "Per feature regularization output file",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "output_feature_regularizer_text",
          "_help_str": "Per feature regularization output file, in text",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "id",
          "_help_str": "User supplied ID embedded into the final regressor",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Output options",
      [
        {
          "_name": "predictions",
          "_help_str": "File to output predictions to",
          "_short_name": "p",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "raw_predictions",
          "_help_str": "File to output unnormalized predictions to",
          "_short_name": "r",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ],
    [
      "Input options",
      [
        {
          "_name": "data",
          "_help_str": "Example set",
          "_short_name": "d",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "daemon",
          "_help_str": "persistent daemon mode on port 26542",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "foreground",
          "_help_str": "in persistent daemon mode, do not run in the background",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "port",
          "_help_str": "port to listen on; use 0 to pick unused port",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "num_children",
          "_help_str": "number of children for persistent daemon mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "pid_file",
          "_help_str": "Write pid file in persistent daemon mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "port_file",
          "_help_str": "Write port used in persistent daemon mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "cache",
          "_help_str": "Use a cache.  The default is <data>.cache",
          "_short_name": "c",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "cache_file",
          "_help_str": "The location(s) of cache_file.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "json",
          "_help_str": "Enable JSON parsing.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "dsjson",
          "_help_str": "Enable Decision Service JSON parsing.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "kill_cache",
          "_help_str": "do not reuse existing cache: create a new one always",
          "_short_name": "k",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "compressed",
          "_help_str": "use gzip format whenever possible. If a cache file is being created, this option creates a compressed cache file. A mixture of raw-text & compressed inputs are supported with autodetection.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "no_stdin",
          "_help_str": "do not default to reading from stdin",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "no_daemon",
          "_help_str": "Force a loaded daemon or active learning model to accept local input instead of starting in daemon mode",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "chain_hash",
          "_help_str": "Enable chain hash in JSON for feature name and string feature value. e.g. {'A': {'B': 'C'}} is hashed as A^B^C. Note: this will become the default in a future version, so enabling this option will migrate you to the new behavior and silence the warning.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "flatbuffer",
          "_help_str": "data file will be interpreted as a flatbuffer file",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "get_pmf": [
    [
      "Continuous actions",
      [
        {
          "_name": "get_pmf",
          "_help_str": "Convert a single multiclass prediction to a pmf",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "interact": [
    [
      "Interact via elementwise multiplication",
      [
        {
          "_name": "interact",
          "_help_str": "Put weights on feature products from namespaces <n1> and <n2>",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "ksvm": [
    [
      "Kernel SVM",
      [
        {
          "_name": "ksvm",
          "_help_str": "kernel svm",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "reprocess",
          "_help_str": "number of reprocess steps for LASVM",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "pool_greedy",
          "_help_str": "use greedy selection on mini pools",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "para_active",
          "_help_str": "do parallel active learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "pool_size",
          "_help_str": "size of pools for active learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "subsample",
          "_help_str": "number of items to subsample from the pool",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "kernel",
          "_help_str": "type of kernel (rbf or linear (default))",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "linear",
          "_value_supplied": false,
          "_default_value": "linear",
          "_default_value_supplied": true
        },
        {
          "_name": "bandwidth",
          "_help_str": "bandwidth of rbf kernel",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "degree",
          "_help_str": "degree of poly kernel",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 2,
          "_value_supplied": false,
          "_default_value": 2,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "lda": [
    [
      "Latent Dirichlet Allocation",
      [
        {
          "_name": "lda",
          "_help_str": "Run lda with <int> topics",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "lda_alpha",
          "_help_str": "Prior on sparsity of per-document topic weights",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "lda_rho",
          "_help_str": "Prior on sparsity of topic distributions",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "lda_D",
          "_help_str": "Number of documents",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 10000.0,
          "_value_supplied": false,
          "_default_value": 10000.0,
          "_default_value_supplied": true
        },
        {
          "_name": "lda_epsilon",
          "_help_str": "Loop convergence threshold",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0010000000474974513,
          "_value_supplied": false,
          "_default_value": 0.0010000000474974513,
          "_default_value_supplied": true
        },
        {
          "_name": "minibatch",
          "_help_str": "Minibatch size, for LDA",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "math-mode",
          "_help_str": "Math mode: simd, accuracy, fast-approx",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "metrics",
          "_help_str": "Compute metrics",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "log_multi": [
    [
      "Logarithmic Time Multiclass Tree",
      [
        {
          "_name": "log_multi",
          "_help_str": "Use online tree for multiclass",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "no_progress",
          "_help_str": "disable progressive validation",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "swap_resistance",
          "_help_str": "higher = more resistance to swap, default=4",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 4,
          "_value_supplied": false,
          "_default_value": 4,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "lrq": [
    [
      "Low Rank Quadratics",
      [
        {
          "_name": "lrq",
          "_help_str": "use low rank quadratic features",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": [],
          "_value_supplied": false,
          "_default_value": [],
          "_default_value_supplied": false
        },
        {
          "_name": "lrqdropout",
          "_help_str": "use dropout training for low rank quadratic features",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "lrqfa": [
    [
      "Low Rank Quadratics FA",
      [
        {
          "_name": "lrqfa",
          "_help_str": "use low rank quadratic features with field aware weights",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "marginal": [
    [
      "VW options",
      [
        {
          "_name": "marginal",
          "_help_str": "substitute marginal label estimates for ids",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "initial_denominator",
          "_help_str": "initial denominator",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "initial_numerator",
          "_help_str": "initial numerator",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "compete",
          "_help_str": "enable competition with marginal features",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "update_before_learn",
          "_help_str": "update marginal values before learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "unweighted_marginals",
          "_help_str": "ignore importance weights when computing marginals",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "decay",
          "_help_str": "decay multiplier per event (1e-3 for example)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "memory_tree": [
    [
      "Memory Tree",
      [
        {
          "_name": "memory_tree",
          "_help_str": "Make a memory tree with at most <n> nodes",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "max_number_of_labels",
          "_help_str": "max number of unique label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 10,
          "_value_supplied": false,
          "_default_value": 10,
          "_default_value_supplied": true
        },
        {
          "_name": "leaf_example_multiplier",
          "_help_str": "multiplier on examples per leaf (default = log nodes)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "alpha",
          "_help_str": "Alpha",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.10000000149011612,
          "_value_supplied": false,
          "_default_value": 0.10000000149011612,
          "_default_value_supplied": true
        },
        {
          "_name": "dream_repeats",
          "_help_str": "number of dream operations per example (default = 1)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "top_K",
          "_help_str": "top K prediction error (default 1)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "learn_at_leaf",
          "_help_str": "whether or not learn at leaf (default = True)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "oas",
          "_help_str": "use oas at the leaf",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "dream_at_update",
          "_help_str": "turn on dream operations at reward based update as well",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "online",
          "_help_str": "turn on dream operations at reward based update as well",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "multilabel_oaa": [
    [
      "Multilabel One Against All",
      [
        {
          "_name": "multilabel_oaa",
          "_help_str": "One-against-all multilabel with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "multiworld_test": [
    [
      "Multiworld Testing Options",
      [
        {
          "_name": "multiworld_test",
          "_help_str": "Evaluate features as a policies",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "learn",
          "_help_str": "Do Contextual Bandit learning on <n> classes.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "exclude_eval",
          "_help_str": "Discard mwt policy features before learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "new_mf": [
    [
      "Matrix Factorization Reduction",
      [
        {
          "_name": "new_mf",
          "_help_str": "rank for reduction-based matrix factorization",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "nn": [
    [
      "Neural Network",
      [
        {
          "_name": "nn",
          "_help_str": "Sigmoidal feedforward network with <k> hidden units",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "inpass",
          "_help_str": "Train or test sigmoidal feedforward network with input passthrough.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "multitask",
          "_help_str": "Share hidden layer across all reduced tasks.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "dropout",
          "_help_str": "Train or test sigmoidal feedforward network using dropout.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "meanfield",
          "_help_str": "Train or test sigmoidal feedforward network using mean field.",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "noop": [
    [
      "Noop Learner",
      [
        {
          "_name": "noop",
          "_help_str": "do no learning",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "oaa": [
    [
      "One Against All Options",
      [
        {
          "_name": "oaa",
          "_help_str": "One-against-all multiclass with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "oaa_subsample",
          "_help_str": "subsample this number of negative examples when learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "probabilities",
          "_help_str": "predict probabilites of all classes",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "scores",
          "_help_str": "output raw scores per class",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "ot": [
    [
      "Offset tree Options",
      [
        {
          "_name": "ot",
          "_help_str": "Offset tree with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "plt": [
    [
      "Probabilistic Label Tree ",
      [
        {
          "_name": "plt",
          "_help_str": "Probabilistic Label Tree with <k> labels",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "kary_tree",
          "_help_str": "use <k>-ary tree",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 2,
          "_value_supplied": false,
          "_default_value": 2,
          "_default_value_supplied": true
        },
        {
          "_name": "threshold",
          "_help_str": "predict labels with conditional marginal probability greater than <thr> threshold",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "top_k",
          "_help_str": "predict top-<k> labels instead of labels above threshold",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "pmf_to_pdf": [
    [
      "PMF to PDF",
      [
        {
          "_name": "pmf_to_pdf",
          "_help_str": "Convert discrete PDF into continuous PDF.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "min_value",
          "_help_str": "Minimum continuous value",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "max_value",
          "_help_str": "Maximum continuous value",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "bandwidth",
          "_help_str": "Bandwidth (radius) of randomization around discrete actions in number of actions.",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "first_only",
          "_help_str": "Use user provided first action or user provided pdf or uniform random",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "print": [
    [
      "Print psuedolearner",
      [
        {
          "_name": "print",
          "_help_str": "print examples",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "rank": [
    [
      "Gradient Descent Matrix Factorization",
      [
        {
          "_name": "rank",
          "_help_str": "rank for matrix factorization.",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "bfgs",
          "_help_str": "Option not supported by this reduction",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "conjugate_gradient",
          "_help_str": "Option not supported by this reduction",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "recall_tree": [
    [
      "Recall Tree",
      [
        {
          "_name": "recall_tree",
          "_help_str": "Use online tree for multiclass",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "max_candidates",
          "_help_str": "maximum number of labels per leaf in the tree",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "bern_hyper",
          "_help_str": "recall tree depth penalty",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "max_depth",
          "_help_str": "maximum depth of the tree, default log_2 (#classes)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "node_only",
          "_help_str": "only use node features, not full path features",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "randomized_routing",
          "_help_str": "randomized routing",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "replay_b": [
    [
      "Experience Replay",
      [
        {
          "_name": "replay_b",
          "_help_str": "use experience replay at a specified level [b=classification/regression, m=multiclass, c=cost sensitive] with specified buffer size",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "replay_b_count",
          "_help_str": "how many times (in expectation) should each example be played (default: 1 = permuting)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "replay_c": [
    [
      "Experience Replay",
      [
        {
          "_name": "replay_c",
          "_help_str": "use experience replay at a specified level [b=classification/regression, m=multiclass, c=cost sensitive] with specified buffer size",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "replay_c_count",
          "_help_str": "how many times (in expectation) should each example be played (default: 1 = permuting)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "replay_m": [
    [
      "Experience Replay",
      [
        {
          "_name": "replay_m",
          "_help_str": "use experience replay at a specified level [b=classification/regression, m=multiclass, c=cost sensitive] with specified buffer size",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "replay_m_count",
          "_help_str": "how many times (in expectation) should each example be played (default: 1 = permuting)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "sample_pdf": [
    [
      "Continuous actions",
      [
        {
          "_name": "sample_pdf",
          "_help_str": "Sample a pdf and pick a continuous valued action",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "scorer": [
    [
      "scorer options",
      [
        {
          "_name": "link",
          "_help_str": "Specify the link function: identity, logistic, glf1 or poisson",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "identity",
          "_value_supplied": false,
          "_default_value": "identity",
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "search_task": [
    [
      "Search options",
      [
        {
          "_name": "search",
          "_help_str": "Use learning to search, argument=maximum action id or 0 for LDF",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_task",
          "_help_str": "the search task (use \"--search_task list\" to get a list of available tasks)",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_metatask",
          "_help_str": "the search metatask (use \"--search_metatask list\" to get a list of available metatasks)",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_interpolation",
          "_help_str": "at what level should interpolation happen? [*data|policy]",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_rollout",
          "_help_str": "how should rollouts be executed?           [policy|oracle|*mix_per_state|mix_per_roll|none]",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_rollin",
          "_help_str": "how should past trajectories be generated? [policy|oracle|*mix_per_state|mix_per_roll]",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_passes_per_policy",
          "_help_str": "number of passes per policy (only valid for search_interpolation=policy)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "search_beta",
          "_help_str": "interpolation rate for policies (only valid for search_interpolation=policy)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.5,
          "_value_supplied": false,
          "_default_value": 0.5,
          "_default_value_supplied": true
        },
        {
          "_name": "search_alpha",
          "_help_str": "annealed beta = 1-(1-alpha)^t (only valid for search_interpolation=data)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.000000013351432e-10,
          "_value_supplied": false,
          "_default_value": 1.000000013351432e-10,
          "_default_value_supplied": true
        },
        {
          "_name": "search_total_nb_policies",
          "_help_str": "if we are going to train the policies through multiple separate calls to vw, we need to specify this parameter and tell vw how many policies are eventually going to be trained",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_trained_nb_policies",
          "_help_str": "the number of trained policies in a file",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_allowed_transitions",
          "_help_str": "read file of allowed transitions [def: all transitions are allowed]",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_subsample_time",
          "_help_str": "instead of training at all timesteps, use a subset. if value in (0,1), train on a random v%. if v>=1, train on precisely v steps per example, if v<=-1, use active learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_neighbor_features",
          "_help_str": "copy features from neighboring lines. argument looks like: '-1:a,+2' meaning copy previous line namespace a and next next line from namespace _unnamed_, where ',' separates them",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        },
        {
          "_name": "search_rollout_num_steps",
          "_help_str": "how many calls of \"loss\" before we stop really predicting on rollouts and switch to oracle (default means \"infinite\")",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_history_length",
          "_help_str": "some tasks allow you to specify how much history their depend on; specify that here",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "search_no_caching",
          "_help_str": "turn off the built-in caching ability (makes things slower, but technically more safe)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "search_xv",
          "_help_str": "train two separate policies, alternating prediction/learning",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "search_perturb_oracle",
          "_help_str": "perturb the oracle on rollin with this probability",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "search_linear_ordering",
          "_help_str": "insist on generating examples in linear order (def: hoopla permutation)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "search_active_verify",
          "_help_str": "verify that active learning is doing the right thing (arg = multiplier, should be = cost_range * range_c)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "search_save_every_k_runs",
          "_help_str": "save model every k runs",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "sendto": [
    [
      "Network sending",
      [
        {
          "_name": "sendto",
          "_help_str": "send examples to <host>",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": "",
          "_value_supplied": false,
          "_default_value": "",
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "slates": [
    [
      "Slates",
      [
        {
          "_name": "slates",
          "_help_str": "EXPERIMENTAL",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "stage_poly": [
    [
      "Stagewise polynomial options",
      [
        {
          "_name": "stage_poly",
          "_help_str": "use stagewise polynomial feature learning",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "sched_exponent",
          "_help_str": "exponent controlling quantity of included features",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "batch_sz",
          "_help_str": "multiplier on batch size before including more features",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1000,
          "_value_supplied": false,
          "_default_value": 1000,
          "_default_value_supplied": true
        },
        {
          "_name": "batch_sz_no_doubling",
          "_help_str": "batch_sz does not double",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "svrg": [
    [
      "Stochastic Variance Reduced Gradient",
      [
        {
          "_name": "svrg",
          "_help_str": "Streaming Stochastic Variance Reduced Gradient",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "stage_size",
          "_help_str": "Number of passes per SVRG stage",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        }
      ]
    ]
  ],
  "top": [
    [
      "Top K",
      [
        {
          "_name": "top",
          "_help_str": "top k recommendation",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        }
      ]
    ]
  ],
  "warm_cb": [
    [
      "Make Multiclass into Warm-starting Contextual Bandit",
      [
        {
          "_name": "warm_cb",
          "_help_str": "Convert multiclass on <k> classes into a contextual bandit problem",
          "_short_name": "",
          "_keep": true,
          "_necessary": true,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": false
        },
        {
          "_name": "warm_cb_cs",
          "_help_str": "consume cost-sensitive classification examples instead of multiclass",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "loss0",
          "_help_str": "loss for correct label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "loss1",
          "_help_str": "loss for incorrect label",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1.0,
          "_value_supplied": false,
          "_default_value": 1.0,
          "_default_value_supplied": true
        },
        {
          "_name": "warm_start",
          "_help_str": "number of training examples for warm start phase",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0,
          "_value_supplied": false,
          "_default_value": 0,
          "_default_value_supplied": true
        },
        {
          "_name": "epsilon",
          "_help_str": "epsilon-greedy exploration",
          "_short_name": "",
          "_keep": true,
          "_necessary": false,
          "_allow_override": true,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": false
        },
        {
          "_name": "interaction",
          "_help_str": "number of examples for the interactive contextual bandit learning phase",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 4294967295,
          "_value_supplied": false,
          "_default_value": 4294967295,
          "_default_value_supplied": true
        },
        {
          "_name": "warm_start_update",
          "_help_str": "indicator of warm start updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "interaction_update",
          "_help_str": "indicator of interaction updates",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        },
        {
          "_name": "corrupt_type_warm_start",
          "_help_str": "type of label corruption in the warm start phase (1: uniformly at random, 2: circular, 3: replacing with overwriting label)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "corrupt_prob_warm_start",
          "_help_str": "probability of label corruption in the warm start phase",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 0.0,
          "_value_supplied": false,
          "_default_value": 0.0,
          "_default_value_supplied": true
        },
        {
          "_name": "choices_lambda",
          "_help_str": "the number of candidate lambdas to aggregate (lambda is the importance weight parameter between the two sources)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "lambda_scheme",
          "_help_str": "The scheme for generating candidate lambda set (1: center lambda=0.5, 2: center lambda=0.5, min lambda=0, max lambda=1, 3: center lambda=epsilon/(1+epsilon), 4: center lambda=epsilon/(1+epsilon), min lambda=0, max lambda=1); the rest of candidate lambda values are generated using a doubling scheme",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "overwrite_label",
          "_help_str": "the label used by type 3 corruptions (overwriting)",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": 1,
          "_value_supplied": false,
          "_default_value": 1,
          "_default_value_supplied": true
        },
        {
          "_name": "sim_bandit",
          "_help_str": "simulate contextual bandit updates on warm start examples",
          "_short_name": "",
          "_keep": false,
          "_necessary": false,
          "_allow_override": false,
          "_value": false,
          "_value_supplied": false,
          "_default_value": false,
          "_default_value_supplied": false
        }
      ]
    ]
  ]
}

```
