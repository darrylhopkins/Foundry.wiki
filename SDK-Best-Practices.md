This page outlines some best practices for using the SDK. The main focus of these best practices is to use the SDK in an efficient manner to minimize unnecessary API calls and avoid rate limit violations. If your SDK request causes a `FoundryException.ErrorCode` of `429`, this means you have exceeded the API rate limit.

General tips:

* Avoid instantiating a new [API](API) for every operation. Instead, in your main process, instantiate the API once and pass that API object into any subroutines. The reason for this is that when you instantiate an API, it makes an internal call to `GetLocations` and caches those values internally into object memory, which saves a lot of overhead in making repeated API calls to retrieve Locations. As such, if you instantiate new APIs over and over, then you're sending unnecessary API requests.
* If your integration routine needs to get [Categories and Labels](Categories-and-Labels), make a single `GetCategories` call to do so, and cache or save those values into your local program. Do not call that method over and over.
* If you are synching users, then attempt to page through multiple users with `GetUsers` instead of getting a single user per request via `GetUserById` or `GetUserByEmail`.
* If you still receive `429` errors, then you may need to implement a throttling routine or an exponential backoff. See [Foundry API Response Error 429 “Too Many Requests”](https://resources.everfi.com/help/technical-integrations/api/foundry-api-response-error-429-too-many-requests/) in the EVERFI Foundry knowledgebase for more guidance.

## Code examples

### Optimized code sample

Here is a highly simplified program to update users. You will of course need to adapt it to your own needs and implement additional sophistication such as error handling, etc.

This code illustrates the following best practices:

* Instantiates the API once
* Retrieves categories once
* Gets the users via `GetUsers()` instead of sending an API request to retrieve one user at a time

```c#
public void UpdateEmployees()
{
   API api = new API("abc", "123", "https://api.fifoundry.net");
   List<Categories> cats = api.GetCategories();

   List<User> users = GetUsersToUpdate();

   foreach(User u in users)
   {
      UpdateEmployee(u, api, cats);
   }
}

public void UpdateEmployee(User myUser, Foundry.API api, List<Foundry.Categories> categories)
{
   myUser.FirstName = employee.first_name;
   myUser.LastName = employee.last_name;

   // Set user's location. Note that this method does NOT send an API request because
   // the API object caches this information internally
   myUser.Location = api.GetLocationByExternalId(employee.location_code);

   // find the Category we want to update
   Category myCat = cats.Find(x => x.Name == "Start Year");

   // Find the specific Label in the Category:
   Label myLabel = myCat.Labels.Find(y => y.Name == "2021");

   // check to see if user already has this label
   if(!myUser.Labels.Contains(myLabel))
   {
      // if user already has a Label in the same category, then you must remove the other Label first
      // because a User may have at most on Label per parent Category:
      Label otherLabelInSameCategory = myUser.Labels.Find(x => x.CategoryId == myLabel.CategoryId);
      if(otherLabelInSameCategory != null)
      {
         myUser.Labels.Remove(otherLabelInSameCategory);
      }
      
      // add the Label
      myUser.Labels.Add(myLabel);
   }

   // Set the user's roles
   myUser.UserTypes = FigureOutUserTypes(employee);

   // update the user in a try/catch
   try
   {
      api.UpdateUser(myUser);
   }
   catch(FoundryException fe)
   {
     // figure out what to do with the FoundryException
     Console.WriteLine(fe.Message);
   } 
   catch(Exception fe)
   {
     // figure out what to do with the generic Exception
     Console.WriteLine(ex.Message);
   } 
}

/// Determines a user's type/role e.g. supervisor, non-supervisor, admin, etc.
private void FigureOutUserTypes(Employee e)
{
   // do something....
}

/// Returns a list of Foundry users who need to be updated
/// Retrieve the users via paging through GetUsers and identifying
/// any users who need to be updated
private List<User> GetUsersToUpdate()
{
   // retrieve the Users who need an update...
   // you will need to flesh this out..
   return listOfUsers;
}
```

### Poorly performing code sample

The following code, a variation of the sample above, does not perform well because:

* It will trigger excessive API calls by instantiating the SDK class over and over in the subroutine named `UpdateEmployee`.
* It will trigger excessive API calls by running `GetCategories` over and over in the subroutine.
* For a sync of many users, retrieving the users via `GetUsers` is preferable to `GetUserById` and `GetUserByEmail` because you can get up to 100 users per API request, instead of getting only one user per API request.

```C#
public void UpdateEmployees()
{
   List<Employee> employees = MyListOfEmployees();

   foreach(Employee in employees)
   {
      UpdateEmployee(e);
   }
}

public void UpdateEmployee(Employee e)
{
   API api = new API("abc", "123", "https://api.fifoundry.net");
   List<Categories> cats = api.GetCategories();

   User myUser = GetUserById(e.foundry_user_id);
   myUser.FirstName = e.first_name;
   // update various other fields....

   myUser = api.Update(myUser);
}
```
