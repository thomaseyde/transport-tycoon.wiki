Ship always travel between port and warehouse A. Travel time is 4.

## In `Loading` state

On `Tick`:

* Send `Load` to `port`

On `Loaded(container)`:

* Find container destination (port or B)
* Set travel to 4
* Stack transition to `Unloading`
* Stack travel time of transitions to `Traveling`
* Send `Tick` to self 

## In `Traveling` state

On `Tick`:

* Unstack state, until state finally becomes `Unloading` or `Loading`

## In `Unloading` state:

On `Tick`:

* Move to `A`
* Add travel time to `container`
* Send `Unload(container)` to `A`
* Stack transition to `Loading`
* Stack travel time of transitions to `Traveling`
* Send `Tick` to self 
