
But I do need interface for UI - interface that will be like "Select brush", "Select part", "Rotate brush", "Can I place it?"
That actually sounds like model view model - https://miltoncandelero.github.io/unreal-viewmodel

And here is original documentation:
https://dev.epicgames.com/documentation/en-us/unreal-engine/umg-viewmodel-for-unreal-engine

There is quite a lot of flexibility in how to abuse viewmodels.
I do not want viewmodel to be extra layer for widget, no I want viewmodel to be an interface for UI in general not for specific widget.
Thant means that viewmodels represent objects and systems in game.
That means that widgets can not create viewmodels, viewmodels need to be created by corresponding object/system, and widget needs to find it.
For the editor, which should be only one, we can use global viewmodel. 

Part view model has read only field id, and on click you can route it to be assigned to the shipyards viewmodel selected part id.

Yes id does work, but underneath viewmodel is still a set of fields fundamentaly, and what direction data moves is not clear at all. They all have setters and getters, just in some setters you notify system you are interested in.

I.e. currently I have to write extra field and extra function, instead of just making one function on subsystem exposed to the blueprint...

Another option is to subscribe to that field notify? So you do not need to pass subsystem to view model, and that field is used as field. I like it more.
Yes, you can subscribe. And then event is kind of very generic - some field in some model changed. Despite you are using delegates of specific model, and subscribe to specific field... 

Omg: UMVVMViewListViewBaseExtension 

So this two go together:
- UMVVMViewListViewBaseExtension used by UMVVMViewBlueprintListViewBaseExtension
- UMVVMViewBlueprintListViewBaseExtension used by FMVVMListViewBaseExtensionCustomizationExtender

So back to list view... 

Well, I have an issue, that I have no Idea what to do about:
You need to compile part browser vidget for this part view model injection to work. If you just load and run - it does not find any view models for list elements!
Maybe manual is not what you need. Path is property path relative to the widget. We should be able to get to the view model from list entry widget.

Last option - manual, and initialization script - works.
I do not know why build in support for list view fails on reload...


Here is the use case I want for game pad - you can jump cursor between modules, and you can move cursor one cell at time. 

- Create own "cursor", that is not tied to the mouse at all. Move it by mouse or gamepad
- Attach cursor to the mouse, and move mouse with gamepad.

The more I think the more I like idea of separating mouse and game pad. I.e. having hardware mouse is nice for responsiveness. Having cursor that is aware of editor - is a must have. 

So we need:
- SetCursorPos(ScreenX, ScreenY)
- MoveCursor(Dir vector)
- ApplyBrush
- Select

Well, if you have brush - then you can not select any thing, and you do not need selection cursor.
If brush has positon just like cursor, than I need to move them both!

Cursor is always on board, and can not be off board.
Brush is a system state, It can be present, or not.
If we have brush, we have one set of if not - other. 
So we can have apply brush action and select action separately both bound to mouse.
If we can have different actions, that means that interface above is viable.

So our flow is to switch ICM by the state of view model?
Would be nice to bind to view model of brush and process some events there to change ICM? Can we do that?
Well we can grab viewmodel from global... But that does not make much sense.

Omg new issue with input: now with "Show mouse cursor" option on player controller.
If its false, UI is not working! If its true, the mouse move events are useless!
So we can make an on tick in my player controller, and check if common ui input is in "gamepad" or "keyboard and mouse" mode, and if it is mouse - then use localPlayer->ViewportClient->GetMousePosition(mouseScreenPosition) to update our cursor position.

Next step - ship itself, we need grid with cells, and render them. To render we need actors. So we need grid with partIds and with actors. Or simply new actor that can store part id.
If we want dimension less field array will not do actually, but map will. Is there vector of two int in the unreal? FIntVector2
So here is the problem - array offers quick neighbor access, map will be way worse. But array will not do anyway.

To place a part into the cell, we need... a actor bp. Hardcode it? 
```
UClass* Result = StaticLoadClass(UObject::StaticClass(), nullptr, TEXT("/Game/ThirdPerson/Blueprints/BP_Tree.BP_Tree_C"), nullptr, LOAD_None, nullptr);
```

For view model mvp not much is needed - ship part picker is the main problem I have.
Another stuff is save/load menu. 
So to save file I will need to launch dialog - so I need to connect button to the dialog subsystem.
That is not really view model is it?
So I do need some way to inform code that created ui that event - button press happened. 
How dialog system does it?
Well, It is done in a way I would did myself - dialog widget has callback - on result, and that is up to the caller of dialog to populate that callback.
In the end idea is the same - ui does not know about any thing. 


- So lets add save/load and test to our MVP, but none of them will work and stats window.
- And selection, movement, deletion.
	- Selection and deletion - this is new state that is needed to be added to the ship yard. MVP will be just one part. But, we need to render it
	- Picking up module
- Filters working as well.

Ship yard render:
- Part
	- Selected part - highlight 
	- Placed part - normal
	- Brush part - ghost
- Cursor
So we need some effect to be applied to the part?
Well we can use Fresnel effect - and apparently meshes have overlay material property - I can assign it there. But it will double the rendering.
What is better is to use parameters - MID material instance dynamic
Here is good example - 
https://dev.epicgames.com/community/learning/tutorials/WBJG/unreal-engine-wpo-animated-car-dashboard
Not my highlight as I want it, but similar
Ok, I can create parametrized material, I can create from it MID, but I need to assign it. I.e. each geometry that uses that MID needs and initialization?

Hmm, there is this tutorial: https://www.youtube.com/watch?v=4Z3Fy-yu7Qk
And instead of tweaking material on the objects, they assign postprocess material to postprocess volue.
+ There is no problem with materials tweaking on the part
Well we still need two effects on the part - "blueprint like" and "selected"
2016 mention recommends same approach - https://forums.unrealengine.com/t/how-can-i-select-an-object-in-game-and-highlight-its-outline/284426
2022 again post process pass, with multiple meshes support: https://forums.unrealengine.com/t/selection-highlight-of-blueprints-with-multiple-meshes/648806/2
I kind of feel stupid?
Another post process one https://www.youtube.com/watch?v=m7DpYnWQbKI&t=0s


Ok, this one is intersting, it uses decal to apply higlight material to object!
https://www.youtube.com/watch?v=R7oLZL97XYo
This is not MID, but still, looks like something that would work for me?

This one uses overlay materials
https://www.youtube.com/watch?v=4-a8QZIf1Dc
Definitely simplest one yet!
Another one with overlays - that is what I am going to use.
https://www.youtube.com/watch?v=jWPJFuWyKtI&t=8s

New overlay material.
How do we assign it?
We need to have selection pointer - in shipyard, basically can be on the transition.

Here is good example of setting highlight via overlay material:
https://forums.unrealengine.com/t/did-5-2-1-change-setoverlaymaterial-getting-error-since-update/1212990/9
Still, not code no how that material is initialized thoug.


Hold issue - well, there is hold support in the enchanced input, but like differentiate a key is held or cliked - is not trivial??
Actually it is trivial - but behaviour is indeed complex...

No we need brush preview!
What if just dumb way - another actor in the shipyard?
Well, I am not sure, maybe we should use preview instead of cursor...
If this is the case - then we can not jump cursor to the existing ship part, can we? I.e. we need different behaviour?
Well, yes, one is cursor other one is brush. They do behave differently, like you can not rotate cursor

Another issue - set cursor should actually handle the case when there is no cursor position! 
Is there std::optional in unreal? Yes TOptional!
And, as always it is not as good as std::optional ) https://forums.unrealengine.com/t/toptional-get-may-return-dangling-reference/1729153

I really want hold feedback on the cursor!

Preview is brush, not a cursor, i.e. separate object, that is just like cursor is snapped to the grid.
Here is the question - to make transparent material that works as overly - I do not know how.
But there is an option - just assign a new material... This is brush actor - I do not care what original material it was, do I?

Set material does include advanced functionality - it can remember its base material! No actually mesh has array of materials, and set material index is exactly that!

- ~~Part differentiation~~
	- We need some kind of mapping part id to the actor class?
- Part selector categories and filters
	- How do we pass back info about selected category from widget to the ship yard subsystem?
		- We can use same trick as with part list, but only for single selection. But we need more - we need multi selection.
			- Can each element handle its selection on its own?
	- Filters
- Cleanup UShipPartBrowserActivatableWidget - viewmodels should replace it entirely
- Part selector auto hide/show animations
- Save/load menu and integration with dialog system
- Info panel
- Box selection - group brush


Category selection problem:
1. I can not catch event when view model selection field changes for some reason
2. There is a boolean flag on the common button - what to do select before or after click, and it does not seems to be an issue
3. For some reason, by default button is not selectable or hit testable, but never the less, if it is used as entry in the common list - it is clickable and changes style between selected/nonselected

Some how issue gets resolved. No sure what was the issue.
I did add getter/setter to the vm declarations, and had to make getters const. That may some how prevented events from triggering?

Filters:
* Dynamic/Static/Ignore
* Loadbearing/Noloadbearing/Ignore
* Low profile/Medium profile/High profile/Ignore

There is Combobox.
- `UComboBoxKey` - uses FName
- `UComboBoxString` - uses FString
Reference for good looking filter?
Good reference: display number of affected entries by the filter
So my objective is a combox with names:
"All mounts"
"Static mounts 1/2"
"Turret mounts 1/8"

Frist number is break down of current visible parts, second is break down of all available parts.
Well, problem is for the "All/ignore" we probalby should not put any numbers at all? Because second one will be same = total number of parts visible and total number of parts in general.
This numbers can be liked down to the viewmodel for calculations, so should be separated from the name of the category itself. 

How do we represent filter state in the filter view model? Actual bidirectional field for once?
Well we need entire list in the view model for sure, and corresponding counts as well.
Should we go for a viewmodel for each option in the combobox?
If it is not to problematic, than that would be nice, for stat numbers at least, especially if we create widgets for options, we can pass view model to them.

So we need view model with items and selected item, bidirectional one.

Well, its a fiasco. There is no options list to bind to, and there is no selected option to bind to as well!
Should I write my own version of combobox that supports binding?
Can I handle updates of view model in the blueprint?
Well, probably correct approach is to create new view model, that outputs staff that is needed for me? This is wrong option - it exists to construct new data for user, not widget.

Creating a list function to bind to was not a problem. But, getting selected option back to view model is.
There is selected field in the combobox, but I can not bind to it - either because it is EditeAnywhere insteatd of BluprintReadAndWrite, or because it is private.
There is an event on selection change, but I can not bind to it eiter - there is error "the function in node * cannot be overridden". Looks like not all events can be bound to in the viewmodel. 
Does it returns too much? 
Can a converter be created to fix that?
Can we create a wrapper in the Blueprint?
Can we create a wrapper for the option list in the blueprint?

Copy of the field with ReadWriteAcces works, but copy of event - does not. 
Why?

```
private:
	DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnSelectionChangedEvent, FName, SelectedItem, ESelectInfo::Type, SelectionType);
public:
	UPROPERTY(BlueprintAssignable, Category = Events)
	FOnSelectionChangedEvent OnSelectionChanged;

private:
	DECLARE_DYNAMIC_MULTICAST_DELEGATE(FMySelectionChangedEvent);
public:
	UPROPERTY(BlueprintAssignable, Category = Events, meta = (AllowPrivateAccess = true))
	FMySelectionChangedEvent OnMySelectionChanged;

```

Common button event on selection changed does work:
```

DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FCommonSelectedStateChangedBase, class UCommonButtonBase*, Button, bool, Selected);


protected:
	UPROPERTY(BlueprintAssignable, Category = "Events", meta = (AllowPrivateAccess = true, DisplayName = "On Selected Changed"))
	FCommonSelectedStateChangedBase OnSelectedChangedBase;

```

Declared outside???
Yea that is the reason.
So how do we proceed now?
Well, It would be nice if we could just rebroadcast the signal in one line?
Well, first of all, even with event, we still need some how to pass on value, and we can not read from selected!
Then its field Again.
Wonder if you can change access level in the descendand?
Not really. So I do have my own field version, and it should work.

If we need to create wrapper around ComboKey, why not create it around actual widget we need - category entry?
Would be nice, but I need bind functionality. I had it in the part browser widget. 

Lets get it to the working state - so we can see content of the filters.
Well, I do assign view model, still nothing in the view.
- Do we put anything in the viewmodel? Yes we do.
- We need widget creation code for the options of combobx!
Works )
Lets look up how to populate combobox 