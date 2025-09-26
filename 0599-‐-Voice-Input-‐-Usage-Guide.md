# Voice Input
**SO Platform** supports voice input in many of its screens where a text needs to be typed in. It is automatically enabled in places where multi-line text input is required. A mic icon appears in those fields on the right side of the input field and it will turn into recording mode when the field is focused. When the recording mode is on, the mic icon will change to a red-colored recording symbol.

When the recording mode is own, you can utter your text in English (by default, this is the configured language) and it will be converted into text. The resulting text will appear on the field at the cursor position as if you typed it in and the cursor will be re-positioned accordingly.

Even in the voice input mode, you can manually move the cursor around or fix typos etc. as usual. However, when you utter your input, it will always get inserted at the current cursor position.

While inputting text via voice, you may want to input one more paragraphs with proper punctuation. It is done by uttering commands while doing the input.

While you utter your sentences, you pause in between as if you are dictating to a secretary so that you can see the correctness of the displayed text. If you use certain short phrases, it will be considered as commands and instead of inserting that as text, it will interpret the command. Following are the supported commands:

* **delete** - Deletes the last word at the cursor position.
* **next**, **next sentence** - Starts the next sentence. A full stop is inserted at the current position if needed.
* **next para**, **next paragraph** - Starts the next paragraph. A full stop is inserted at the current position if needed.
* **comma** - Inserts a comma at the cursor position.
* **question**, **question mark** - Inserts a **?** at the cursor position.
* **hash** - Inserts a **#** at the cursor position.
* **ampersand** - Inserts a **&** and a space at the cursor position.
* **percentage** - Inserts a **%** and a space at the cursor position.
* **go right**, **go left**, **go start**, **go end** - Moves the cursor accordingly.

If you don't want voice input while entering text in a specific field, you can click on the mic icon to turn off recording in that field. It can be turned on again by clicking it again.
