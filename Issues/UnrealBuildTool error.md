On rebuild of the project:
The type or namespace name 'UnrealBuildTool' could not be found (are you missing a using directive or an assembly reference?)

Second build is fine?
Noticed after, quite likely the very first appearance: 72b66dc610729b529bab183c7b47286ec113fc15
Reverted, in deed it is the cause.
