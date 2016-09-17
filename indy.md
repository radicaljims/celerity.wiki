Indy is a wrapper around Valhalla and is mainly just meant to show Servant off.

I think the API it will provide will be something like:

 GETs

 - /fsevents
   Raw stream of FS events

 - /directories
   A list of currently watched directories

 - /$directory/files
   The last modified state of all the files in $directory

 - /$directory/$file
   The complete fsevent history of $file

 - /$directory/$file/$timestamp
    The contents of the file at $timestamp

 POSTs

 - /$directory
   Starts watching directory

 DELETEs

 - /$directory
   Stop watching directory
