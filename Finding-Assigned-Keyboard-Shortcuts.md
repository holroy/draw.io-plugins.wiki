**Warning:** This procedure requires you to be familiar with coding and the developer tools available to modern browser. 

Open up the javascript console within your browser, and find the javascript _Console_. In chrome this is typical found using _Menu > Tools > Developer Tools_, and here you need to traverse a javascript object:

* Execute the following: `Draw.valueOf()`
* Traverse to: _Object > loadPlugin > <function scope> > ui > keyHandler_
* Here you find different subobjects related to the different combination of modifiers which are available:
  * _controlShiftKeys_
  * _shiftKeys_
  * _controlKeys_
  * _normalKeys_
* Within each of these you see the key code of the mapped key


## Parameters of `ui.keyHandler.bindAction()`

First parameter is the key code. See [javascript key codes](http://www.javascriptkeycode.com/) for some reference codes, and to press a key and get the key code of that key.

The third parameter is the action you want executed (see [[Add action|Add-Action]]), and note that the shortcut key added to the action is just for presentation. 

The second and fourth parameter are to indicate if the <kbd>ctrl</kbd> or <kbd>Shift</kbd> modifiers are to be used. A value of `!0` requires that modifier, whilst `!1` indicates it isn't used.  

    ui.keyHandler.bindAction(65, !0, "andAction")         # Ctrl+A
    ui.keyHandler.bindAction(66, !0, "anotherAction", !0) # Ctrl+Shift+B
    ui.keyHandler.bindAction(67, !1, "bitesAction")       # C
    ui.keyHandler.bindAction(112, !1, "theDustAction")    # F1