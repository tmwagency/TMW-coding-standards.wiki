# Kickoff React

- [GitHub](https://github.com/trykickoff/kickoff-react)

**Kickoff React** is a simple set of functional React components which can be used as syntactic sugar for Kickoff markup in React components.

In other words; it renders sensibly-named `<div>` elements with the corresponding Kickoff class.

## Example
```
import React from 'react'
import { Column, Grid } from 'kickoff-react'

const ExampleGrid = () => <Grid gutter='gutter' stack='mid'>
  <Column span={3}>
    ...
  </Column>
  <Column span={3}>
    ...
  </Column>
  <Column span={3}>
    ...
  </Column>
  <Column span={3}>
    ...
  </Column>
</Grid>

export default ExampleGrid
```

![](https://raw.githubusercontent.com/tmwagency/TMW-frontend-guidelines/master/images/javascript/Kickoff-React.png)