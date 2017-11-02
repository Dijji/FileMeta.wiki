Deployment is a matter of running the 32-bit or 64-bit setup, and then using FileMetaAssociationManager to turn on metadata handling for the desired file extensions.

If you want metadata on your files, but not the ability to export or import it, then deselect the Context Menu Handler in setup: it's an optional component.

Turning off metadata handling must also be done using FileMetaAssociationManager.  Uninstalling the FileMeta package leaves these associations in place.

For deployment on servers, see [Server deployment](Server-deployment)