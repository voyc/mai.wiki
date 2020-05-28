# object model

every class is a global singleton

Specialists
* voyc.sam
* voyc.lee - public methods drill() and respond() called by Sam
* voyc.noam - public methods parse...() used by sam, editor, story
* voyc.sengen - sentence generator, used within noam
* voyc.numgen - number generator, used within noam
         
Data Model
* voyc.story - used by sam and storyview
* voyc.dictionary
* voyc.alphabet
* voyc.vocab - represent user's vocabulary, used by Lee and Noam
* voyc.grammar
* voyc.translit
* voyc.vowelpatterns

View
* voyc.storyview - drives storyview, list, insert, view
* voyc.editor - drives editor page
* voyc.chat - drives the chat window on the home page, used by sam and lee
* voyc.keyboard2

Controller
* voyc.mai - starting point.  instantiated on windows.load event
* voyc.view - drives home page, left-nav, settings-dropdown
* voyc.browserhistory - public method nav() called by mai, storyview, sam, editor, view

Utilities
* voyc.observer - called by sam, view, story, vocab, dictionary
* voyc.comm - called by the four "model classes"
* voyc.speech - public method speak() called by Sam and Editor

User Management
* voyc.user
* voyc.account
* voyc.accountview

Instantiation

Mai instantiates Chat
Mai instantiates Sam and passes Chat to Sam
Sam instantiates Lee and passes Chat to Lee

Instantiated by Mai
       // instantiate object model
        voyc.comm = new voyc.Comm(url, 'mcomm', 2, true);
        voyc.observer = new voyc.Observer();
        voyc.view = new voyc.View();
        voyc.alphabet = new voyc.Alphabet();
        new voyc.User();
        new voyc.Account();
        new voyc.AccountView();
        this.chat = new voyc.Chat();
        this.chat.setup(document.getElementById('chatcontainer'));
        this.sam = new voyc.Sam(this.chat);

        // set drawPage method as the callback in BrowserHistory object
        voyc.browserhistory = new voyc.BrowserHistory('name', function(pageid) {
  
Instantiated by Sam
        this.chat = chat;
        voyc.vocab = new voyc.Vocab();
        voyc.dictionary = new voyc.Dictionary();
        voyc.sengen = new voyc.SenGen(voyc.vocab);
        this.lee = new voyc.Lee(this.chat);
        this.speech = new voyc.Speech();

        // these two should be instantiated in mai, sam should be reserved to home page
        // noam also
        voyc.editor = new voyc.Editor(voyc.$('editor'));
        voyc.storyview = new voyc.StoryView(voyc.$('storyview'));
        voyc.story = new voyc.Story();

