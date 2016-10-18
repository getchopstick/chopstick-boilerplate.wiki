Chopstick Boilerplate uses svg-symbols. More information about this technique can be found [here](https://css-tricks.com/svg-symbol-good-choice-icons/). 

## Workflow
- draw your icons in the `_artwork/icons.sketch` file
- export as svg and put them in `_artwork/symbols/`
- run `gulp symbols` or make sure the `gulp watch` is running
- reference the symbol by using this snippet `{% include atom.symbol.html value='icon-name' class='' %}` (the class variable is optional and can be used for e.g. making icons bigger)
- the svg will be included and the color and font size will adapt to the parent item