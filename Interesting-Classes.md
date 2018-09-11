# ArgC
This class used for reading input of users in chat. It can read command classic input like "/command" and `Named` input like "botname command".
```c#
        public string Name { get; set; } // Name of command
        public string Arg { get; set; } // Argument of command
        public enum TypeOfArg { Default, Named } // Auto set
        public TypeOfArg Type { get; set; }
        public static string nameGet(User us); // Get name of user
        public static string usernameGet(User us); // Get user name of user, if he don't have - get name.
```
# UserM
This class used for holding users information with his avatar image. Inherit User from Telegram.Bot
```c#
        public string PhotoPath { get; set; } = null; // Path to photo
        public int MessageCount { get; set; } // Message count
        public List<long> FromChat { get; set; } // Chats that this user in
```
# UserSerializable
This class used for serializing both classes: UserM and User.
