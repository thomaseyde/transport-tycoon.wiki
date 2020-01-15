# Part 6

Decided to drop actors, as it became too complicated to coordinate all of them. Things have to happen in a certain order, anyway. And actors want to work in parallel.

Tried the Option type, but that also turned out complicated. Turns out there are states in here, which requires different data. But when in a given state, all relevant data should be available.

Messed up the time concepts. When Moment and Duration where introduced, the last bugs simply revealed themselves.

# Part 5

Still too complex.

Ditch the mediator. Use direct references. Doesn't guarantee message ordering, anyway.

Don't wrap the actors, yet.

Let ship (and truck) keep track of time in one wait state.

Ship has three states, then: Origin, Waiting, Destination.

Simulation, or tests, has to drive the actors forward. Each actor must notify when it's finished.

But now, why actors? Are there any benefits at all? 

If they must be synchronized, why not just create a loop which calls each participant in turn,
and finish when all containers are delivered?

# Part 4

Simulation should control it all by sending `StartTurn` and `EndTurn`. 

Participants reponds with `TurnEnded`.

Warehouses responds with `ContainerDelivered`.

## Factory

Does not take active part in turns.

Receives `PackContainer`. Stores all containers for loading.

Receives `LoadContainer`. Responds with `ContainerLoaded`. Remove container from internal store.

## Truck

When `Loading` (at factory):

- Receives `StartTurn`. Send `LoadContainer` to `factory`.
- Receive `ContainerLoaded`. Transit to `Delivering`.

When `Delivering`:

- Receive `EndTurn`. Move towards destination. 
When at destination, send `UnloadContainer`. Transit to `Delivered`.

When `Delivered` (at port or warehouse):

- Receive `StartTurn`. Transit to `Returning`.

When `Returning`:

- Receive `EndTurn`. Move towards factory. 
When at factory, transit to `Loading`.

## Port

- Receive `EndTurn`. Update internal clock.
- Receive `UnloadContainer`. Store container. Update container time.
*For now: Send `ContainerDelivered`*

# The never ending story part 3

The design so far doesn't click. Too many edge cases and things that can go wrong. 

Also too many things. Why should this be designed as a turned based game?

Then again, I need the concept of a turn, or rather, the passage of time.

Truck, for instance, can during one time unit:

- Load and move, when at factory
- Unload and move, when at port or warehouse

Ship can:

- Load and move, when at port
- Unload and move, when at warehouse

Move takes 1 or more units of time.

In order to control this, the simulation can:

- send unload
- send load
- send move
- repeat until all containers have arrived

## Release 1

Participants:

- Simulation
- Trucks
- Port
- Factory

### Setup:

Simulation:

- Stock containers, `AB`, at factory
- Place trucks at factory

### Simulation

Repeat until all containers have arrived:

- Send unload to all
- Send load to all
- Send move to all
- Listen for moved from all, repeat

Always:

- Listen for container arrived

### Truck

At factory, unloaded:

- On load: Send load container to factory
- On container loaded -> loaded
- On other: stash

At factory, loaded:

- On move: Move to port, or wait 4 then move to warehouse

At port:

- On unload: Send unload container to port
- On move: Move to factory

At warehouse:

- On unload: Send unload container to warehouse
- On move: wait 4 then move to factory


### Ship

### Factory

### Port

# Part 2

Truck travels between factory and port, or factory and warehouse B.
Travel time between factory and port is 1 hour, between factory and warehouse B is 5 hours.

- Truck move in turns. 
- Each turn takes 1 hour. 
- Truck can move one position per turn.
- Loading and unloading take no turns.
- A position can be factory, port, warehouse, road or sea.
- Truck capacity is 1 container.

Positions between factory and warehouse A:

    F=P~.~.~.~.~A

Positions between factory and warehouse A:

    F=.=.=.=.=B

Where:

`F` = `Factory`, `P` = `Port`, `A` = `Warehouse A`, `B` = `Warehouse B`, 

`=` = `Road`, `~` = `Sea`, `.` = position on road or sea

`T` = `Truck`, `S` = `Ship`

Starting positions:

    T1
    |
    F-P
    F-R-R-R-R-B
    |
    T2

After one turn:

      T1
      |
    F-P
    F-R-R-R-R-B
      |
      T2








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
