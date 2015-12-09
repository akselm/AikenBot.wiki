#Creating an AikenBot plugin.

Prerequisites:
* Java compiler/source code editor (preferably, IntelliJ Idea, Eclipse, or Netbeans)
* Downloaded aikenbot api jar file
* Downloaded guava jar file

###Structure of an AikenBot application:

    + bot-plugins
         | ---------ExamplePlugin.jar
         | ---------AnotherPluginLoaded.jar
         | ---------AllJarsHereAreLoaded.jar
    +  lib
         | ---------guava.jar
         | ---------otherNecessaryLibs.jar
    |  AikenBot.jar
    |  AikenBotImplementation.jar`

This varies depending on the implementation. The structure here resembles the skype implementation.

###Structure of an AikenBot plugin:

* source code (main class extends Plugin)
* main.txt in the root directory of jar file

###Dependencies
You need to add both guava.jar and AikenBot.jar as libraries for your plugin to work. This is IDE-specific, so you might have to do some research on your own.

##Writing the plugin

    public class MyPlugin extends Plugin{
        @Override
        public String getName() {
            return "ExampleAikenPlugin";
        }

        @Override
        public String getAuthor() {
            return "akselm";
        }

        @Override
        public String getVersion() {
            return "0.1";
       }
     
       @Override
       public void onEnable(){
          System.out.println("My awesome plugin enabled!");
       }
    }

If you did everything right, there should be no errors in your IDE.

###Listening to Events
AikenBot uses guava's [Event Bus](https://code.google.com/p/guava-libraries/wiki/EventBusExplained) to handle chat events.

There are only two events, ChatPersonalMessageEvent and ChatGroupMessageEvent. Include one of these two as an argument to listen for the event:

    @Subscribe
    public void onPersonalMessage(ChatPersonalMessageEvent event){
        event.getMessage().reply("Hi, I'm the test bot!");
    }

You also need a @Subscribe annotation above the method. 
Thirdly, you need to register your class as an event listener. You must do this in the onEnable() method provided by the plugin so that it's not registered before the event bus is created.

    public void onEnable(){
        AikenBot.registerListener(this);
    }

Javadocs do not exist right now for the ChatMessage object that event.getMessage() returns, but the method names are pretty self-explanatory. If you are using an IDE that auto-suggests methods, you can figure out what you can do.

###All together

    public class MyPlugin extends Plugin{
        @Override
        public String getName() {
            return "ExampleAikenPlugin";
        }

        @Override
        public String getAuthor() {
            return "akselm";
        }

        @Override
        public String getVersion() {
            return "0.1";
       }
     
       @Override
       public void onEnable(){
          System.out.println("My awesome plugin enabled!");
          AikenBot.registerListener(this);
       }

       @Subscribe
       public void onPersonalMessage(ChatPersonalMessageEvent event){
          event.getMessage().reply("Hi, I'm the test bot!");
       }
    }


##Building
You may end up using maven or ant or another compiler, but anything will work, as long as the jar has all of your classes, and main.txt in the root directory of the jar file. 

###main.txt
main.txt must be a file with **only** one thing written in it, the path to your main class.

For example, if your main class was called `MyAwesomePlugin`, and your package was `code.aksel.plugins`, your main.txt would consist of the one line:
    code.aksel.plugins.MyAwesomePlugin

##Running

Put your new plugin jar in the bot-plugins folder of the implementation you're running, and get testing!  
