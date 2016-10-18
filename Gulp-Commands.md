We use Gulp as our task runner. There are some basic tasks defined but these can be easily extended by changing the `gulpfile.js`. Browsersync also works as a server for your devices. More info can be found on the [browsersync site](http://www.browsersync.io/).

## Settings
All gulp tasks are defined by global settings which you can find in the [_config.js](https://github.com/getchopstick/chopstick-boilerplate/blob/master/_gulp/config.js) file

## Gulp commands
- `gulp`: default task, compiles everything just once
- `gulp watch`: compiles everything, starts a browsersync server and watches for changes
- `gulp scss`: preprocesses and autoprefixes the `.scss` 
- `gulp test`: lints your `.scss` files according to the settings in the `lint.yml` file
- `gulp js`: concatenates all `.js` files specified in the `_config.js` file
- `gulp compressjs`: compresses all `.js` files specified in the `_config.js` file
- `gulp symbols`: combines all `.svg`files in the `_artwork/symbols/ù folder into an `svg-symbols.svg` file in `img/svg/`
- `gulp dependencies`: copies all `node dependencies` into the `vendor` folder