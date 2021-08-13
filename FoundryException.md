If the SDK method you call fails, then the SDK may throw a `FoundryException` which is a subclass of a .net `Exception`. Therefore, be sure to run your SDK calls in a try/catch statement. For example:

```c#
try
{
   user = api.GetUserById("4e288764-c47e-4d06-9bcd-defa9a5ade47");
}
catch(FoundryException ex)
{
   // Message
   string message = ex.Message;
   int httpStatusCode = ex.ErrorCode;
   string response = ex.Response;

  // iterate through any specific errors:
  foreach(ErrorMessage m in ex.ErrorMessages)
  {
     Console.WriteLine("Field name:" + m.FieldName);
     Console.WriteLine("Message:" + m.Message);
  }
}
catch(Exception ex)
{
   // Catch a generic .net exception in the unusual case that the SDK itself throws an unhandled exception
}
```
In general, when the API responds to the SDK with a `4XX` or `5XX` status code, then the SDK will respond to your call by throwing a `FoundryException`.

## Properties

All properties are `get` only.

**Message** (string) - the error message. In some cases, if the API responded with multiple error messages, then the messages will be concatenated.

**ErrorCode** (int) - corresponds to the http status code in the API response, for example `404` for "Not Found".

**Response** (string) - the raw API response content, if any, for diagnostics. Expect this to be in JSON text format.

**ErrorMessages** (List<ErrorMessage>) - a list of 0 or more specific `ErrorMessage`s for further information.


**ErrorMessage**

**FieldName** (string) - if the request failed because of a specific field, then that field name will be provided.

**Message** (string) - the specific message.
