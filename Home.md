**Up next: [uatu](https://github.com/radicaljims/celerity/wiki/uatu), [indy](https://github.com/radicaljims/celerity/wiki/indy)**

Stuff to do:

1 - UI

* need to query valhalla for fs events
* this should be streaming because that's cooler than polling
* need to support deleting from storage?
* **incorporate elm-mdl?**
* see how elm-style and elm-mdl work together (or don't)

2 - Workloads

* create a small file watcher app, maybe based off twitch: https://hackage.haskell.org/package/twitch
* hook fs status to valhalla
* create a small service to copy / delete files in our storage based off fs events
* create a watchd that spins up and monitors directory watchers
* store a timestamp with the event log! Have the DB insert that?
* incorporate elm-export
* fork servant-elm and update it's version number?
* get FS statistics (size, file count, etc)

3 - Persistence

* create a spot for fs events