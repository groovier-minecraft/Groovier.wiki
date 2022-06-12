First, start the server.

![image](https://user-images.githubusercontent.com/6276840/173225201-f2b7d915-c7e1-40c7-ac04-382436091324.png)

you will see a bunch of script types have been loaded, and some lifecycle script demo printing on the screen.

### Modify LifeCycle Scripts

Now let's say we would like to edit the message when the script loaded

![image](https://user-images.githubusercontent.com/6276840/173225257-25a0837e-00f3-4c5c-8235-bc0d54239419.png)

on the ``scriptLoaded`` method, let add one more line to print:

```groovy
@OnScriptLoad
void scriptLoaded(){
    plugin.logger.info("script loaded! printed from groovy script")
    plugin.logger.info("this message is added after server started") // added
}
```
next on the console, execute ``/groovier reload``

![image](https://user-images.githubusercontent.com/6276840/173225337-436350a8-c308-4680-9a09-d4faa6200d46.png)

you can see the message has been printed to the console.

### Modify Command Scripts

In default, the /math command contains two sub commands, `add` and `minus`

![image](https://user-images.githubusercontent.com/6276840/173225390-5c135a38-9b36-4e62-88ed-4405b68b1748.png)

now we can try to rename the groovy file from `add` to `plus` by using `refactor` -> `rename`

![image](https://user-images.githubusercontent.com/6276840/173225441-5ceb249a-f8b0-49c8-827c-864598319987.png)

after that, execute `/groovier reload` in the console

![image](https://user-images.githubusercontent.com/6276840/173225465-73fe5fa9-5e37-4a76-ab34-ed0c07dbc4f3.png)

now you can see the sub-commands have been changed.

