# ui-scaler

Consistent UI on any screen.

ui-scaler keeps designs consistent and speeds up development. Build your interface at a single resolution and it scales your `sizes`, `paddings`, `margins`, `font-sizes` and more across all screen resolutions.

It removes the need for sizing media queries, works with any framework that uses the **rem unit**, and respects web accessibility. Set it up with a single function call.

In practice:

- Build the interface once for desktop (landscape) and it will look consistent across all desktop resolutions;
- Adjust the interface once for mobile (portrait) and it will look consistent across all mobile resolutions.

## Demo

![ui-scaler demo](https://lnx-tech.atl1.cdn.digitaloceanspaces.com/open-source/ui-scaler/demos/coffee-shop-ui-scaler-demo.gif)

## Usage

Install the package:

```bash
npm i ui-scaler
```

Then call it in your app entry point:

```JavaScript
import scaleUI from 'ui-scaler'

scaleUI()
```

Options can be passed as a single object, for example `scaleUI({ baseFontSize: 14 })`.

## More information

Visit the official website: [uiscaler.com](https://uiscaler.com)

There you will find:

- Demo
- Installation examples
- SSR guidance
- Configuration options
- Changelog
