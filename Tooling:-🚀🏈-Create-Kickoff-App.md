# Create Kickoff App

- [GitHub](https://github.com/trykickoff/kickoff-react)
- [Watch an Overview](https://www.youtube.com/watch?v=3KuCEYLU0ww)

**Create Kickoff App** is a custom fork of Facebook's Create React App project that adds both our Kickoff front-end framework and the ability to pre-process .SCSS files out of the box.

This is functionality that could easily be added to the original project, but doing so with the original project requires `ejecting` which comes with certain ramifications (e.g. losing the ability to easily upgrade tooling)

Create Kickoff App solves this an abstracts the underlying complexity away. Developers don't have to worry about manually adding in the SASS pre-processor every time they start a new build, and tooling updates are as simple as updating `kickoff-scripts` in any project using this tool.