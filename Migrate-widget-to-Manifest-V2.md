## Why?

Because 'externals' are now supported!
This allows you to keep the widget bundle size small(er) and depend on modules (dependencies) loaded centrally by the Widget Board solution.

## Is it necessary?

No, V1 is still supported. It's just that you're missing out on some optimizations.

## How?
You can either follow the instructions in option 1 or check out what changed yourself by following the steps in option 2.

### Option 1: Minimal path to V2

- Install latest version of `@ichicraft/widgets-widget-base` dependency, this adds support for new properties `manifestVersion` and `externals` to the `manifest.config.ts` file.

- Update `config\manifest.config.ts`
  - Add key-value `manifestVersion: 2` to configuration, this tells the Widget Board to use new loader with support for externals.
  - (optional but recommended) Add property `externals` to configuration and point dependencies to CDN module location

### Option 2: Manually compare

- Download the latest version of the Yeoman widget generator ([v 1.3.0](https://www.npmjs.com/package/@ichicraft/generator-widgets))
- Create a new widget using the generator, this will be a 'V2' widget
- Compare this to your V1 widget and see what's new/updated