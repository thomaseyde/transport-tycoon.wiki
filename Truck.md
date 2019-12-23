# Truck

Truck travels between factory and port, or factory and warehouse B.

The travel time between factory and port is 1 hour, or one tick. During that tick, truck has to:

## In `Loading` state

On `Tick`:

* Send `Load` to `factory`

On `Loaded(container)`:

* Find container destination (port or B)
* Calculate travel time in ticks
* Reset travel time
* Stack transition to `Unloading`
* Stack tick counts of transitions to `Traveling`
* Send `Tick` to self 

## In `Traveling` state

On `Tick`:

* Increase travel time by 1
* Unstack state, until state finally becomes `Unloading` or `Loading`

## In `Unloading` state:

On `Tick`:

* Move to `port`
* Add travel time to `container`
* Send `Unload(container)` to `port`
* Stack transition to `Loading`
* Stack tick counts of transitions to `Traveling`
* Send `Tick` to self 
