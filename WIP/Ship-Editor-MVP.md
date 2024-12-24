### Edit state
Since mouse has to have several states: selection mode, area selection mode, paint mode, pan mode, drag and drop mode - this looks like FSM.

We can use UINTERFACE for that base state class.

We can store current state as variable in blueprint, pass events in blueprint to  current state, and have a return value of new state.

Well we need to separate mouse press mouse hold and mouse release as inputs. In case of selection mode, when we click on placed element we should not select it immideatly, instead we need to wait for - if user holds, than we grab it. If user moves mouse that we box select stuff... I.e. we actually select stuff on mouse release. That means that parts can be highlighted but not yet selected selected.

What that means, is that we need to store if we had mouse pressed - to store initial coordinates for box selection and e.t.c.

Should we have a separate state instead? Selection - mouse clicked? Selection mouse clicked over part? What about case when user pans using keyboard while holding mouse?

If go down full - then we need states: mouse selection -> mouse selection hold -> mouse grab | mouse selection

What should be state object, and what can be just a variable in that state? In prefect world state is constant.

What is the state name we are talking about? User input context? Input state? Editor input state? Editor state? Edit state? State vs mode? State.

Wait, we need to accommodate controller support, use enhanced input - i.e. in edit state input should not  be "mouse click" but some form of input action!

May be some state can be left out - like hold? Or more specifically it should NOT, because just like "mouse" - "hold" is too specific!

How would drag and drop would work with controller?

Ha! Here it is - we need to focus on objective - it is not about drag and drop, it tweaking placed element position - instead of going full cycle - delete, select, paint, escape - we shorten it to drag and drop.

If mouse click is not input, but action is an input, the select part should be an action? But select part is triggered by click on a button in ui, how come ti will be an action? Aren't actions in unreal limited in context to what you press?

Well actually actions in UE have a trigger state, and can represent start, ongoing and finish events, i.e. directly map to specific inputs just under different name!

How do we implement controller support in editor? If we just have cursor, and then panel to click on - that will just like mouse, but it is lame. Better will be some kind of popup menu to select stuff instead of moving your cursor to panel.

I.e. cursor state is kind of separate from edit state.

Can we wrap cursor state in UE input actions? Would be great.

I.e. for controller only we will have input action to open up selection wheel.

For mouse we will have click\hold\release actions, but their state will be processed by separate class that will server as input to edit state FSM?

Should be this mouse state be encapsulated inside edit state? That will mean that edit state is aware of mouse, should we avoid that? On plus side, that state is relevant to selection mode only?

So we have 3 options:
Mouse hold state is
 * separate from edit state
 * encapsulated in the edit state
 * represented by multiple edit states

Well only first one makes sense - because other wise it implies that you can mix inputs should handle that, which is not true.

Right angle to look at this is not form FSM point of view but from state - point of view. Edit state is clearly separate - you should not mix it is mouse state.

### Undo
Should we have and undo?? Does KSP has undo? Yeaaa it does. Start of drag  is recorded as state you can return to, which is kind of lame. And there is redo.

Well, we can have wrap each change to the ship design as an command object that can both be applied and undone. Like really simple - add object, remove object, and crucially - move object, so you can undo your drag and drop in one go, unlike the KSP )

So, undo and command patter are separate from edit state. But edit state finally creates those commands. 


### MVP
Keyboard, mouse and gamepad buttons icons
https://thoseawesomeguys.com/prompts/ 

Still MVP needs to be done first.

So, this edit state I have, does belongs to view or to the model? To the game or the ui?

So pure ui vs pure game is simple. Game does not know about ui, ui does not know about the game, initialization just binds events together. Perfect.

But what if we have some thing more complicated involving user input and ui - like drag and drop. Drag and drop sure knows about ui.
Still does not know a shit about game actually.

Well if our edit state is a ui - then it should live in the screen. Which ok, i suppose.

Then we need actual blue print code that is not a ui. What its functions should be?

* Saving and loading.
* Structural post processing.
* Undo
* Rendering the ship
* Calculating stats

That shit can not live in the screen, so we need some kind of system for it.
Here is the shit that bothers me.
Do we need an instance of editor system in game?
Yea.
All the time?
No.
It needs special level.
Yea.
Almost like game mode. Or maybe a lyras "experience"?
https://x157.github.io/UE5/LyraStarterGame/Experience/

Yea... Kind of. Can we do away with game mode?

Yea, game mode can be associated with level.

Nice, now game part can be totaly in c++ - with no hints of blueprint support.

Some intermediate layer that uses it and exposes to blue prints, that are used by widgets.

Game mode manages our ship editor - class that wraps ship editor format. You can add modules to it at discrete coordiantes, it can undo\redo, you can delete modules etc.

Game mode creates ui for ship editor as well and binds them together. Editor ui widget stores current edit state. Game mode can actually be a middle man in all of communication between ui and editor. Its not even and editor per se it a ... Fuck blueprint is a bad name. ShipPlan. Here is the object we need.
Then save load of ship plan is actually up to game mode.

So we have lyras stack system.
Editor UI should be pushed to some of those stacks, but how exactly do you do that?
UAsyncAction_PushContentToLayerForPlayer
Works, nice.
But you can click throug blur... Thats not good? Fixed tab to close zone.
Another issue - mouse state is kept in dialog window. 
That is not good

  But what about our mvp?
  What else do we need?
	  We need object placement by click.

What I am bothered is that I do not understand how to fit all of that in part browser:

* Category filter - checkbox list
* Perk filter - checkbox list
* Sorting
	* cobmobx + direction button
	* table with header sort... + filter?
		* We have no space for that

And what is worst - it is not controller friendly at all.
What if I can comeup with interface that is gamepad friendly? 
Maybe I should build one, and only one version of module selection flow.

Perfect mouse UX is just list of buttons. If they do not fit to screen, add scroll. All the filters may be unnecessary if you do not have that much parts.

Perfect gamepad UX?
You do not need to do different ui element for it, you can just open panel by button press.
Part selection is by one cardinal movement up and down in a list - left\right + x, circle - hide entire panel
Part list if filtered simultaneously by two other filters
	Category and perks both apply immediately on selections. Both support forward and backward movements - shoulder pads and up/down
	You can pin categories and perks with 2 additional buttons (triggers). Each filter has 3 states minimum - off, include perk, exclude perk.
	Sorting is 2 another buttons - ~~cycle stats for sorting~~ open dialog box and use up/down to select sorting by, and another button to inverse direction of sort (square, triangle) 

Since 2 cardinal directions are horizontal - part list has to be horizontal.
Category list should be vertical, bottom left corner. Part list horizontal, bottom part of the screen, and perks filter and sorting panel about part list, horizontally as well.
Part browser can be hidden\shown. 
So, does common UI has some kind of grid, or list? Or selected state support? Lets look at the lyra

So there is a widget, that can has selected index, in the list of options. Stupid me. It does not store index of selected item, why would it? They display options, it just iterates over all available options and highlights one selected.
I.e. it is not a control - just  display.
W_EnumOptionsExtension
	W_EnumOptionDetails
		Event Graph
			SetupEntry(selected index)
				UMaterialInstanceDynamic::SetScalarParameterValue(Hover_Animate 1) -> Is this for hover, or selction?

Lets look at control for option changing: 
W_SettingsListEntry_Discrete(UGameSettingListEntrySetting_Discrete) it is a compound component just like dialog is, with binding to sub widgets that to be defined in BP
Well UGameSettingListEntrySetting_Discrete is tightly coupled to UGameSettingValue - I.e. it does not offer that much insight on how to do such ui controls.

But now I have an idea:

But first - question about focus:
When I use a game pad to open ship part selector - I want other controls to hide - that we can do, and preferably dim - that I am not sure if possible.
There is a second step - we can open sorting combobox - we can not hide anything here... And steam big picture does use dim in such case. Works nicely. We may be forced to do some highlighting.
So, question is does common ui supports highlighting? Lets look at lyra?

ShipPartPicker is a control that is specific and knows a lot about its context, but is uses generic controls, that do not know anything about ship parts:
- Control for filter switch - x2
- Control for part list - hopefully something stock entirely
- Control for sort setting, and button for switching sort direction

Another important question - how to make slide out ui elements?
Wait wait, there is anchors! That is exactly what I need!
So what do you do - anchor widget to the left bottom  corner, and set its alignment so its always at the corner. Hiding and showing can be done via built in animation tool of that alignment field. 

So for part browser I decided to use list views.
They spawn widgets - which is exactly what I want.
But for some reason - list entries did not show up as option in list view.
Looks like list entry has to do some work:
https://forums.unrealengine.com/t/quick-start-guide-to-list-view-widget/738161

What I do not know: why does hi creates "structure" and "object" in list view example? Are they necessary? Are they proper way to work with lists?
Does lyra uses list view as well for options? They did not use any "object" and "structure" did they?

SetListItems in c++ is how lyra populates the list. That's obviously what I have to use - there is no option to do it via BP, since there is only one by one element method. Which is dumb, since I will regenerate entire list by filters.
That means that I need to create part browser class, so I can put that code there, same way as lyra did with UGameSettingsPanel.

So question is - do you really need an  object to populate list view? Are options an objects? Obviously yes.

I have my part browser, but it actually has no content.
In need category list, filter list and part list to be actual objects. It is not required for MVP though.
I can go simply with button I have and work on part placement...
Lets add button handler. How it is done in Lyra settings?
Ok, so list view has a set of objects to represent, then it decides how many exactly are visible on the screen, and creates for them corresponding entries. Then via IUserObjectListEntry interface it informs each entry widget what objects it has to display.
So that is up to entry to display correct stuff.
Well that means that you need to cast objects in the widget? Yes.

Lets dig into button - why does it change its looks when you click it? Nothing makes sense here. I did not describe any handling of clik, but button obviously does some thing. And more importantly, how exactly did I handled click in bp?
Well it continues to work, Its just this weird background disappears, which I do not understand  - where it comes from? Some strange style interaction thing.
So here is the question, how do we exactly supposed to handle button click in a proper way?
Why am I asking? Well there is this...
Scratch that, input in the button settings is actually not something that happens when you press the button, but instead a action that can trigger this button = like  instead of pressing it with mouse, you press a gamepad button.

So then - I can write a BP script that handles button push, but even then, I need some event/interface to pass message through, because button should not know a shit about ship building process!
What option do I have?
- Literally a function in game mode - part selected. Good enough?
- Some fancy ... what the name of it? [[Dlegates]]
- Or, use interfaces...??
Main question is, what is the cost of calling game mode function in blueprint?
Game mode is always there, loaded, and loaded first? So no problem of any kind? Especially for gui? Because its loaded all the time to?
This discussion kind of confirms my understanding: https://www.reddit.com/r/unrealengine/comments/1dtvk2i/comment/lbc8xce/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button, casing is hard references between assets, that makes them load together, which is especially bad if asset is not singleton.

So, I actually have click, and have my edit state react to it.
Do I really need an edit state?
Lets go with the edit state, that adds a lot to the research.

So now because I do have an edit state, I can treat click on the field as different types of interaction.

Finally the question - how do we do our edit field?
So question is - what is part - a widget or an actor?
Answer is - on how to render blue print stuff?
That is actually what I need to look into next!







