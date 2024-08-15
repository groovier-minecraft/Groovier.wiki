In order to write the groovy script with auto-completion and dependencies available, It is recommended to use an IDE to do the development.

All my tutorials will use IntelliJ IDEA as an IDE environment.

### Requirements

- JDK 18 (JDK 21~22 groovy v4 not supported)
- IntelliJ IDEA (or other similar tool)
- [Groovy SDK v4.x](https://groovy.apache.org/download.html)
- [Apache Ivy](https://ant.apache.org/ivy/download.cgi) (may need)

### Open with Groovier plugin directory

In your IntelliJ IDEA, click `File` and `Open`

![image](https://user-images.githubusercontent.com/6276840/173223547-1322865f-ee2f-4bdc-96fd-40d7bac3f05c.png)

select the Groovier plugin folder from your server, then click `ok`

![image](https://user-images.githubusercontent.com/6276840/173223571-c799be3d-e13f-4375-8606-27dd285ca382.png)

after created, the project will be loaded

![image](https://user-images.githubusercontent.com/6276840/173223596-75588d5b-ca23-474e-8ede-27a3e92fe6a1.png)

`.idea` and `.iml` will be added to the directory, but we can just ignore them.

clicked into one of the groovy scripts, you will see there are a bunch of redlines.

![image](https://user-images.githubusercontent.com/6276840/173223646-d5b65e49-3e77-4629-9bb2-c2cd6491edee.png)

To configure groovy SDK, click the blue bar and locate your groovy SDK path, then `OK`

![image](https://user-images.githubusercontent.com/6276840/173223672-7d0992da-f618-4b62-ba31-8c10f97625ef.png)

Now you can go to the `grapesConfig.groovy`

![image](https://user-images.githubusercontent.com/6276840/173223974-f1c0bec7-271e-4848-bb12-342e6b0d4063.png)

To avoid the java keyword being redlined, you should configure your java SDK, which goes to `File` -> `Project Structure`

![image](https://user-images.githubusercontent.com/6276840/173223754-d3b0af42-ed1a-4710-94f5-e6cce959298b.png)

select the JDK version and `Apply`

![image](https://user-images.githubusercontent.com/6276840/173223770-568442ce-0956-477e-b952-f2c7b812790e.png)

now the java. redline should be gone

![image](https://user-images.githubusercontent.com/6276840/173224001-862decd2-f8a5-447f-895f-95185733b239.png)

### Grab Artifacts

In order to grap artifacts from github maven package, go to `~/.groovy` (or specific `.groovy` directory) to create a file called `grapeConfig.xml`

`~/.groovy/grapeConfig.xml`
```xml
<ivysettings>
  <settings defaultResolver="downloadGrapes"/>
  <!-- add github credentials here -->
  <credentials host="maven.pkg.github.com" realm="GitHub Package Registry" username="GITHUB_USERNAME" passwd="GITHUB_PAT" />
  <resolvers>
    <chain name="downloadGrapes" returnFirst="true">
      <filesystem name="cachedGrapes">
        <ivy pattern="${user.home}/.groovy/grapes/[organisation]/[module]/ivy-[revision].xml"/>
        <artifact pattern="${user.home}/.groovy/grapes/[organisation]/[module]/[type]s/[artifact]-[revision](-[classifier]).[ext]"/>
      </filesystem>
      <ibiblio name="localm2" root="${user.home.url}/.m2/repository/" checkmodified="true" changingPattern=".*" changingMatcher="regexp" m2compatible="true"/>
      <!-- TODO: add 'endorsed groovy extensions' resolver here -->
      <ibiblio name="ibiblio" m2compatible="true"/>
    </chain>
  </resolvers>
</ivysettings>
```

- GITHUB_USERNAME: use the github username (not display name)
- GITHUB_PAT: personal access token **with read packages permission***

after adding config, now point the cursor to whether `@Grab` or `@GrabResolver` annotated from `grapesConfig.groovy`, then click alt + enter.

**(You may also need to add __apache ivy__ to your libraries in order to Grab Artifacts)**

then you will see the Grab Artifacts keywords, select, and hit Enter.

![image](https://user-images.githubusercontent.com/6276840/173224010-8b4d23ac-416a-4f27-bd2c-1873da090488.png)

grapesConfig.groovy contains all basic dependencies you will need to develop the script, which included spigot-API / bungee-API, and the API of groovier.

after that, you may also Grab other resolvers for other dependencies

![image](https://user-images.githubusercontent.com/6276840/173224151-c23b6ce3-71a7-4419-a4b1-5a6acc24e515.png)

so in ``grapesConfig.groovy`` it has two `@GrabResolver` that you may need to Grab two times.

now you should see the redlines is gone.

![image](https://user-images.githubusercontent.com/6276840/173224189-e1c5ffe9-29c4-4673-b2c0-23b877f5f347.png)


### Disabling keep default groovy scripts

To disable groovier from copying default groovy scripts to your plugin folder, just simply go to ``config.yml`` and change `CopyDefaults` to false.

![image](https://user-images.githubusercontent.com/6276840/173225571-c05e0117-fd11-4b6a-9228-b911a4350c35.png)





