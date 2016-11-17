**Up next: [uatu](https://github.com/radicaljims/celerity/wiki/uatu), [indy](https://github.com/radicaljims/celerity/wiki/indy)**

Stuff to do:

* Here are some things to do that are pretty quick and have good value
  - logging for indy / uatu
* the biggest thing is tying the knots back up between indy and valhalla, but that's annoying enough that I need to break it down into tasks like such:
  - validate / fix posting events from indy into fsevents
  - added in a bunch of POST endpoints for things like watcheddirectories, status, history; need to refine those and consider which of them should just be computed from fsevents (for example)
* put uatu inside a docker container; the new regime is that they register with indy
* probably not going to worry about auth / multitenancy, but should look into mocking servant auth endpoints anyway

1 - UI

* need to cleanup the new components
* need to clean up css and try to get it to actually cascade in a useful way
* need to query indy for fs events
* this should be streaming because that's cooler than polling
* need to support deleting from storage?
* see how elm-style and elm-mdl work together (or don't)
* integrate the types / apis servant-elm is now generating for us
* servant-elm doesn't support elm 0.17 currently, but it looks like it might soon? Need to check periodically

2 - Workloads

* create a small file watcher app, maybe based off twitch: https://hackage.haskell.org/package/twitch
* hook fs status to valhalla
* create a small service to copy / delete files in our storage based off fs events
* create a watchd that spins up and monitors directory watchers
* store a timestamp with the event log! Have the DB insert that?
* get FS statistics (size, file count, etc)

3 - Persistence

* create a spot for fs events