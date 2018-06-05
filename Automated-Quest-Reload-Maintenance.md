Internal system used to ensure all quests are able to register for ModEvents and other things whenever the game reloads

* Really simple. Instead of adding a reference alias that attaches to the player and actives maintenance functions on the quest itself, this adds the quest to a list that runs "GetStage()" on every reload.
* Just call SCLibrary.addToReloadList() and plug in whatever quest you want the signal to be sent. Most cases you want to use the "Self" variable.
* Then create a new GetStage function and do whatever needs to be done inside it, and return Parent.Getstage()
