https://dev.epicgames.com/documentation/en-us/unreal-engine/delegates-and-lamba-functions-in-unreal-engine?application_version=5.5
Delegate instance is an array of callable objects. 
Delegate type is function signature.

Unreal handles 4 types of delegates:

Non dynamic/Single `DECLARE_DELEGATE`
Non dynamic/Multicast `DECLARE_MULTICAST_DELEGATE`
Dynamic/Single `DECLARE_DYNAMIC_DELEGATE`
Dynamic/Multicast `DECLARE_DYNAMIC_MULTICAST_DELEGATE`

Multicast is array of functors with no returns, single - functor that can have return.
Dynamic delegates are actually completely different breed, the need to be checked if bound before calling, they are slow, but support "serialization", and can be called by name?

Delegates support std::bind functionality