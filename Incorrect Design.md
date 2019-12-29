Following design is based on incorrect thinking around time and ticks.

# Factory

Produce containers.

On `Produce(container)`:

* Stock container

On `Load`:

* Take first container from stock and send `Loaded(container)` to `Sender`
	
# Port

Temporary storage for containers.

On `Unload(container)`:

* Stock container

On `Load`:
	
* Take first container from stock and send `Loaded(container)` to `Sender`

# Ship

Ship always travel between port and warehouse A. Travel time is 4.

## In `Loading` state

On `Transition`, `Tick`:

* Send `Load` to `port`

On `Loaded(container)`:

* Find container destination (port or B)
* Set travel time to 4
* Stack transition to `Unloading`
* Stack travel time of transitions to `Traveling`
* Send `Transition` to self 

## In `Traveling` state

On `Transition`, `Tick`:

* Unstack state, until state finally becomes `Unloading` or `Loading`


## In `Unloading` state:

On `Transition`, `Tick`:

* Move to `A`
* Add travel time to `container`
* Send `Unload(container)` to `A`
* Stack transition to `Loading`
* Stack travel time of transitions to `Traveling`
* Send `Transition` to self 

# Truck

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

# Warehouse

Is final destination for containers.

On `Unload(container)`:

* Stock container
* Notify `Delivered(container)`
