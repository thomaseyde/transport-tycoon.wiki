Welcome to the transport-tycoon wiki!

# Design 

[Truck](/truck)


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
