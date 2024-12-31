
### Undo
Should we have and undo?? Does KSP has undo? Yeaaa it does. Start of drag  is recorded as state you can return to, which is kind of lame. And there is redo.

Well, we can have wrap each change to the ship design as an command object that can both be applied and undone. Like really simple - add object, remove object, and crucially - move object, so you can undo your drag and drop in one go, unlike the KSP )

So, undo and command patter are separate from edit state. But edit state finally creates those commands. 

### MVP
Keyboard, mouse and gamepad buttons icons
https://thoseawesomeguys.com/prompts/ 

Still MVP needs to be done first.

Here is the shit that bothers me.
Do we need an instance of editor system in game?

Yea... Kind of. Can we do away with game mode?
Yea, game mode can be associated with level.
Game mode has a lot of other responsibilities, better to let it be.

Fuck blueprint is a bad name. ShipPlan.

So we have lyras stack system.
Editor UI should be pushed to some of those stacks, but how exactly do you do that?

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
So what you do - anchor widget to the left bottom  corner, and set its alignment so its always at the corner. Hiding and showing can be done via built in animation tool of that alignment field. 

So for part browser I decided to use list views.
They spawn widgets - which is exactly what I want.
But for some reason - list entries did not show up as option in list view.
Looks like list entry has to do some work:
https://forums.unrealengine.com/t/quick-start-guide-to-list-view-widget/738161

What I do not know: why does he creates "structure" and "object" in list view example? Are they necessary? Are they proper way to work with lists?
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

Lets dig into button

So then - I can write a BP script that handles button push, but even then, I need some event/interface to pass message through, because button should not know a shit about ship building process!

So question is - what is part - a widget or an actor?
Answer is: we will render each part as set of meshes - 1 mesh per wall, 1 mesh per core, etc. So we need to drop meshes not widgets.
If we do drop meshes, the we need
- To detect coordinates of the click as if it is on the plane. I did this in 2d prototype. 
- Spawn the fucking cube )
- Snap it to the grid

About edit state:
selection mode, area selection mode, paint mode, pan mode, drag and drop mode -> not all of that needs to be one state

Edit state:
- Selection state - regular mouse cursor, default state, part browser is visible
- Painting state - preview of possible placement of part or group of parts, part browser is not visible
Into painting state:
- Select part in part browser
- Hold mouse over selected placed part or group of parts
- Copy input if selected part or group of parts
Into selection state:
- Escape, cancel or back input
- Place input 

Box selection is sub state available only in selection state.
Paning should work in both states safely.

Placing parts on top of each other:
- Do not let
- Allow to do it, but placed part is in invalid state - do not like it
- Allow to do it, but original part is deleted - that is easy option for mouse hold

Do you need a fsm if you have only 2 states?

All the rotation/flipping stuff should go into "Brush" object, which will abstract away our rotation/flipping and placing code. So if you have brush you are in paint state, thats it, you do not need FSM.

But I do need interface for UI - interface that will be like "Select brush", "Select part", "Rotate brush", "Can I place it?"
That actually sounds like model view model - https://miltoncandelero.github.io/unreal-viewmodel

And here is original documentation:
https://dev.epicgames.com/documentation/en-us/unreal-engine/umg-viewmodel-for-unreal-engine

There is quite a lot of flexibility in how to abuse viewmodels.
I do not want viewmodel to be extra layer for widget, no I want viewmodel to be an interface for UI in general not for specific widget.
Thant means that viewmodels represent objects and systems in game.
That means that widgets can not create viewmodels, viewmodels need to be created by corresponding object/system, and widget needs to find it.
For the editor, which should be only one, we can use global viewmodel. 

So for our shipyard we can use subsytem and global View model for ship yard created in c++

MVP - subsystem with view model

ui -> game: select brush
game -> ui: part list? some test value

How list view fits with view model?

Back to you, Steeve.
We need method SetBrush with parameter
Can I make a class that will be accepted as viewmodel field?
Well, what we need is brush id - something that UI will store internally and do not show?
So this is directly related to question of how to fill listview via view model.

We can skip this brush Id allthogeter for now? Or this is rather important? I can ask Misha for sure.

Lets go with the SetBrush as is for now.
Well we can actually just use susbsytem directly from UI, the old way...
Actually, can you bind anything in viewmodel to the button click?
Well, you actually can! I created a variable in button - brushId and bound it to the viewmodel brushId on click - works!

Yes id does work, but underneath viewmodel is still a set of fields fundamentaly, and what direction data moves is not clear at all. They all have setters and getters, just in some setters you notify system you are interested in.

I.e. currently I have to write extra field and extra function, instead of just making one function on subsystem exposed to the blueprint...
Another option is to subscribe to that field notify? So you do not need to pass subsystem to view model, and that field is used as field. I like it more.
Can you subscribe to field notify?
Yes, you can subscribe. But you do not get field value, you need to get it. And then event is kind of very generic - some field in some model changed. Despite you are using delegates of specific model, and subscribe to specific field... 

Question 1:
How do you make an ui with variable lists using view model? Check unit tests?
Question 2:
Filters? Are they implemented in the UI or pushed down via viewmodel?

Omg: UMVVMViewListViewBaseExtension 

```
/**
 * A runtime extension class to define MVVM-related properties and behaviour. This information comes from the
 * corresponding UMVVMBlueprintViewExtension class. This class provides a hook into the MVVM runtime initializations.
 */
UCLASS(MinimalAPI)
class UMVVMViewClassExtension : public UObject
```
3 sentences, 0 understanding )

Hook for initialization is the only shit I can understand.
- Why "runtime"? What a other options?

```
/**
 * An extension class to define MVVM-related properties and behaviour. When WBP compiled, this information is copied 
 * into UMVVMViewClassExtension. This class provides a hook into the MVVM compiler and partially exposes it for injecting
 * user-defined behaviour at compile-time.
 */
UCLASS(MinimalAPI)
class UMVVMBlueprintViewExtension : public UObject
{
	GENERATED_BODY()

public:
	//~ Functions to be overriden in a user-defined UMVVMViewBlueprintMyWidgetExtension class
	virtual void Precompile(UE::MVVM::Compiler::IMVVMBlueprintViewPrecompile* Compiler, UWidgetBlueprintGeneratedClass* Class) {}
	virtual void Compile(UE::MVVM::Compiler::IMVVMBlueprintViewCompile* Compiler, UWidgetBlueprintGeneratedClass* Class, UMVVMViewClass* ViewExtension) {}
	virtual void WidgetRenamed(FName OldName, FName NewName) {}
};
```

Question is, what exactly do you do this for? What is "MVVM-related properties and behaviour"?

So this two go together:
- UMVVMViewListViewBaseExtension used by UMVVMViewBlueprintListViewBaseExtension
- UMVVMViewBlueprintListViewBaseExtension used by FMVVMListViewBaseExtensionCustomizationExtender

What is probably needs to be done first, is to cleanup old binding system first...
Question is then, will our dialogs work without old binding system? I will, and it seems to be different shit from binding child widgets by c++ code!
It would be nice to have dialog system working...

So back to list view... 

"The field path for list-type widget '{0}' is invalid, so viewmodels won't be bound to its entries."
- Extension is for list view, extension binds viewmodels to the entries
What that means, that you probably can allready feed viewmodel to list view, but what effect it will have - unkonwn.

So plan is - lets add vector of objects to viewmodel and feed it to the list.
Here is the kicker - we have ship part browser special class - will it become redundand? Probably? If it is any kind of visualization - then it may stay in blueprint fully?

Well it was way to easy - you can add list to list view - out of the box it is working. What is interesting Is that I probably can make some viewmodels for each list entry manually?
What if list view objects will be view models themselfs? They are UObjects?
Well you can put viewmodels directly in list, but how do you bind them?
Well, as expected, it was right threre: in list view, where you set the list entry class there is new checkbox and field for viewmodel!

- Do listview entry object has to be viewmodel for this to work? Yes
- In listview entry widget has to bind model manually? Yes, because of the top one.

PS renaming viewmodel breaks bindings!

Well, I have an issue, that I have no Idea what to do about:
You need to compile part browser vidget for this part view model injection to work. If you just load and run - it does not find any view models for list elements!
Maybe manual is not what you need. Path is property path relative to the widget. We should be able to get to the view model from list entry widget.

UUserObjectListEntryLibrary::GetListItemObject - this actually makes me belive that there is no actually pointer to object in the list entry widget...
Well, apparently when path for view model is resolved for list entry - it is not created yet, so there is no way to find its viewmodel
Last option - manual, and initialization script - works.
I do not know why build in support for list view fails on reload...
Next step? Lets build as much of our mvp using viewmodels as possible.
- Viewmodel for brush
- Handle placement

Sooo, can you actually attach viewmodel to mouse??