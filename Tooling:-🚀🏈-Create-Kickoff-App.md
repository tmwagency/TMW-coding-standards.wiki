# Create Kickoff App

- [GitHub](https://github.com/trykickoff/kickoff-react)
- [Watch an Overview](https://www.youtube.com/watch?v=3KuCEYLU0ww)

**Create Kickoff App** is a custom fork of Facebook's Create React App project that adds both our Kickoff front-end framework and the ability to pre-process .SCSS files out of the box.

This is functionality that could easily be added to the original project, but doing so requires `ejecting` which comes with certain ramifications (e.g. losing the ability to easily upgrade tooling)

Create Kickoff App solves this as it abstracts the underlying complexity away.

Developers don't have to worry about manually adding in the SASS pre-processor and the Kickoff source every time they start a new build, and tooling updates are as simple as updating the `kickoff-scripts` dependency.

## Quick Overview

```sh
npm install -g create-kickoff-app

create-kickoff-app my-app
cd my-app/
npm start
```

Then open [http://localhost:3000/](http://localhost:3000/) to see your app.<br>
When you’re ready to deploy to production, create a minified bundle with `npm run build`.

<img src='https://camo.githubusercontent.com/506a5a0a33aebed2bf0d24d3999af7f582b31808/687474703a2f2f692e696d6775722e636f6d2f616d794e66434e2e706e67' width='600' alt='npm start'>

### Get Started Immediately

You **don’t** need to install or configure tools like Webpack or Babel.<br>
They are preconfigured and hidden so that you can focus on the code.

Just create a project, and you’re good to go.