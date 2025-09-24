# Stan User's Guide Interactive Companion (Prototype)

This project provides an interactive companion to the Stan User's Guide.

[View the live demo here](https://magland.github.io/prototype_stan_interactive_users_guide_companion/)

## Project Overview

This prototype demonstrates how to create an interactive companion for the Stan User's Guide. It combines Jekyll for static site generation with a Node.js proxy server to handle CORS issues during local development.

## Setup

### Prerequisites
- Node.js and npm
- Ruby and Bundler

### Installation

1. Install Node.js dependencies:
```bash
npm install
```

2. Install Ruby dependencies:
```bash
bundle install
```

## Development

The project requires running two servers simultaneously:

1. Start the Jekyll server (with live reload on port 4000):
```bash
bundle exec jekyll serve -l -P 4000
```

2. Start the proxy server (in a new terminal):
```bash
node proxy-server.js
```

3. Visit http://localhost:3000 to view the site

### Known Limitations

- When navigating between pages, the port in the address bar may change from 3000 to 4000. You'll need to manually change it back to 3000 to maintain proper functionality. This is due to the proxy server setup needed for handling CORS issues.
- Custom Jekyll plugins cannot be used with the github-pages gem, necessitating the proxy server approach for local development.

## Deployment

This project is designed to be deployed on GitHub Pages. The proxy server is only needed for local development.
