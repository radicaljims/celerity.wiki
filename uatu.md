Not going to bother with 'proper' daemonizing.

On startup uatu is going to write an event to /uatu with things like current pid (and the port it's listening to?)

On startup uatu is going to read /watchers and start listening for fs events on the corresponding directories.

TODO: is there going to be a Servant-shim between uatu, the UI, and valhalla? I do need to find something for Servant to do...

