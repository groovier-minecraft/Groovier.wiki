an argument script is used when parsing a command argument which is defined from the command script method:

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandArg
import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender
import org.bukkit.entity.Player


// showcase for custom argument parsing


@CommandScript(description = 'check player info')
void checkInfo(CommandSender sender, @CommandArg(value = 'player', optional = true) Player player = null){ // the type Player is one of the argument type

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

to add an argument script, here is an example in `arguments/player.groovy`

```groovy
package arguments

import com.ericlam.mc.groovier.ArgumentParseException
import org.bukkit.Bukkit
import org.bukkit.entity.Player


Player apply(String arg){
    var player = Bukkit.getPlayer(arg)
    if (player == null){
        throw new ArgumentParseException("player ${arg} is not online or not exist.")
    }
    return player
}
```

to create an argument parsing script successfully, you must:

- create a method named exactly `apply` with accepting exactly one String argument
- the return type will be the type you want to parse with
- Use ArgumentParseException if failed to parse the argument because it will not throw the error to the console.










