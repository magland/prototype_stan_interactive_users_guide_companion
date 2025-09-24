<script src="https://cdn.jsdelivr.net/gh/magland/stan-playground-embed@main/stan-playground-embed-v6.js"></script>

# Regression models

This document is an interactive companion to the [Regression Models chapter of the Stan User's Guide](https://mc-stan.org/docs/2_29/stan-users-guide/regression-models.html).

## Linear regression

Here is a simple linear regression model:

<stan-playground-embed
    stan="./linear_regression.stan"
    data="./linear_regression.json"
>
<iframe width="100%" height="600" frameborder="0"></iframe>
</stan-playground-embed>

Here is an example with multiple predictors using matrix notation:

<stan-playground-embed
    stan="./linear_regression_multiple_predictors.stan"
    data="./linear_regression_multiple_predictors.json"
>
<iframe width="100%" height="600" frameborder="0"></iframe>
</stan-playground-embed>