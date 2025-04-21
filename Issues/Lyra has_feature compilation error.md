`__has_feature is not defined`


Note that `__has_feature` and `__has_extension` are not recommended for use in new code, and are only provided for compatibility with Clang. For details of which identifiers are accepted by these function-like macros, see [the Clang documentation](https://clang.llvm.org/docs/LanguageExtensions.html#has-feature-and-has-extension).

So maybe with 5.5 there have been some updates that depreciate the use of __has_feature

Try updating your msvc to a newer version if yours is no longer seen as ok.

Also take note of the warning in your solution

![obraz](https://d3kjluh73b9h9o.cloudfront.net/original/4X/2/b/0/2b040e7c0d2dbf2005feb8612d605a5bbfcfda27.png)

Usually installing components fixes sudden weird errors like this.  
It should update / install missing dependencies.
https://forums.unrealengine.com/t/weird-bug-when-creating-or-opening-c-projects/2128315
Did not help

`_MS_VER` 1939 = Visual Studio 2022 version 17.9