using dependency injection is simple, for any value you want to inject, just declare ``@Field @Inject Type value`` into your script.

here is the example from `math/minus.groovy`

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
void minus(CommandSender sender, @CommandArg('one') int a, @CommandArg(value = 'two', optional = true) int b = 3) {
    sender.sendMessage("$a - $b = ${mathService.minus(a, b)}")
}
```

because declare a variable in the groovy script will be declared as a local variable, so you must add `@Field` to transform the local variable into a field.

### Where I can use `@Inject`

any groovy scripts defined from Groovier plugin folder (except `grapesConfig.groovy`, it just a config)

### What I can use with `@Inject`?

- any service classes declared from `services` folder
- JavaPlugin for spigot, Plugin for bungeecord
- any external class bind with GroovierAPI (if any)


