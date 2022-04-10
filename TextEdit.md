# TextEdit

This is the where all the text input is handled.

It is very easy to get started. 

Import the module: `from text import TextEdit`

Create an instance: `input = TextEdit()`

And render and update the instance: `input.render()` and `input.update()`


### TextEdit(x, y, width, height, color, show, focus, text, font, size, spacing, fontcolor, blink, syntaxhighlight)

- *x* and *y* are the top left corner of the rectangle that represents the inputbox these are by default 0, 0
- *width* and *height* of the inputbox are by default 600, 600
- *color* is the background color of the inputbox it is (255, 255, 255) by default
- *show* will change whether the input box is shown or not. It is `True` by default.
- *focus* = `True` will take in input, otherwise it will not. It is `True` by default
- *text* is a list of strings representing the text to be displayed. `\n` should be truncated. This is `None` by default
- *font* is the relative path of a font file from the program. If not specified it defaults to Courier New. ONLY SUPPLY FIXED WIDTH FONTS
- *size* is the size of the font. Defaults to 13
- *spacing* is the spacing of pixels between lines and defaults to 3
- *fontcolor*, a tuple specifying the color of the font. Defaults to (0, 0, 0)
- *blink* is the time it takes for the cursor to blink. Defaults to 20
- *syntaxhighlight* sets syntax highlighting on or off. `True` by default. Currently only supporting python syntax highlighting and is not fully stable.

### TextEdit.render()
- renders the text and cursor

### TextEdit.update()
- Gets keypresses and mouseclicks

### TextEdit.colorSyntax(text)
 - *text* is a single line of text without a `\n`
 - This returns a list containing tuples of words and their respective syntax highlighted colors. Do not call this function.

### TextEdit.resizeToDisplay()
 - The width and height of the inputbox automatically resize to fit the display surface.