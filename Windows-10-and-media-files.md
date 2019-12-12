Several recent Issues (e.g. #72, #56) have noted that File Metadata 1.5 does not work as expected with some media files. This has now been thoroughly investigated, and the results are described here.

### Background
File Metadata works by providing a property handler that stores metadata properties in an alternate stream alongside the file. Property handlers are configured in Windows using a registry key which says, for a given extension, what property handler to use. Often, there is no handler defined for a given extension, so File Metadata simply provides its own. However, Windows comes with a set of pre-installed property handlers for some common extensions with rich metadata, such as media files. In these cases, File Metadata replaces the Windows property handler with its own, which chains to the original property handler to read metadata properties from the file, but writes updates exclusively to the alternate stream.

Explorer and other programs gain access to the property handler for an extension by pointing Windows to a particular file and asking it for a property store interface. The expectation is that Windows looks at the registry key, instantiates the property handler that it points to, tells it what file to look at, and passes it to the calling program.
### The problem 
A change has been made to Windows at some point in the last couple of years where, for certain extensions, when asked for access to the property store for a file via its API (SHGetPropertyStoreFromParsingName, should you be interested), Windows ignores whatever the registry says is the property handler for the extension, and returns the built-in property handler in all cases.
### The consequences
File Metadata thinks that all is well. It has successfully installed its property handler. It is just that nobody ever uses it. Instead, the Windows provided property handler is used, which writes updated properties to the main body of the file itself. 

The first symptom is that if the File Metadata context menu is used to export the metadata, the result is an empty file, because none of the properties updated were written to the alternate stream.

The second symptom is that not all properties can be written to the file, because the only properties that can be written are those where the property handler understands how to store the value in the native format of the file. For something like a .txt file, there is no standard handler, because there is nowhere to put any property values. For something like .mpg, the format includes ways of storing user data. Fortunately, although samples that I have taken, the Microsoft provided property handlers will store most properties (around 600 out of 800 or so defined by the system).
### The current situation
Things actually mostly work for the affected extensions. Profiles still work, and the vast majority of properties can still be written. The major loss of functionality is that properties cannot be exported.

The biggest difference is that property values are written to the body of the file. On the one hand, this reduces the chances of them being lost. On the other, it means every property change changes the file size and modified date.
### Next Steps
Version 1.6 will support this change in Windows 10 behaviour in two ways:
1. Recognise when the File Metadata handler cannot be installed effectively, and warn the Association Manager user that only the profile is taking effect.
2. Support export of metadata properties from the body of affected extensions. Unfortunately, import will not be possible because there is no way of distinguishing added properties such as tags from properties that should not be changed, such as shutter speeds in photographs.
### Writable properties
The table below gives the number of writable properties out of 882 tested for a sample of the affected extensions.

| Extension  | Writable properties |
| ------------- | ------------- |
| .wav | 600 | 
| .mp3 | 611 | 
| .wma | 611 | 
| .avi | 604 | 
| .mpeg | 610 | 
| .mkv | 605 | 
| .wmv | 597 | 
| .flv | 604 | 
| .flac | 603 | 
| .mp4 | 606 | 

### Affected extensions
On one of my machines, with Windows and Office installed, I ran a test on all extensions with a property handler installed to see which could be extended with the File Metadata property handler. The results are given [here](../wiki/Affected-extensions).

