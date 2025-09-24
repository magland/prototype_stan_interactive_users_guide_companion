<!-- <script src="https://cdn.jsdelivr.net/gh/magland/stan-playground-embed@main/stan-playground-embed-v5.js"></script> -->
<script>
class StanPlaygroundEmbed extends HTMLElement {
  constructor() {
    super();
  }

  connectedCallback() {
    // Initialize immediately if document is ready
    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", () =>
        this.initialize()
      );
    } else {
      this.initialize();
    }
  }

  initialize() {
    // Get existing iframe
    this.iframe = this.querySelector("iframe");
    if (!this.iframe) {
      console.error("Missing iframe element in stan-playground-embed");
      return;
    }

    const encodePlain = (text) => {
      // replace &lt; and &gt; with < and >
      const text2 = text.replace(/&lt;/g, "<").replace(/&gt;/g, ">");
      return "data:text/plain;charset=utf-8," + encodeURIComponent(text2);
    };

    // Extract and hide program and data elements
    const programElement = this.querySelector("script.stan-program");
    const dataElement = this.querySelector("script.stan-data");

    let stanUrl;
    if (programElement) {
      const stanProgram = programElement.textContent.trim();
      stanUrl = encodePlain(stanProgram);
    }
    else if (this.attributes.stan) {
      stanUrl = this.attributes.stan.value;
    }
    else {
      console.error("Missing stan-program script element or stan attribute");
      return;
    }

    let dataUrl;
    if (dataElement) {
      const stanData = dataElement.textContent.trim();
      dataUrl = encodePlain(stanData);
    }
    else if (this.attributes.data) {
      dataUrl = this.attributes.data.value;
      if (dataUrl.startsWith("./")) {
        const baseUrl = window.location.href;
        dataUrl = new URL(dataUrl, baseUrl).href;
      }
    }
    else {
      console.error("Missing stan-data script element or data attribute");
      return;
    }

    // Set iframe src
    this.iframe.src = `https://stan-playground-staging.vercel.app/embedded?stan=${encodeURIComponent(stanUrl)}&data=${encodeURIComponent(dataUrl)}`;
  }
}

customElements.define("stan-playground-embed", StanPlaygroundEmbed);
</script>

# Regression models

This document is an interactive companion to the [Regression Models chapter of the Stan User's Guide](https://mc-stan.org/docs/2_29/stan-users-guide/regression-models.html).

## Linear regression

Here is a simple linear regression model:

```stan
data {
  int<lower=0> N;
  vector[N] x;
  vector[N] y;
}
parameters {
  real alpha;
  real beta;
  real<lower=0> sigma;
}
model {
  y ~ normal(alpha + beta * x, sigma);
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=0> N;
  vector[N] x;
  vector[N] y;
}
parameters {
  real alpha;
  real beta;
  real<lower=0> sigma;
}
model {
  y ~ normal(alpha + beta * x, sigma);
}
</script>
<script type="text/plain" class="stan-data">
{
  "N": 10,
  "x": [1,2,3,4,5,6,7,8,9,10],
  "y": [
    3.5164361480858806,
    1.9422090649104387,
    3.856878064212197,
    5.8081366125433025,
    7.727339580090061,
    7.974795841003987,
    9.775364868869321,
    10.737390454859584,
    12.557258326283772,
    15.382774755732974
  ]
}
</script>
</stan-playground-embed>

## Robust regression

When your data contains outliers, using a Student-t distribution instead of a normal distribution for the noise term makes the regression more robust. The heavier tails of the t-distribution reduce the influence of extreme values.

```stan
data {
  int<lower=0> N;
  vector[N] x;
  vector[N] y;
  real<lower=0> nu;  // degrees of freedom
}
parameters {
  real alpha;
  real beta;
  real<lower=0> sigma;
}
model {
  y ~ student_t(nu, alpha + beta * x, sigma);
}
```

<stan-playground-embed
  data="./regression_examples/robust_regression.json"
>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=0> N;
  vector[N] x;
  vector[N] y;
  real<lower=0> nu;  // degrees of freedom
}
parameters {
  real alpha;
  real beta;
  real<lower=0> sigma;
}
model {
  y ~ student_t(nu, alpha + beta * x, sigma);
}
</script>
</stan-playground-embed>

## Hierarchical regression

Hierarchical models allow coefficients to vary by group while sharing information across groups. This partial pooling approach is particularly useful when you have multiple groups with potentially different intercepts and slopes.

```stan
data {
  int<lower=1> D;                           // number of predictors
  int<lower=0> N;                           // number of observations
  int<lower=1> L;                           // number of groups
  array[N] int<lower=1, upper=L> ll;        // group for each observation
  array[N] row_vector[D] x;                 // predictors
  vector[N] y;                              // outcomes
}
parameters {
  array[D] real mu;                         // group-level means
  array[D] real<lower=0> sigma;             // group-level scales
  array[L] vector[D] beta;                  // group-specific coefficients
  real<lower=0> sigma_y;                    // observation-level scale
}
model {
  // Hierarchical priors
  mu ~ normal(0, 100);
  for (d in 1:D) {
    for (l in 1:L) {
      beta[l, d] ~ normal(mu[d], sigma[d]);
    }
  }
  
  // Likelihood
  for (n in 1:N) {
    y[n] ~ normal(x[n] * beta[ll[n]], sigma_y);
  }
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=1> D;                           // number of predictors
  int<lower=0> N;                           // number of observations
  int<lower=1> L;                           // number of groups
  array[N] int<lower=1, upper=L> ll;        // group for each observation
  array[N] row_vector[D] x;                 // predictors
  vector[N] y;                              // outcomes
}
parameters {
  array[D] real mu;                         // group-level means
  array[D] real<lower=0> sigma;             // group-level scales
  array[L] vector[D] beta;                  // group-specific coefficients
  real<lower=0> sigma_y;                    // observation-level scale
}
model {
  // Hierarchical priors
  mu ~ normal(0, 100);
  for (d in 1:D) {
    for (l in 1:L) {
      beta[l, d] ~ normal(mu[d], sigma[d]);
    }
  }
  
  // Likelihood
  for (n in 1:N) {
    y[n] ~ normal(x[n] * beta[ll[n]], sigma_y);
  }
}
</script>
<script type="text/plain" class="stan-data">
{
  "D": 1,
  "N": 20,
  "L": 4,
  "ll": [
    4,
    4,
    1,
    1,
    1,
    2,
    2,
    4,
    3,
    3,
    2,
    4,
    1,
    1,
    3,
    4,
    2,
    3,
    1,
    2
  ],
  "x": [
    [
      0.9820870943025934
    ],
    [
      0.10526424605573936
    ],
    [
      -0.12246341561979412
    ],
    [
      -0.826013613193828
    ],
    [
      -0.12327430978022402
    ],
    [
      0.7456884902212029
    ],
    [
      -0.1775551007670908
    ],
    [
      0.4865304900976164
    ],
    [
      -0.563309405416055
    ],
    [
      0.7422581263793813
    ],
    [
      0.10523387691607256
    ],
    [
      -0.6126340035272988
    ],
    [
      -0.13642402722273284
    ],
    [
      0.5088161654667747
    ],
    [
      -0.07075798048661164
    ],
    [
      -0.43357366732846425
    ],
    [
      0.7644168469804244
    ],
    [
      -0.31242635212301706
    ],
    [
      0.8348687220628352
    ],
    [
      0.6128291205920355
    ]
  ],
  "y": [
    2.986393963614926,
    0.8298482635167667,
    -0.03098256106672745,
    -1.232583602012982,
    0.32602072830418244,
    2.633547313944307,
    0.6409657961141657,
    1.7640423276107016,
    -0.11107864870521222,
    2.0568359149105158,
    1.2959613355557034,
    -0.6373181951199776,
    0.12848130793101517,
    1.3696680142123936,
    0.8050223020010087,
    -0.3923257857099053,
    2.4072499827719245,
    0.5562771676677479,
    1.9853537145928086,
    1.909352327647637
  ]
}
</script>
</stan-playground-embed>

## Ordered logistic regression

For ordinal outcomes (like survey responses: poor, fair, good, excellent), ordered logistic regression maintains the natural ordering of categories using cutpoints. The `ordered` data type ensures the cutpoints are properly ordered.

```stan
data {
  int<lower=2> K;                           // number of categories
  int<lower=0> N;                           // number of observations
  int<lower=1> D;                           // number of predictors
  array[N] int<lower=1, upper=K> y;         // ordinal outcomes
  array[N] row_vector[D] x;                 // predictors
}
parameters {
  vector[D] beta;                           // regression coefficients
  ordered[K - 1] c;                         // cutpoints
}
model {
  for (n in 1:N) {
    y[n] ~ ordered_logistic(x[n] * beta, c);
  }
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=2> K;                           // number of categories
  int<lower=0> N;                           // number of observations
  int<lower=1> D;                           // number of predictors
  array[N] int<lower=1, upper=K> y;         // ordinal outcomes
  array[N] row_vector[D] x;                 // predictors
}
parameters {
  vector[D] beta;                           // regression coefficients
  ordered[K - 1] c;                         // cutpoints
}
model {
  for (n in 1:N) {
    y[n] ~ ordered_logistic(x[n] * beta, c);
  }
}
</script>
<script type="text/plain" class="stan-data">
{
  "K": 4,
  "N": 14,
  "D": 1,
  "y": [
    2,
    2,
    1,
    1,
    3,
    4,
    1,
    4,
    3,
    1,
    2,
    2,
    1,
    3
  ],
  "x": [
    [
      0.06559451080978462
    ],
    [
      0.28267034747255915
    ],
    [
      -1.8861030940876122
    ],
    [
      -1.3139133750995877
    ],
    [
      0.7411079267892502
    ],
    [
      1.3355874505443062
    ],
    [
      -0.7721351213110488
    ],
    [
      1.5744523187335893
    ],
    [
      0.8861754470732186
    ],
    [
      -1.2402441831808129
    ],
    [
      0.21691036449914858
    ],
    [
      -0.5914721838935435
    ],
    [
      -1.2724303893596853
    ],
    [
      1.1424070474574353
    ]
  ]
}
</script>
</stan-playground-embed>

## Multi-logit regression

For categorical outcomes with more than two categories, multi-logit regression extends logistic regression. Each category gets its own set of coefficients, and the `categorical_logit` distribution handles the softmax transformation internally.

```stan
data {
  int K;                    // number of categories
  int N;                    // number of observations
  int D;                    // number of predictors
  array[N] int y;           // outcomes (1 to K)
  matrix[N, D] x;           // predictor matrix
}
parameters {
  matrix[D, K] beta;        // coefficients for each category
}
model {
  matrix[N, K] x_beta = x * beta;
  
  to_vector(beta) ~ normal(0, 5);
  
  for (n in 1:N) {
    y[n] ~ categorical_logit(x_beta[n]');
  }
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int K;                    // number of categories
  int N;                    // number of observations
  int D;                    // number of predictors
  array[N] int y;           // outcomes (1 to K)
  matrix[N, D] x;           // predictor matrix
}
parameters {
  matrix[D, K] beta;        // coefficients for each category
}
model {
  matrix[N, K] x_beta = x * beta;
  
  to_vector(beta) ~ normal(0, 5);
  
  for (n in 1:N) {
    y[n] ~ categorical_logit(x_beta[n]');
  }
}
</script>
<script type="text/plain" class="stan-data">
{
  "K": 3,
  "N": 18,
  "D": 2,
  "y": [
    2,
    2,
    1,
    3,
    2,
    2,
    1,
    3,
    3,
    1,
    1,
    3,
    3,
    2,
    1,
    2,
    2,
    3
  ],
  "x": [
    [
      -1.1081114026139447,
      -0.72571863413936
    ],
    [
      0.5228043349540175,
      1.234441896619212
    ],
    [
      0.09689585073240158,
      -0.987922064070484
    ],
    [
      0.06723277252610292,
      -0.5925917855784639
    ],
    [
      -0.9317711725503133,
      1.0553627667992302
    ],
    [
      0.8051725475062521,
      1.3356845287993533
    ],
    [
      -0.4251278793211908,
      -0.31853574970574244
    ],
    [
      -0.8643704082984125,
      -1.7532659382503861
    ],
    [
      0.263866838292383,
      -1.0479284263579676
    ],
    [
      1.266712772658453,
      -1.7100668712259568
    ],
    [
      0.501182765533581,
      0.41497491102374595
    ],
    [
      0.8873340483900912,
      0.0010307646365449953
    ],
    [
      1.1849926091391247,
      -0.022620158425652313
    ],
    [
      -0.5163429821491397,
      0.5814542295326183
    ],
    [
      -0.3324887865603187,
      -0.2789547037724484
    ],
    [
      0.6169564300631833,
      0.689622033994758
    ],
    [
      0.6772553755251383,
      -0.7478667052084851
    ],
    [
      0.6199509221631986,
      0.4111134458958783
    ]
  ]
}
</script>
</stan-playground-embed>

## Logistic regression

For binary outcomes, logistic regression uses the logistic link function to map linear predictions to probabilities. The `bernoulli_logit` distribution is both more efficient and more numerically stable than using `bernoulli(inv_logit(...))`.

```stan
data {
  int<lower=0> N;
  vector[N] x;
  array[N] int<lower=0, upper=1> y;
}
parameters {
  real alpha;
  real beta;
}
model {
  y ~ bernoulli_logit(alpha + beta * x);
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=0> N;
  vector[N] x;
  array[N] int<lower=0, upper=1> y;
}
parameters {
  real alpha;
  real beta;
}
model {
  y ~ bernoulli_logit(alpha + beta * x);
}
</script>
<script type="text/plain" class="stan-data">
{
  "N": 16,
  "x": [
    -2.0,
    -1.7333333333333334,
    -1.4666666666666668,
    -1.2,
    -0.9333333333333333,
    -0.6666666666666667,
    -0.3999999999999999,
    -0.1333333333333333,
    0.1333333333333333,
    0.3999999999999999,
    0.6666666666666665,
    0.9333333333333331,
    1.2000000000000002,
    1.4666666666666668,
    1.7333333333333334,
    2.0
  ],
  "y": [
    0,
    0,
    0,
    0,
    0,
    0,
    1,
    0,
    1,
    1,
    1,
    1,
    1,
    1,
    1,
    1
  ]
}
</script>
</stan-playground-embed>

## QR reparameterization

When you have multiple correlated predictors, the QR reparameterization can dramatically improve sampling efficiency. Instead of working directly with the design matrix, we decompose it using QR decomposition to create orthogonal predictors.

```stan
data {
  int<lower=0> N;   // number of data items
  int<lower=0> K;   // number of predictors
  matrix[N, K] x;   // predictor matrix
  vector[N] y;      // outcome vector
}
transformed data {
  matrix[N, K] Q_ast;
  matrix[K, K] R_ast;
  matrix[K, K] R_ast_inverse;
  // thin and scale the QR decomposition
  Q_ast = qr_thin_Q(x) * sqrt(N - 1);
  R_ast = qr_thin_R(x) / sqrt(N - 1);
  R_ast_inverse = inverse(R_ast);
}
parameters {
  real alpha;           // intercept
  vector[K] theta;      // coefficients on Q_ast
  real<lower=0> sigma;  // error scale
}
model {
  y ~ normal(Q_ast * theta + alpha, sigma);  // data model
}
generated quantities {
  vector[K] beta;
  beta = R_ast_inverse * theta; // coefficients on x
}
```

<stan-playground-embed>
<iframe width="100%" height="600" frameborder="0"></iframe>
<script type="text/plain" class="stan-program">
data {
  int<lower=0> N;   // number of data items
  int<lower=0> K;   // number of predictors
  matrix[N, K] x;   // predictor matrix
  vector[N] y;      // outcome vector
}
transformed data {
  matrix[N, K] Q_ast;
  matrix[K, K] R_ast;
  matrix[K, K] R_ast_inverse;
  // thin and scale the QR decomposition
  Q_ast = qr_thin_Q(x) * sqrt(N - 1);
  R_ast = qr_thin_R(x) / sqrt(N - 1);
  R_ast_inverse = inverse(R_ast);
}
parameters {
  real alpha;           // intercept
  vector[K] theta;      // coefficients on Q_ast
  real<lower=0> sigma;  // error scale
}
model {
  y ~ normal(Q_ast * theta + alpha, sigma);  // data model
}
generated quantities {
  vector[K] beta;
  beta = R_ast_inverse * theta; // coefficients on x
}
</script>
<script type="text/plain" class="stan-data">
{
  "N": 15,
  "K": 3,
  "x": [
    [
      0.4967141530112327,
      -0.13826430117118466,
      0.09805577285345143
    ],
    [
      0.6476885381006925,
      1.5230298564080254,
      1.7705803602271786
    ],
    [
      -0.23415337472333597,
      -0.23413695694918055,
      -0.28502500820230564
    ],
    [
      1.5792128155073915,
      0.7674347291529088,
      1.1718530567448584
    ],
    [
      -0.4694743859349521,
      0.5425600435859647,
      0.18941142526947258
    ],
    [
      -0.46341769281246226,
      -0.46572975357025687,
      -0.9235103567451587
    ],
    [
      0.24196227156603412,
      -1.913280244657798,
      -0.7246074537312485
    ],
    [
      -1.7249178325130328,
      -0.5622875292409727,
      -2.076487284543542
    ],
    [
      -1.0128311203344238,
      0.3142473325952739,
      -0.9503139326059888
    ],
    [
      -0.9080240755212109,
      -1.4123037013352915,
      -1.2827103327717562
    ],
    [
      1.465648768921554,
      -0.22577630048653566,
      1.1346059620004432
    ],
    [
      0.06752820468792384,
      -1.4247481862134568,
      -0.6136938654681906
    ],
    [
      -0.5443827245251827,
      0.11092258970986608,
      -0.3603010970291669
    ],
    [
      -1.1509935774223028,
      0.37569801834567196,
      -0.7081776036995625
    ],
    [
      -0.600638689918805,
      -0.2916937497932768,
      -1.00985055495003
    ]
  ],
  "y": [
    1.9193472718646492,
    1.1969771942911962,
    1.1834397925247122,
    4.116565127465537,
    -1.4827797747146403,
    0.19499294403173129,
    3.5816178069256077,
    -3.6060551989524194,
    -1.9514462412261158,
    0.7917388959910858,
    5.643286817731365,
    2.3616148347101613,
    -0.6979963991641054,
    -2.266444549620981,
    -0.0838446355465392
  ]
}
</script>
</stan-playground-embed>
