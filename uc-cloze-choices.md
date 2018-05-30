# Cloze card with choices

This is variation of cloze deletion exercise when instead of typing you select words from provided list. A variation is possible when you select a word and then edit it in place.

![](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/cloze_c.png)

Front side contains a text with one or more clozes, as usual.

When you activate a cloze you see a bunch of words you may insert. If it is editable you may change it in text.

Back side shows full text and highlights whether you are correct.

# Creation 

The card is created from the same [[InteractiveCloze|model-cloze]] model as [[normal cloze|uc-cloze-type]] note.

To provide choices put them into [[Words|field-words]] field separated by `|`. To make words editable add `~` into cloze markup in text, either with placeholder or without it: `the {{c1::active::~}} recall`.

When you have several clozes in the text (either with the same or different numbers for separate cards) - the list of words is the same for all of them.