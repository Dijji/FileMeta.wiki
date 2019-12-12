Several recent Issues (e.g. #72, #56) have noted that File Metadata 1.5 does not work as expected with some media files. This has now been thoroughly investigated, and this page describes the results.

### Background
File Metadata works by providing a property handler that stores metadata properties in an alternate stream alongside the file. Property handlers are configured in Windows using a registry key which says, for a given extension, what property handler to use. Often, there is no handler defined for a given extension, so File Metadata simply provides its own. However, Windows comes with a set of pre-installed property handlers for some common extensions with rich metadata, such as media files. In these cases, File Metadata replaces the Windows property handler with its own, which chains to the original property handler to read metadata properties from the file, but writes updates exclusively to the alternate stream.

Explorer and other programs gain access to the property handler for an extension by pointing Windows to a particular file and asking it for a property store interface. The expectation is that Windows looks at the registry key, instantiates the property handler that it points to, tells it what file to look at, and passes it to the calling program.
### The problem 
A change has been made to Windows at some point in the last couple of years where, for certain extensions, when asked for access to the property store for a file via its API, Windows ignores whatever the registry says is the property handler for the extension, and returns the built-in property handler in all cases.
### The consequences
File Metadata thinks that all is well. It has successfully installed its property handler. It is just that nobody ever uses it. Instead, the Windows provided property handler is used, which writes updated properties to the main body of the file itself. 

The first symptom is that if the File Metadata context menu is used to export the metadata, the result is an empty file, because none of the properties updated were written to the alternate stream.

The second symptom is that not all properties can be written to the file, because the only properties that can be written are those where the property handler understands how to store the value in the native format of the file. For something like a .txt file, there is no standard handler, because there is nowhere to put any property values. For something like .mpg, the format includes ways of storing user data.