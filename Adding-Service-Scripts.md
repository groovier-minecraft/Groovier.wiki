A service script is a script to do the business logic things which can be injectable into any script.

Here is the example from `service/mathService.groovy`

```groovy
package services


class MathService {

    int add(int a, int b) {
        return a + b
    }

    int minus(int a, int b) {
        return a - b
    }

}
```

the `MathService` is a simple service that can do the calculation. Instead of other types of scripts, you must declare the class in the service script in order to be injectable.

### Inject Services To Other Scripts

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

because declaring any variable inside the script will become a local variable instead of a field, so you must annotate `@Field` in order to transform a local variable into the field, then you can use the injection via annotate with `@Inject`.





