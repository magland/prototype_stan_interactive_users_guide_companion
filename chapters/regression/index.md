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
      if (stanUrl.startsWith("./")) {
        const baseUrl = window.location.href;
        stanUrl = new URL(stanUrl, baseUrl).href;
      }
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