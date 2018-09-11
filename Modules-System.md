# Modules:
  ## Aim of Modules
  Module - this is individual structure of life in bot. Every module have acces to his parent - bot and their own space of memory. You can have access to every modul in Bot by use ```Bot.GetModule<ModuleName>()```.
  ## Create
  ``` c#
       public class SaveLoadModule : Module
      {
          public SaveLoadModule(int interV, int backupIntervalV) : base("SaveLoadModule", typeof(SaveLoadModule))
          {
              ...
          }
      }
  ```
  ## Add in Bot
  You can do it when you create bot.
  ``` c#
      modules: new List<IModule> {
                      new _2chModule(),
                      new SaveLoadModule(60,120),
                      new LikeDislikeModule("./like.bot"),
                      new VoteModule("./votes.bot","./voteslike.bot"),
                      new AnistarModule(),
                      new Statistic(),
                      new TRM()
                  }
  ```
[Next Page](https://github.com/pes7/Telegram-Bots-Library/wiki/Main-Interfaces)