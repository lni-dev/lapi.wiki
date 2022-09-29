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

## Manually