# Application Commands
Application Commands are ways for users to interact with your application / bot. Discord Documentation about these are availabe [here](https://discord.com/developers/docs/interactions/application-commands#application-commands).
<br><br>
LApi provides two ways two different ways to manage these Commands: Either with the `Command Manager` or [[manually|Application Commands#Manually]] using requests and event listening.
## Command Manager
First make sure that you have the required dependecy in your project `'io.github.lni-dev:lapi-annotation-processor:1.0.1'`. If you are using gradle you can add it as dependency like this:
```
dependencies {
    annotationProcessor 'io.github.lni-dev:lapi-annotation-processor:1.0.1'
}
```
This will help LApi to automatically recognise your commands. If you cannot add a dependecy as annotation processor or your command classes require special constructors, you can add a [[custom command provider|Application Commands#Custom Command Provider]], to provide your commands to the LApi `CommandManager`.
### Creating your Command
First create a class for your command. Your class must extend from `BaseCommand` and must be annotated with the `@Command` annotation. It also must
have a default constructor or no constructor at all (java will create the default constructor implicitly):
```java
@Command
public class YourCommand extends BaseCommand {
    //...
}
```
### Custom Command Provider

## Manually