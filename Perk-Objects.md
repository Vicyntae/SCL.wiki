Perk objects are the primary mechanism for distributing permanent abilities to actors based on conditions, as well as displaying these abilities' descriptions and requirements within SCL's menus.

## TO CREATE A NEW PERK
1. Create a new script extending SCLPerkBase.
2. Attach the script to a reference alias in a quest. It does not matter whether the alias actually has anything in it.

And That's It!

## ACTUALLY ADDING INFORMATION TO YOUR PERK
1. The name of the reference alias will be the key that the perk will stored and thus how it is called within scripts. Name it something unique and descriptive, preferably with a prefix identifying the source mod.
2. There are a couple of properties that need to be filled in on the script itself.
    * Name (String): How the perk will be referred to as a whole within menus.
    * Description (String[]): A list describing what each level of the perk actually does. The indexes of the array directly correspond to perk levels ([1] refers to level 1). [0] will be used to describe the perk as a whole, so use a general description
    * Requirements (String[]): A list describing what is required to obtain each level of the perk. The indexes of the array directly correspond to perk levels ([1] refers to level 1). [0] is not used, so put "No Requirements".
    * AbilityArray (Spell[]): A list of spells corresponding to each level of the perk. The size of the description and requirements array should match the size of this array. Except for [0], which should always be empty, each index must be filled with a ability spell, which will be added to the actor when the perk is taken. THESE SPELLS ARE USED TO DETERMINE THE CURRENT PERK RANK. MAKE SURE THEY STAY ON THE ACTOR.
3. Functions on the perk base that should be overwritten:
    * Setup(): This function is called after the perk is initialized. Use it how you like.
    * reloadMaintenance(): This function is called on every game reload for mod event maintenence OR to add in changes following mod updates.
    * Bool canTake(Actor akTarget, Int aiPerkLevel, Bool abOverride, Int aiTargetdata = 0): This is called whenever a script needs to know if the actor can take a particular level of a perk. Gather the information you need, and see if it fulfills the conditions you laid out, and return true or false. akTarget is the targeted actor, aiPerklevel is the level of the perk that is being checked. abOverride is used to override the requirements of the perk. This is usually done for debugging or speed purposes. You can ignore it, but it's better not to. In general, put this at the start of the function to fulfill it:

  If abOverride && aiPerkLevel >= 1 && aiPerkLevel <= AbilityArray.Length - 1

    Return True

  EndIf

aiTargetdata is an optional time-saving parameter for if the script is already doing things with the actor, saving you the time of getting the actordata. Be prepared if this isn't present! Use getData() on the SCLibrary script to automatically check if it's there, or just do it yourself in the function.
    * Bool takePerk(Actor akTarget, Bool abOverride, Int aiTargetdata): takes the perk for the actor. Automatically takes the next perk inline. Only overwrite if you need to do extra things when giving the perk, otherwise its fine on its own.
   * Bool isKnown(Actor akTarget): Checks if the perk will actually show up in perk menus. If conditions need to be filled before the player can see it, put them here. The actor is usually the currently selected actor, you probably want to focus on the player.

That's it! All the information you put in will be displayed automatically with the other perks added!

KEEP IN MIND: These perks do not actually do anything in of themselves. _You_ have to implement them.