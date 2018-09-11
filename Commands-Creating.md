# First of all
## We have some types of command bases
* Common Synk Command
* Query Synk Command for Inline Messages
* Query Synk Command for Buttons
* Allways in WebHook
* Service Synk Command
U can see it in SynkCommand.cs
## How to create command?
### Structure of commands adding.
```c#
public SynkCommand(
Action<Telegram.Bot.Types.Message, IBot, List<ArgC>> act, //Action of command
 List<string> cm, //Command names, that will be /command, but u can write just "command"
 TypeOfAccess access = TypeOfAccess.Public, //Acces to command
 string commandName = null, //String name of command for alternative input
 string descr = null, //Description of command
 bool clearcommand = true) //Clear command after input or nope
```
## We have some base Type of Access to Commands:
```c#
    public enum TypeOfAccess{
        Public,
        Hide,
        Admin,
        Named
    }
```
### 1. (command from module)
```c#
Bot.SynkCommands.Add(new SynkCommand(new WebmModule().WebmFuncForBot, new List<string>()
            {
                "/sendrandwebm"
            }, commandName:"картика", descr:"Webm с личной колекции."));
```
Or 
```c# 
Bot.SynkCommands.Add(Bot.GetModule<FunFunc>()._ChtoEto);
```
### 2. (Open Command)
```c#
Bot.SynkCommands.Add(new SynkCommand((Telegram.Bot.Types.Message ms, IBot parent, List<ArgC> args)=> {
                parent.Client.SendTextMessageAsync(ms.Chat.Id,"Слушаюсь, уже сплю...");
                Bot.GetModule<SaveLoadModule>().saveIt();
                Bot.Dispose();
                Application.Exit();
            }, new List<string>()
            {
                "_"
            },commandName:"спать", access:TypeOfAccess.Named, descr: "Бот ложиться спать."));
```