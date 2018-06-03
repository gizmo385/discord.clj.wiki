# Introduction

Discord.clj supports 3 primary ways for you to create custom extensions that for your bot. They each offer different tradeoffs and are good for different use cases.

1. Inline extension definitions
2. One-off command definitions
3. Large extension definitions

# Inline Extension Definitions

Defining extensions inline, at the same time that you create your bot, is the quickest way to get a basic bot off the ground. If you're trying to create a simple bot to handle a few basic tasks, then this is probably the best solution for you.

Here is an example bot:

### example.clj:
```Clojure
(ns example
  (:require [discord.bot :as bot]
            [discord.http :as http])
  (:gen-class))

(defn -main
  "Creates a new discord bot and supplies a series of extensions to it."
  [& args]
  (bot/open-with-extensions
    "TestDiscordBot" "!"
    :say    (fn [client message]
              (bot/say (:content message)))
    :botsay (fn [client message]
              (bot/say (:content message))
              (bot/delete message))
    :greet  (fn [_ _]
              (bot/say "HELLO EVERYONE"))
```

These inline extensions are created by using the `open-with-extensions` macro defined in the `bot` namespace. It takes 2 primary positional arguments, followed by a series of extension definitions. The first argument to the macro is the name of the bot and the second argument to the macro is the prefix that you want the bot to search for in front of all of your commands. In the code sample above for example, typing "say" won't cause the bot to do anything, but typing "!say" will cause the bot to pass that message onto the defined handler.

The pairs that are supplied to the macro are the name of the command followed by the implementation of the command. Each of these extension functions takes 2 arguments, the DiscordClient associated with the bot and the Message that triggered the extension. While these functions can be as complicated as you want to make them, they're not great for complex extension definitions, defining bots with extensive command sets, or for documenting the features available in your bot. If any of those features seem like they may be of use to you, then you might consider leveraging either of the solutions described below.

# One-off Command Definitions

One off command definitions are great if you have a large number of simple commands that you want your users to be able to run. Below is an example of a bot that includes a handful of these command definitions:

### example.clj:
```Clojure
(ns example
  (:require [discord.bot :as bot]
            [discord.http :as http])
  (:gen-class))

(bot/defcommand say [client message]
  "Tells the bot to echo back the content of your message."
  (bot/say (:content message)))

(bot/defcommand botsay [client message]
  "Tells the bot to echo back the content of your message and then deletes the user's original message."
  (bot/say (:content message))
  (bot/delete message))

(bot/defcommand working [client message]
  "Posts the awesome Star Wars \"IT'S WORKING\" gif into the channel."
  (bot/say "https://giphy.com/gifs/9K2nFglCAQClO"))

(defn -main
  "Creates a new discord bot and supplies a series of extensions to it."
  [& args]
  (bot/open-with-extensions
    "TestDiscordBot" "!"
    :greet  (fn [_ _]
              (bot/say "HELLO EVERYONE"))
```

As you can see, we've removed the `say` and `botsay` command definitions to the outside of our `open-with-extensions` call. This cleans up our definitions a little bit and also allows us to add a bit of documentation to our command so that when users check the bot's `!help` menu, they'll be able to get a better idea of what the command does. However, let's say you want to create a command that has a few subcommands that your users can run. For example, an `mod` extension which allows mods to quickly and easily kick, ban, and unban users. For something like that, we'll leverage the larger extension definitions.

# Large Extension Definitions

To use these larger extension definitions, we'll begin first by moving our extensions into a separate file. While this isn't absolutely necessary, it will make things easier when you start adding more and more custom extensions. First, we'll define a `custom-extensions` folder and create a `mod.clj` file.

Now, in our main entry point, we'll use the `from-files` macro to start our bot:

### core.clj:
```Clojure
(ns discord.core
  (:require [discord.bot :as bot]
            [discord.config :as config])
  (:gen-class))

(defn -main
  "Creates a new discord bot and supplies a series of extensions to it."
  [& args]
  (let [bot-name            (config/get-bot-name)
        prefix              (config/get-prefix)
        extension-folders   ["custom-extensions"]]
    (bot/from-files bot-name prefix extension-folders)))
```

When a bot is created using this macro, it will automatically load all clojure files in the supplied extension folders. This means that any command or extension definitions in those files will be available for us to use on our Discord server.

**WARNING:** Be careful when installing and using potentially malicious 3rd party extensions.

Now that we've got our bot up-and-running, let's create our extension:

### custom-extensions/mod.clj:
```Clojure
(ns custom-extensions/mod
  (:require [discord.bot :as bot]
            [discord.config :as config]))

(bot/defextension mod [client message]
  "Commands for common server adminstrative tasks."
  (:kick
    "Kicks the mentioned users from the server."
    (doseq [user (:user-mentions message)]
      (let [user-id (:id user)
            guild-id (get-in message [:channel :guild-id])]
        (http/kick client guild-id user-id))))

  (:ban
    "Bans the mentioned users from the server."
    (doseq [user (:user-mentions message)]
      (let [guild-id (get-in message [:channel :guild-id])]
        (http/ban client guild-id user))))

  (:unban
    "Unbans the mentioned users from the server."
    (doseq [user (:user-mentions message)]
      (let [guild-id (get-in message [:channel :guild-id])]
        (http/unban client guild-id user)))))
```

Now, when we launch our Discord bot, we'll interact with these extensions in a slightly different fashion. Instead of just calling `!unban` or `!kick`, we'll instead call `!admin unban` and `!admin kick` respectively. This is because the unban, ban, and kick commands are all subcommands of the admin extension. This allows us to large extensions which group common functionality under a single command. For more examples of this, check out the [alias](https://github.com/gizmo385/discord.clj/blob/master/src/discord/extensions/alias.clj) and [block](https://github.com/gizmo385/discord.clj/blob/master/src/discord/extensions/block.clj) extensions shipped with the bot.