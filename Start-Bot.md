# Startup
```c#
Bot = new Bot(
                key: "Your key",
                name: "botname",
                nameString: "String name of bot", //Expaple: Goloros, Rapira, Sistence, etc.
                usernameofcreator:"yourusername", //Can be null
                modules: new List<IModule> { //Some of ur modules
                    new SaveLoadModule(60,30*60),
                    new Statistic(),
                }
            );
```
# Activate Commands of modules
Yes, some modules have their own commands.
```c#
            Bot.SynkCommands.Add(Bot.GetModule<LikeDislikeModule>().Command);
            Bot.SynkCommands.Add(new Pes7BotCrator.Commands.Help());
            Bot.SynkCommands.Add(Bot.GetModule<Statistic>().CommandHelp);
            Bot.SynkCommands.Add(Bot.GetModule<Statistic>().CommandRuntime);
```
# In the end
```c#
Bot.Start();
```

[Next Page](https://github.com/pes7/Telegram-Bots-Library/wiki/Commands-Creating#first-of-all)