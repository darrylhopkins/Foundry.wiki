An organization usually has at least one location, and it can have multiple. Note that in certain lines of businesses (like financial education), locations are not used.

If you are adding or updating users, you should provide the user's **Location** defined for the request. *(Note: When you load an new instance of the API, a list of valid Locations will already be updated in the backend.)*
### Getting your organization's locations
If you want to work with locations or add locations to your users, you should retrieve all locations so you have a valid list to work with.
#### Getting all locations
```c#
List<Location> locationsList = foundry.GetLocations();
```
This is important because it also saves the valid Organization's Locations in the API.
#### Getting a location by id
If you already know the id of a particular location and want to retrieve more information about it, you can simply retrieve it by it's id.
```c#
string locationId = "15751";
Location loc = foundry.GetLocationById(locationId);
```
### Creating a new location
When creating a new location, it's important to note that you cannot add the Id property. A location's id is created when it is added to Foundry.
```c#
Location NewLocation = new Location
{
    Name = "Test Location 2",
    ContactEmail = "ajaiman@everfi.com",
    ContactName = "Aman Jaiman",
    ContactPhone = "3019190324",
    StreetNumber = "1111",
    Route = "High Point Lane",
    City = "Some City",
    County = "Montgomery County",
    State = "MD",
    PostalCode = "20347",
    Country = "United States",
    CreatedAt = DateTime.Now
};
```
### Adding a location to your organization 
Like adding a user to your organization, you need to assign the new location to return value of the AddLocation function in order to update the location with it's location id.
```c#
newLocation = foundry.AddLocation(newLocation);
```
Once you add the location, the list of available locations in the API will also be updated.
### Updating an existing location
```c#
// Make some change(s) to the user (ex. location.Name = "Test Location (UPDATED)")
foundry.UpdateLocation(location)
```