to use external dependencies for scripts, you need to use the Grapes API from groovy.

you may need to know a little basic about how to use Grapes API: http://docs.groovy-lang.org/latest/html/documentation/grape.html

For example, let's say you will need to use this library in your command script: https://github.com/mwanji/toml4j

To get started, add the `@Grab` annotation within your script.

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandScript
import org.bukkit.command.CommandSender

// add the external dependency
@Grab(group = 'com.moandjiezana.toml', module = 'toml4j', version = '0.7.2')

@CommandScript(description = 'test using toml (external dependencies)')
void toml(CommandSender sender){

}
```

Then, hover to `@Grab` and hit alt + enter, then hit `Grab Artifacts`

![image](https://user-images.githubusercontent.com/6276840/173235385-6fb1eda7-ae88-43c3-a810-9447110f53bd.png)

after that you are able to use the dependency:

```groovy
package commands

import com.ericlam.mc.groovier.command.CommandScript
import com.moandjiezana.toml.Toml
import org.bukkit.command.CommandSender

// add the external dependencies
@Grab(group = 'com.moandjiezana.toml', module = 'toml4j', version = '0.7.2')

@CommandScript(description = 'test using toml (external dependencies)')
void toml(CommandSender sender) {
    String toml = """
    name = "Mwanji Ezana"

    [address]
      street = "123 A Street"
      city = "AnyVille"
      
    [contacts]
      "email address" = "me@example.com"
    """
    
    var map = new Toml().read(toml).toMap()
    sender.sendMessage("After parsing toml: ")
    sender.sendMessage(map.toString())
}
```

execute the reload command in the console and try it out!

![image](https://user-images.githubusercontent.com/6276840/173235461-917fbe1b-e29e-4021-8091-6d95b6f3efdf.png)


### Using Dependencies In Global

In the above, because the `@Grab` annotation is defined in the `toml.groovy` script, if you use it in other scripts:

![image](https://user-images.githubusercontent.com/6276840/173235704-b47bd63c-1507-4626-941c-ee554bb6e28d.png)


it will still work. But after restart:

![image](https://user-images.githubusercontent.com/6276840/173235605-b9679c28-f34f-46a7-9cc7-eb246f9312ee.png)

to use the dependencies in global scope, you must add the `@Grab` into the `grapesConfig.groovy`

![image](https://user-images.githubusercontent.com/6276840/173235649-cb02fef2-1493-4302-9d1b-8ef59a18297f.png)

so it will work perfectly.

![image](https://user-images.githubusercontent.com/6276840/173235685-5d08ff03-20ab-4909-a588-642c2faebee7.png)















