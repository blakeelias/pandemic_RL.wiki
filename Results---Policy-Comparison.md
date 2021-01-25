Run:
```
python main.py --num_population 10000 --hospital_capacity_proportion 0.1  --imported_cases_per_step_range 0 --powers 1.0 --action_frequency 1 --tags no_clipping --horizon 96 --distr_family poisson --policy-comparison --no-policy-optimization --dynamics SIR
```

Results:
```
>>> list(zip(rs, values))
[(0.5, -15372.0), (0.8, -8178.0), (0.9, -6848.66666666668), (1.0, -6107.0), (1.1, -7741.303030303045), (1.2, -10137.636363636366), (1.5, -inf), (2.0, -inf), (2.5, -inf)]
```

Of all fixed `R` values, `R=1` gives best overall reward.