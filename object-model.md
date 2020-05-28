# object model

every class is a global singleton

Specialists
* voyc.sam
* voyc.lee - controlled by sam
* voyc.noam
* voyc.sengen
* voyc.numgen
         
Data Model
* voyc.story - instantiated by sam, used by sam and storyview, calls noam
* voyc.dictionary
* voyc.alphabet
* voyc.vocab
* voyc.grammar
* voyc.translit
* voyc.vowelpatterns
       
View
* voyc.storyview - drives storyview, list, insert, view
* voyc.editor - drives editor page
* voyc.view - drives home page, left-nav, settings-dropdown
* voyc.chat - drives the chat window on the home page, used by sam and lee
* voyc.speech
* voyc.keyboard2

Controller
* voyc.mai - starting point.  instantiated on windows.load event

Utilities
* voyc.browserhistory - nav() called by mai, storyview, sam, editor, view
* voyc.observer - called by sam, view, story, vocab, dictionary
* voyc.comm - called by the four "model classes"

User Management
* voyc.user
* voyc.account
* voyc.accountview

