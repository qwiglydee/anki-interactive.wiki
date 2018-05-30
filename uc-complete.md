# Completion card

This is exercise of kind "complete the sentence". Basically, it is the same as [[cloze with choices|uc-cloze-choices]], but the insertions are long and rendered as a menu.

![](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/compl.png)

Front side contains a text with one ore more missing fragments, and a list of options to fill them.

You activate a cloze and select the fragment from the menu to fill it.

Back side shows full text as usual.

# Creating

The card is created from [[InteractiveComplete|model-complete]] model. Text and missing fragments are formatted in [[Text|field-text]] field the same way as for [[normal cloze|uc-cloze-type]].

Put the choices into [[Choices|field-choices]] field, separated with `|`.

When you have several clozes in the text (either with the same or different numbers for separate cards) - the list of choices is the same for all of them.