If the SDK method you call fails, then the SDK may throw a FoundryException. Therefore, be sure to run your SDK calls in a try/catch statement. For example:

```c#
try
{
   user = api.GetUserById("4e288764-c47e-4d06-9bcd-defa9a5ade47");
}
catch(FoundryException ex)
{
   // Message
   var message = ex.Message;
   var httpStatusCode = ex.ErrorCode;
   var response = ex.Response;

  // iterate through any specific errors:
  foreach(ErrorMessage m in ex.ErrorMessages)
  {
     Console.WriteLine("Field name:" + m.FieldName);
     Console.WriteLine("Message:" + m.Message);
  }
}
```