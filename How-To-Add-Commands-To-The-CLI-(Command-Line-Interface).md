# How To Add Commands To The CLI (Command Line Interface)

> Often after adding a new feature you will need to add your command to the cli, allowing the end user to access it.

> QUICK-NOTE: Remember Your Command Class must implement the Command Interface !

> QUICK-NOTE: Remember to add your commands to the Commander setup method !

![Dilithium-cli](https://i.imgur.com/swRVbnZ.png)
### Creating the new Command Class

Every command used by the cli must implement the Command Interface.

`public class MyNewCommand() implements Command {`

Then you must **Add** the three required Command **interface methods**:
1. `public String getHelp();` - *returns a string, which should give user information on what this command does and how to use it*
2.  `public String[] getParams();` - *returns a list of all currently implemented parameters (including "-help" and "-params")*
3.  `public void run(String[] args);`- *This method is called (from the Commander class) when the command is run/executed.*

***

Tthe content of those methods should be pretty self explanatory, but here is an example of a hello world command:
```
@Override
public void run(String[] args){
       //check if command exists in params list
       if( !Arrays.asList(getParams()).contains(args[0]) ){
            Commander.CommanderPrint("ERROR ! unknown parameters...");
            Commander.CommanderPrint(Arrays.toString(getParams()));
            return;
        }
       
       //check if the user entered the hello parameter e.g. hello-world hello
       if(args[0].equals("hello"){
            Commander.CommanderPrint("...World");
            return;
        }

       //otherwise run default behaviour e.g. hello-world
       Commander.CommanderPrint("Hello World!");
       return;
}
```

As you can see the default method for printing is Commander.CommanderPrint(str_msg), though you can use a logger or System.out.println. 

Once your command has been created you need to add it to the command list...

***

### Adding your Command to the Command list
Open the Commander class (*org.dilithium.cli.Commander*) and locate the follow method:
```public void setup(){```

Finally you just have to add your command to the `cmds` ArrayList by appending:
`cmds.put("command-str", new myCommand());`

Your now all finished ready to run your command.

In the case that your command may throw an error type `debug-cli true` in the command line interface before you run our command; Debug mode will cause the program to potentially crash in the event of an error (and display reason for error), this is useful for debugging a newly added command.

***

You can see examples of Cli Command Classes here: [NodeCommand class](https://github.com/CryptoKass/dilithium/blob/master/src/main/java/org/dilithium/cli/commands/NodeCommand.java) and [WalletCommand class](https://github.com/CryptoKass/dilithium/blob/master/src/main/java/org/dilithium/cli/commands/WalletCommand.java)