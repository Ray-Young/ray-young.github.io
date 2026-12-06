---
layout: post
title: "Linear Regression: From Least Squares to Multiple Features"
date: 2019-06-14
comments: true
tags: [Machine Learning, Mathematics]
---

Linear regression models a numeric outcome as a linear function of one or more input features. This note works through the least-squares idea for a single feature, then extends the notation to multiple features.

## Simple linear regression

Given observations `(xᵢ, yᵢ)`, a simple linear model predicts `y` with a line:

```text
ŷ = kx + b
```

Here, `k` is the slope and `b` is the intercept. To fit the model, choose values that minimize the sum of squared residuals between each observed value and its prediction.

![Linear regression data and model][1]

![Least-squares objective][2]

Substituting `ŷ = kx + b` into the objective gives a quadratic expression in `k` and `b`:

![Expanded quadratic objective][3]

Differentiate with respect to `k` and `b`, set both derivatives to zero, and solve the resulting equations. The solution gives the least-squares slope and intercept for the data.

![Partial derivatives][4]

![Expanded equations][5]

![Solution for the coefficients][6]

## Multiple features

With several input features, the model has one coefficient per feature plus an intercept. The same least-squares objective applies; the normal equations can be written in matrix form.

![Multiple-feature linear regression][7]

![Multiple-feature model illustration][8]

![Multiple-feature regression result][9]

These diagrams show the derivation I studied. They focus on the least-squares formulation; assumptions, regularization, and numerical methods are topics for a fuller treatment.

[1]: {{ '/assets/Linear_Regression/Linear_Regression_introduction.png' | relative_url }}
[2]: {{ '/assets/Linear_Regression/least_square.png' | relative_url }}
[3]: {{ '/assets/Linear_Regression/quadratic_equation.png' | relative_url }}
[4]: {{ '/assets/Linear_Regression/partial_equation.png' | relative_url }}
[5]: {{ '/assets/Linear_Regression/expand_equation.png' | relative_url }}
[6]: {{ '/assets/Linear_Regression/result.png' | relative_url }}
[7]: {{ '/assets/Linear_Regression/multi_dimension.png' | relative_url }}
[8]: {{ '/assets/Linear_Regression/multi_dimension_graph.png' | relative_url }}
[9]: {{ '/assets/Linear_Regression/multi_dimension_result.png' | relative_url }}
