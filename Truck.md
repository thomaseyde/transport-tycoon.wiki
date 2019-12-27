Truck travels between factory and port, or factory and warehouse B.

The travel time between factory and port is 1 hour, or one tick. During that tick, truck has to:

## In `Loading` state

On `Transition`, `Tick`:

* Send `Load` to `factory`

On `Loaded(container)`:

* Find container destination (port or B)
* Calculate travel time in ticks
* Stack transition to `Unloading`
* Stack travel time of transitions to `Traveling`
* Send `Transition` to self 

## In `Traveling` state

On `Transition`, `Tick`:

* Unstack state, until state finally becomes `Unloading` or `Loading`

## In `Unloading` state:

On `Transition`, `Tick`:

* Move to `port`
* Add travel time to `container`
* Send `Unload(container)` to `port`
* Stack transition to `Loading`
* Stack travel time of transitions to `Traveling`
* Send `Transition` to self 
