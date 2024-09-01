Idea is to recrate ui functionality of lyra in separate project.
Settings, menu, popups.

We already have popup code pass started.

Blueprint node -> UAsyncAction_ShowConfirmation::Activate - > UCommonMessagingSubsystem::ShowConfirmation is empty!

What is called in Lyra?

ULyraUIMessaging

Do not underastand why it is not in common??
Lets to just update common with it?
Seems to be working

So scheme is as follows:

Blueprint -> Node -> MessagingSubsystem -> DefaultGame.ini -> Dialog asset

Currently it fails because there is no CurrentPolicy in UGameUIManagerSubsystem, and we cannot get UPrimaryGameLayout!

Current  policy initialized via ini file - DefaultUIPolicyClass

What it is in lyra?

It is 
[/Script/LyraGame.LyraUIManagerSubsystem]
DefaultUIPolicyClass=/Game/UI/B_LyraUIPolicy.B_LyraUIPolicy_C
BUT, I can not find it in UI?

Well, without ui it is hard to set this setting!
Can we debug it?