## Recipes
A collection of "recipes" that can be applied to your [Init file](http://flight-manual.atom.io/hacking-atom/sections/the-init-file/) to get extended functionality.

<!-- - [Pad selection](#pad-selection) -->

#### Pad selection
Created by [phyllisstein](https://github.com/phyllisstein).

`{|foo|}` + <kbd>Space</kbd> yields `{| foo |}`

<sup>`|` indicates selection range</sup>

```js
'use babel';

import _ from 'underscore-plus'

const PAIR_REGEXP = /^([\{\[\(])(.*?)([\}\]\)])$/

atom.workspace.observeTextEditors(editor => {
  const wrapSelectionWithPadding = (text, options) => {
    if (text !== ' ') return true

    let didMutate = false

    editor.mutateSelectedText(selection => {
      if (selection.isEmpty() || !selection.isSingleScreenLine()) return

      let selectedRange = selection.getBufferRange()
      selectedRange.end.column += 1
      selectedRange.start.column -= 1

      let toPad = editor.getTextInBufferRange(selectedRange)

      if (toPad = PAIR_REGEXP.exec(toPad)) {
        const padded = ` ${ toPad[2] } `
        selection.insertText(padded, { select: true })
        didMutate = true
      }
    })

    return !didMutate
  }

  _.adviseBefore(editor, 'insertText', wrapSelectionWithPadding)
})
```