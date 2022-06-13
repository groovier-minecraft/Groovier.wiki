simply go to the `commands` folder and add a groovy script, in which the name will be your command name.

if you added on the top-level directory, it will be the root command.

For example, we would like to add the following commands

```
/help play - show how to play
/help about - show the about
/greeting - show the greeting message
```

in the `commands` folder, add a groovy script which named greeting:

![image](https://user-images.githubusercontent.com/6276840/173226362-6173c515-b31a-4dcf-b834-8661cdfa0aef.png)

![image](https://user-images.githubusercontent.com/6276840/173226373-ff69ab74-7441-44ea-b783-80729908a0d3.png)

first, define a method with any name, but it must use `CommandSender` on the first argument.

```groovy
package commands

import org.bukkit.command.CommandSender


void greeting(CommandSender sender){
    
}
```

then, annotate `@CommandScript` on the method, you can specify description and permission from the annotation.

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender

@CommandScript(description = 'greeting to sender')
void greeting(CommandSender sender){
    
}
```
then you can write the execution content inside the method

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender

@CommandScript(description = 'greeting to sender')
void greeting(CommandSender sender){
    sender.sendMessage("hello, ${sender.name}, greeing from groovy script!")
}
```

you can also add an argument by annotating with ``@CommandArg`` which accepts the basic types or the type described from the `arguments` folder as a method parameter type. 


```groovy
package commands

import com.ericlam.mc.groovier.command.CommandArg
import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender

@CommandScript(description = 'greeting to sender')
void greeting(CommandSender sender, @CommandArg('name') String who){
    sender.sendMessage("hello, ${sender.name}, greeing from $who!")
}
```

Showcase after plugin reloaded:

![image](https://user-images.githubusercontent.com/6276840/173226662-c01fae96-0b71-42f0-b9ba-4e029b88210c.png)

For the help commands, add a new folder (or package) to the `commands` folder

![image](https://user-images.githubusercontent.com/6276840/173226739-f1f10a48-75ea-4cd4-9ad3-942fd13128dd.png)

![image](https://user-images.githubusercontent.com/6276840/173226750-9174fda4-8e95-415b-ab4b-945837d2212f.png)

then add two scripts, which are ``about.groovy`` and ``play.groovy`` (as described above)

do the same pattern as we described in the `greeting` command

```groovy
package commands.help

import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender


@CommandScript(description = 'show the about')
void about(CommandSender sender) {
    sender.sendMessage("Groovier is a script plugin for Bukkit that creating native scripts without restart the server")
}
```

```groovy
package commands.help

import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender

@CommandScript(description = 'show how to play')
void play(CommandSender sender){
    sender.sendMessage("nothing to play!")
}
```

After reload, you can see there are two sub-commands on the help command

![image](https://user-images.githubusercontent.com/6276840/173226970-26f6e17d-86bd-430e-9b63-7ee2040fb2a3.png)

![image](https://user-images.githubusercontent.com/6276840/173226982-6c320ac4-843f-4093-b942-1a1c904d1c70.png)

### Using Command Arguments

The plugin has inbuilt basic types and some specific types described in the `arguments` folder.

Let's go to the ``math/minus.groovy`` defined from default.

```groovy
package commands.math

import com.ericlam.mc.groovier.command.CommandScript
import com.ericlam.mc.groovier.command.CommandArg
import groovy.transform.Field
import org.bukkit.command.CommandSender
import services.MathService

import javax.inject.Inject



// showcase for multiple commands
// and using dependency injection for service


@Field @Inject MathService mathService

@CommandScript(description = 'minus two numbers')
void minus(CommandSender sender, @CommandArg('one') int a, @CommandArg('two') int b) {
    sender.sendMessage("$a - $b = ${mathService.minus(a, b)}")
}
```

you can see it accepts two arguments, which are `<one>` and `<two>` which should be an integer for them.

so when you execute `/math minus 1 1`, it auto casting your string argument into an integer.

To make an optional argument, here is the example of changing the argument `<two>` to optional `[two]`:

```groovy
package commands.math

import com.ericlam.mc.groovier.command.CommandScript
import com.ericlam.mc.groovier.command.CommandArg
import groovy.transform.Field
import org.bukkit.command.CommandSender
import services.MathService

import javax.inject.Inject



// showcase for multiple commands
// and using dependency injection for service


@Field @Inject MathService mathService

@CommandScript(description = 'minus two numbers')
void minus(CommandSender sender, @CommandArg('one') int a, @CommandArg(value = 'two', optional = true) int b = 1) {
    sender.sendMessage("$a - $b = ${mathService.minus(a, b)}")
}
```

the usage will become ``/math minus <one> [two]``, which [two] is optional, and if you don't input the [two] argument, it will using the default value `1`


__**In order to use an optional command argument, the argument that is defined as optional must have a default parameter value**__ (as shown above that int b = 1)

here is another example of optional argument from `commands/info`


```groovy
package commands

import com.ericlam.mc.groovier.command.CommandArg
import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender
import org.bukkit.entity.Player


// showcase for custom argument parsing


@CommandScript(description = 'check player info')
void checkInfo(CommandSender sender, @CommandArg(value = 'player', optional = true) Player player = null){

    if (player == null && sender instanceof Player){
        player = (Player)sender
    } else if (player == null){
        sender.sendMessage("Please specify a player")
        return
    }

    sender.sendMessage("Player: ${player.name}")
    sender.sendMessage("UUID: ${player.uniqueId}")
    sender.sendMessage("GameMode: ${player.gameMode}")
}
```

the optional argument must have its default parameter value. If it doesn't have, assign a null value to the default.

the `org.bukkit.Player` type is provided from the `arguments` folder, which you can see in here:

![image](https://user-images.githubusercontent.com/6276840/173229162-f59bad39-654d-4f42-9141-40d21b3bf7ba.png)


### Gets the original `String[] args`

just simply use `List<String>` or `String[]` type as your Argument Type.

here is an example from `say.groovy`

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandScript
import com.ericlam.mc.groovier.command.CommandArg
import org.bukkit.Bukkit
import org.bukkit.command.CommandSender


// showcase for multi args

@CommandScript(description = 'say a message', permission = 'hello.say')
void say(CommandSender sender, @CommandArg('message') String[] message) {
    Bukkit.broadcastMessage("${sender.name} says: ${String.join(' ', message)}")
}
```

showcase

![image](https://user-images.githubusercontent.com/6276840/173229441-72392e45-cf9b-4cdc-9d7e-a02d6c8cca97.png)

