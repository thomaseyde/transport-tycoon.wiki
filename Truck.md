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
