### Parking solution for a smart city environment

***

**Sparking** is a Unicam project developed to propose a clever solution to handle parkings in a smart city context, but not only. Find parking is actually a big problem in our country and it can be improved using tecnology; but at the same time, most of our city are not even close to be considered smart enough to resolve the problem at all. So the change need to be gradual but larger as possible, encouraging all to adopt a better system.

The platform aims to help both sides involved in this scenario, giving an easy and intuitive tool to handle all the operations. With the same online geo-localized system, _administrations_ will manage all parkings areas in their territory remotely and _drivers_ will be able to search, find and book right ones for their needs. As we mentioned before, the software need to be integrated with current situation, to allow management of all parkings and not only the most tecnological ones, improving automation and security of operations.
<br />
<br />

### `Advantages`

Administrations will take many benefits using this system: 
* increase the visibility to all users that have the application, maximizing the total earnings; 
* simplify the management of parkings, using the online map to control all of them with no effort;
* multiple level of abstraction, having the possibility to add parking areas with custom pricing, single spots inside them and also linked sensors to update their status at realtime


On the other hand, also drivers will have some advantages:
* online access to see all available parkings inside the map
* single system to manage all parking's operations (find, book and pay) 
* make some operations remotely, without interact physically with the vehicle
<br />
<br />

### `Actors`

There are 3 main actors interacting in the common application, each of them having specific role and features to use.

**Admininistrations**, after been registered to the system, can upload new parkings, modify their settings, insert geolocated parking slots and monitor the realtime status through physical sensors (where and if they are installed).

**Drivers** can see all parking areas and single parking slots without register inside the application, but they have to create an account to book a parking, extends existing tickets and manage their vehicles.

**Policemans** have all the driver's features, but in addition, they can be linked to a municipality and use extra functions to see if a vehicle has valid ticket to stay in a specific position and receive realtime notification if a parking slot is been occupied abusively.
<br />
<br />

### `Parkings`

As mentioned before, municipalities can manage their parkings directly on the online map, with different levels of abstraction, like real parking areas:

1. create a Parking Area with number and type of available slots, price/hour and opening time range
2. create a Parking Slot, inside an existing area, assigning it a specific type of vehicle and a position on the map
3. link a physical Sensor to a parking slot, to update in realtime its status and notify if it is occupied abusively