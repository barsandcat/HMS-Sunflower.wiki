### Edit state
Since mouse has to have several states: selection mode, area selection mode, paint mode, pan mode, drag and drop mode - this looks like FSM.

We can use UINTERFACE for that base state class.

We can store current state as variable in blueprint, pass events in blueprint to  current state, and have a return value of new state.

Well we need to separate mouse press mouse hold and mouse release as inputs. In case of selection mode, when we click on placed element we should not select it immideatly, instead we need to wait for - if user holds, than we grab it. If user moves mouse that we box select stuff... I.e. we actually select stuff on mouse release. That means that parts can be highlighted but not yet selected selected.

What that means, is that we need to store if we had mouse pressed - to store intital coordinates for box selection and e.t.c.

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

How does this ui widget interacts with lyras like stack?

Well it should be below it.

Who then manages and creates lyras like stack?

How it is done in lyra?

Thats CommonGame code

- UCommonGameInstance: UGameInstance
- UGameUIManagerSubsystem
	- CurrentPolicy UGameUIPolicy
	    - LayoutClass UPrimaryGameLayout
	    - RootViewportLayouts FRootViewportLayoutInfo
		    - LocalPlayer
		    - RootLayout UPrimaryGameLayout

I.e. for local player new layout created by policy, witch in turn created by manager, which is a subsystem.

Try to use it in my game.
Objective try to show popup as in https://youtu.be/p_biHD6QZvA?si=qiWgZFcx_Dzj_Vr6
Well looks like UCommonMessagingSubsystem is stub. How it looks in lyra?
Just references to widgets and code that pushes them to stacks.
Where are actual widgets? Are they in plugin?
Wait, how do you setup blueprint properties of subsystem?? In ini file.
