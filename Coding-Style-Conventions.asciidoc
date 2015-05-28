== Plug-in Databases

The name must be a hash of the plug-in id.

== Return Types

If any method can not accomplish the task it's intended to, must throw an exception. Do not return null, zero, false or any special value.

== Interface implementations

The list of interface implementations must be in alphabetical order at the declaration level. +
The implementations themselves must be in the same order within the class with one comment announcing the start of the implementation.

== Class code structure

* All class variables must be declared at the top, separated in groups by a comment corresponding to each interface.
* Next the class constructor.
* Next section are the interface implementations also separated by a comment. Each method of an interface implementation must be in the order declared at the interface.
* Next section have private methods.

== Plug-ins files

Each plug-in must store their files in a folder with a name resulting of the hashing of the plug-in id.
If the plug-in must create files for certain objects, it should use a hash of their id as the file name.

NOTE: What is mentioned above is done automatically by the PluginFileSystem.

== Exception Handling

We are not going to re-throw exceptions coming from a called plug-in to callers outside the current plug-in. In other words a plug-in cannot be bridged by an exception. +
For more information about exception handling read the error manager documentation.

