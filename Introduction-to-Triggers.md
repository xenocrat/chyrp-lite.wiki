[Triggers](https://github.com/xenocrat/chyrp-lite/blob/master/triggers_list) come in two flavours: __calls__ and __filters__.

## Calls
A call is simply a function invoked by Chyrp Lite at a certain point in time, optionally with a set of arguments. When a call is invoked, active modules will be scanned for functions (or [aliases](https://github.com/xenocrat/chyrp-lite/wiki/Anatomy-of-a-Module#this-addalias)) matching the name of the call. Matching functions within those modules will be executed with the arguments sent by the call. 

There is no return value.

## Filters
The goal of a filter is to modify a particular target and return the modification. A filter takes the target for filtering as the first argument, and any additional arguments subsequently. When a filter is invoked, active modules will be scanned for functions (or [aliases](https://github.com/xenocrat/chyrp-lite/wiki/Anatomy-of-a-Module#this-addalias)) matching the name of the filter. Matching functions within those modules will be executed. Multiple filters can be stacked, with each module able to [set the priority](https://github.com/xenocrat/chyrp-lite/wiki/Anatomy-of-a-Module#this-setpriority) of each of its filters.

The return value is the modified target.

## Triggers List

A list of the triggers and filters called by Chyrp Lite can be found in the repository's [tirggers_list](https://github.com/xenocrat/chyrp-lite/blob/master/triggers_list) file.