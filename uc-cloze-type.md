# Cloze card with typing

This is a traditional cloze deletion exercise. It can be in two forms: either with bare typing or with already placed words to put them in proper form.

![](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/cloze.png)
![](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/cloze_e.png)

Front side contains a text with one or more clozes - missing words. The clozes may contains some placeholders, or they may contain required words in initial form.   

You activate a cloze and type your insertion into it.

Back side shows full text and highlights whether you are correct.

# Creating

The card is created from [[InteractiveCloze|model-cloze]] model. 

Put text into [[Text|field-text]] field with standard anki syntax for this: `{{c1::correct word::placeholder}}`. To turn placeholder into editable word, prefix it with `~` like `{{c1::learning::~learn}}`. A correct word may contain alternatives, indicated by `/`: `We {{c1::are learning / 're learning}} languages`. 
