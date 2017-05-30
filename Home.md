## Recipes
A collection of "recipes" that can be applied to your [Init file](http://flight-manual.atom.io/hacking-atom/sections/the-init-file/) to get extended functionality.

> **NOTE**
>
> Code snippets below use [`adviseBefore` from the `underscore-plus` library](https://github.com/atom/underscore-plus/blob/130913c/src/underscore-plus.coffee#L57-L61). You may want to insert it manually into your Init file:
>
> ```coffee
> adviseBefore = (object, methodName, advice) ->
>   original = object[methodName]
>   object[methodName] = (args...) ->
>     unless advice.apply(this, args) == false
>       original.apply(this, args)
> ```

- [Pad selection](#pad-selection)
- [Automatically pad brackets](#automatically-pad-brackets)

#### Pad selection
Created by [phyllisstein](https://github.com/phyllisstein).

`{|foo|}` + <kbd>Space</kbd> yields `{| foo |}`

<sup>`|` indicates selection range</sup>

```coffee
atom.workspace.observeTextEditors (editor) ->
  PAIR_REGEXP = /^([\{\[\(])(.*?)([\}\]\)])$/

  wrapSelectionWithPadding = (text) ->
    return true unless text is ' '

    didMutate = false

    editor.mutateSelectedText (selection) ->
      return if selection.isEmpty() or !selection.isSingleScreenLine()

      selectedRange = selection.getBufferRange()
      selectedRange.end.column += 1
      selectedRange.start.column -= 1

      toPad = editor.getTextInBufferRange(selectedRange)

      if toPad = PAIR_REGEXP.exec(toPad)
        padded = " #{toPad[2]} "
        selection.insertText(padded, { select: true })
        didMutate = true

    return !didMutate

  adviseBefore(editor, 'insertText', wrapSelectionWithPadding)
```

#### Automatically pad brackets
<kbd>{</kbd> yields `{ | }`

<sup>`|` indicates cursor position</sup>

```coffee
atom.workspace.observeTextEditors (editor) ->
  paddableCharacters =
    '(': ')'
    '[': ']'
    '{': '}'

  addPaddingToBrackets = (text) ->
    closingCharacter = paddableCharacters[text]
    return true unless closingCharacter

    editor.insertText("#{text}  #{closingCharacter}")
    editor.moveLeft(2)

    false

  adviseBefore(editor, 'insertText', addPaddingToBrackets)
```