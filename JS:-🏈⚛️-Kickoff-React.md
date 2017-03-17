# Kickoff React

- [GitHub](https://github.com/trykickoff/kickoff-react)

**Kickoff React** is a simple set of functional React components which can be used as syntactic sugar for Kickoff markup in React components.

In other words; it renders sensibly-named `<div>` elements with the corresponding Kickoff class.

## Example
```
import React from 'react'
import { Column, Grid } from 'kickoff-react'

const ExampleGrid = () => <div>
  <Grid gutter='gutter' stack='mid'>
    <Column span={3}>
      <img src='http://farm5.staticflickr.com/4119/4851237770_cfac73865d_z.jpg' role='presentation' />
      <p>Far far away, behind the word mountains, far from the countries Vokalia and Consonantia, there live the blind texts.</p>
    </Column>
    <Column span={3}>
      <img src='http://farm5.staticflickr.com/4094/4850604091_63fca411ab_z.jpg' role='presentation' />
    </Column>
    <Column span={3}>
      <img src='http://farm5.staticflickr.com/4119/4851237770_cfac73865d_z.jpg' role='presentation' />
      <p>Far far away, behind the word mountains, far from the countries Vokalia and Consonantia, there live the blind texts.</p>
    </Column>
    <Column span={3}>
      <img src='http://farm5.staticflickr.com/4119/4851237770_cfac73865d_z.jpg' role='presentation' />
      <p>Far far away, behind the word mountains, far from the countries Vokalia and Consonantia, there live the blind texts.</p>
    </Column>
  </Grid>
</div>

export default ExampleGrid
```