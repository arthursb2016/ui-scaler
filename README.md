# ui-scaler

Consistent UI on any screen.

ui-scaler keeps designs consistent and speeds up development by scaling the webpage sizing styles.

- It removes the need for sizing media queries and clamps
- It works with any project that uses the **rem** unit
- It respects web accessibility
- Set it up with a single function call.

In practice:

- Build the interface once for desktop (landscape) and it will look consistent across all desktop resolutions;
- Adjust the interface once for mobile (portrait) and it will look consistent across all mobile resolutions.

## Demo

![ui-scaler demo](https://lnx-tech.atl1.cdn.digitaloceanspaces.com/open-source/ui-scaler/demos/coffee-shop-ui-scaler-demo.gif)

## Best use cases

- Kiosks, digital signage, and TV apps
- Browser games and interactive canvases
- Dashboards and control panels
- Marketing and landing pages
- Full-width base layout applications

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
