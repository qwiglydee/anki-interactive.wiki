# InteractiveAnki 

This is about a set of card templates (models) with features to interactively enter answers and then receive visual feedback. 

The package is intended to enable creating various types of exercises commonly found in many language courses.

The features are: typing answer in input field, typing missing words right inside a text, selecting words or answers from list of options, placing words in proper order.

## General workflow

![workflow screenshots](https://github.com/qwiglydee/anki-interactive/blob/master/screenshots/overview.png) 

1. On the front side of a card you see some sort of question, just as usual. (But it looks so neat that you can't resist touching it. :blush:)
2. You touch a cloze to activate, and then it becomes editable and some other interactive stuff like choices or chips may appear. You type in your answer, or using stuff to enter it, and then submit your answer.
3. On the back side you see ground truth with highlights:
    * if you answer correctly, you see it green
    * if you answer incorrectly, you see correct answer in yellow-ish
    * if you skip entering answer, you just see the correct answers without special highlights
4. You can click yellow highlight to see what you typed and compare.

## Use cases

* [[Basic|uc-basic]] - just question and answer
* [[Choices|uc-choices]] - choosing one or more answers from list of choices
* [[Cloze type|uc-cloze-type]] - typing in missed words or changing already inserted words
* [[Cloze choices|uc-cloze-choices]] - selecting words to insert, optionally changing them
* [[Completion|uc-complete]] - completing sentences with one of listed options
* [[Ordering|uc-ordering]] - putting words in proper order

## Models

* [[InteractiveBase|model-base]]
* [[InteractiveChoice|model-choice]]
* [[InteractiveCloze|model-cloze]]
* [[InteractiveComplete|model-complete]]
* [[InteractiveOrder|model-order]]

## Fields

* [[Header|field-header]]
* [[Intro|field-intro]]
* [[Cover|field-cover]]
* [[Instruction|field-instruction]]
* [[Explanation|field-explanation]]
* [[Reference|field-reference]]
* [[Question|field-question]]
* [[Answer|field-answer]]
* [[Choices|field-choices]]
* [[Text|field-text]]
* [[Words|field-words]]
