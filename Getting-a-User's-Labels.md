
In order to access a user’s label, we must first retrieve the user (you can do this in a variety of ways). After calling your desired user, instantiate a new list that takes in the Label class, and set it equal to user.Labels. Using an enhanced for-loop, you can loop through the list to retrieve each label of a user.

API foundry = new API(accountSid: client_id, secretKey: client_secret, BaseUrl: endpoint);
var user = foundry.GetUserById("4f722024-35d0-4e4b-b439-2304288c3740");
            List<Label> label = user.Labels;
            foreach(Label l in label)
            {
                Console.WriteLine("ID: " + l.Id);
                Console.WriteLine("Name: " + l.Name);
                Console.WriteLine("Category ID: " + l.CategoryId);
                Console.WriteLine("Category Name: " +l.CategoryName);
            }
