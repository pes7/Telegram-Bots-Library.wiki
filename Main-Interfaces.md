The main Base Interface of Bot, that was inherited in BotBase.cs
``` c#
    public interface IBot
    {
        string Key { get; set; }
        string Name { get; set; }
        string NameString { get; set; }
        string UserNameOfCreator { get; set; }
        Random Rand { get; set; }
        Telegram.Bot.TelegramBotClient Client { get; set; }
        Thread TimeSynk { get; set; }
        WebHook WebHook { get; }
        List<Message> MessagesLast { get; set; }
        List<dynamic> MessagesQueue { get; set; }
        List<Command> ActionCommands { get; set; }
        List<UserM> ActiveUsers { get; set; }
        List<Exception> Exceptions { get; set; }
        List<IModule> Modules { get; set; }
        GList<SynkCommand> SynkCommands { get; set; }
        T GetModule<T>() where T : IModule;
        Action OnWebHoockUpdated { get; set; }
        int RunTime { get; set; }
        string TimeToString(int i);
        void setModulesParent();
    }
```
Interface of all modules in bot library.
``` c#
    public interface IModule
    {
        string Name { get; set; }
        IBot Parent { get; set; }
        System.Type Type { get; set; }
        List<Thread> MainThreads { get; set; }
        void Start();
        void AbortThread();
    }
```
Inteface of all commands.
``` c#
    public interface ISynkCommand
    {
        TypeOfCommand Type { get; set; }
        TypeOfAccess TypeOfAccess { get; set; }
        List<string> CommandLine { get; set; }
        string CommandName { get; set; }
        Delegate doFunc { get; set; }
        string Description { get; set; }
    }
```
[Next Page](https://github.com/pes7/Telegram-Bots-Library/wiki/Interesting-Classes)