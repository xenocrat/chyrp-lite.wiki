[Triggers](https://github.com/xenocrat/chyrp-lite/blob/master/triggers_list) come in two flavours: __calls__ and __filters__. If you invoke a call or a filter, you provide a unique name for it so that modules can respond to it. If you want to respond to a trigger, you create a function in your module matching the name of the trigger. A list of the triggers in the codebase can be found in the repository's [triggers_list.txt](https://github.com/xenocrat/chyrp-lite/blob/master/tools/triggers_list.txt) file.

## Calls
A call executes named functions at a certain point in the program flow, optionally with a set of arguments. The unique name is the only required argument; any additional arguments supplied to the call are passed on to the responders. Multiple names can be supplied as an array to a single invocation. When a call is invoked, active modules will be scanned for responder functions (or [aliases](Anatomy-of-a-Module#this-addalias)) matching the unique name, and any responders discovered will be executed. Each module is able to [set the priority](Anatomy-of-a-Module#this-setpriority) of each of its calls.

Here is an example of a call:

    Trigger::current()->call("runtime");

The return from the call is:
1. A concatenated string if all calls return a string, or;
2. `false` if none of the triggers exist, or;
3. the most substantial returned value decided by [`oneof()`](Introduction-to-Helpers#variable-manipulation).

## Filters
The goal of a filter is to modify a particular target and return the modification. The target for filtering is the first argument, and the unique name is the second argument; any additional arguments supplied to the filter are passed on to the responders. Multiple names can be supplied as an array to a single invocation. When a filter is invoked, active modules will be scanned for responder functions (or [aliases](Anatomy-of-a-Module#this-addalias)) matching the unique name, and any responders discovered will be executed. Each module is able to [set the priority](Anatomy-of-a-Module#this-setpriority) of each of its filters.

Here is an example of a filter:

    Trigger::current()->filter($function, "send_mail");

The return value from the filter is the modified target.