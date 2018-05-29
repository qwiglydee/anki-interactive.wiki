# Choices card

It has question and a list of answers to select.

![](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/choice.png)

Front side contains a question and a menu of answers.

You select correct answers.

Back side shows all correct answers selected and highlights them.

# Creating

The card is created from [[InteractiveChoice|model-choice]] model. Put the question into [[Question|field-question]] field. 

Put choices into [[Choices|field-choices]] field as `|`-seperated items and prepend correct items with `+` (or incorrect with `-`).
