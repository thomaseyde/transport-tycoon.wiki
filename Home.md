Welcome to the transport-tycoon wiki!

# Design 

## Truck

Truck travels between factory and port, or factory and warehouse B.

The travel time between factory and port is 1 hour, or one tick. During that tick, truck has to:

### In `Loading` state

On `Tick`:

* Send `Load` to `factory`

On `Loaded(container)`:

* Find container destination (port or B)
* Calculate travel time in ticks
* Stack transition to `Unloading`
* Stack tick counts of transitions to `Traveling`
* Send `Tick` to self 

### In `Traveling` state

On `Tick`:

* Increase travel time by 1
* Unstack state, until state finally becomes `Unloading` or `Loading`

### In `Unloading` state:

On `Tick`:

* Move to `port`
* Add travel time to `container`
* Send `Unload(container)` to `port`
* Stack transition to `Loading`
* Stack tick counts of transitions to `Traveling`
* Send `Tick` to self 

Moving time from port to factory is the same tick, and truck has to:

* Wait 1 tick, including this
* Return to `factory`

The moving time between factory and port is 5 hours, or 5 tick. During those ticks, truck has to:

* Send `Load` to `factory`
* Receive `Loaded(container)` from `factory`
* Wait 5 ticks, including this
* Move to `port`
* Add travel time of `1` to `container`
* Send `Unload(container)` to `port`

Moving time from port to factory is the same 5 ticks, and truck has to:

* Wait 5 ticks, including this
* Return to `factory`

In `Loading` state:

* Wait for the tick
* Send `Load` to `factory`
* Receive `Loaded(container)` from `factory`
* Stack transition to `Unloading`
* Stack 5 transitions to `Traveling`
* Send same `tick` to self 

In `Traveling` state:

* Wait for the tick
* Increase travel time
* Unstack transition, until next state finally become `Unloading` or `Loading`

In `Unloading` state:

* Wait for the tick
* Move to `port`
* Add travel time to `container`
* Send `Unload(container)` to `port`
* Stack transition to `Loading`
* Stack 5 transitions to `Traveling`
* Send same `tick` to self 


---

## Ship

	State: Loading

		On tick:
		- Load 1 container
		- Transit to Transporting
		- No container: Stay Loading
		
	State: Transporting

		On tick:
		- Wait 1
		- Transit to Unloading
		
	State: Unloading

		On tick:
		- Unload 1 container
		- Transit to Returning
		
	State: Returning

		On tick:
		- Wait 1
		- Transit to Loading

## Factory

	On Produce(container):
	- Stock container
	
	On Load:
	- Send 1 container to Sender (one of the trucks)
	
## Port

	On Unload:
	- Stock container
	
	On Load:
	- Send 1 container to Sender (ship)
	
## Warehouse

	On Unload:
	- Stock container
	- No
