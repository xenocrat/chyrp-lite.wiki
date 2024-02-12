[Triggers](https://github.com/xenocrat/chyrp-lite/blob/master/triggers_list) come in two flavours: __calls__ and __filters__. A list of the triggers in the codebase can be found in the repository's [triggers_list.txt](https://github.com/xenocrat/chyrp-lite/blob/master/tools/triggers_list.txt) file.

## Calls
A call executes named functions at a certain point in the program flow, optionally with a set of arguments. When a call is invoked, active modules will be scanned for responder functions (or [aliases](Anatomy-of-a-Module#this-addalias)) matching the name of the trigger call. Responder functions within those modules will be executed with the arguments sent by the call. 

Return values from responder functions are processed to return:
1. A concatenated string if all calls return a string, or;
2. `false` if none of the triggers exist, or;
3. the most substantial returned value decided by [`oneof()`](Introduction-to-Helpers#variable-manipulation).

## Filters
The goal of a filter is to modify a particular target and return the modification. A filter takes the target for filtering as the first argument, and any additional arguments subsequently. When a filter is invoked, active modules will be scanned for responder functions (or [aliases](Anatomy-of-a-Module#this-addalias)) matching the name of the trigger filter. Responder functions within those modules will be executed. Multiple filters can be stacked, with each module able to [set the priority](Anatomy-of-a-Module#this-setpriority) of each of its filters.

The return value is the modified target.