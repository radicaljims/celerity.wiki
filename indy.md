Indy is a wrapper around Valhalla and is mainly just meant to show Servant off.

I think the API it will provide will be something like:

 GETs

 - /fsevents
   Raw stream of FS events

 - /directories
   A list of currently watched directories

 - /status/$directory
   The last modified state of all the files in $directory

 - /history/$path
   The complete fsevent history of $file

 - /contents/$path/$timestamp
    The contents of the file at $timestamp

 POSTs

 - /history/$directory
   Starts watching directory

 DELETEs

 - /history/$directory
   Stop watching directory
