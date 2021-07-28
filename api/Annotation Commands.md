Annotation Commands are basically commands, but you use annotations to make it. You can also have tab completer without actually implementing it, all thanks to the power of annotations.

This API also have some downsides, such as ability to implement your own tab completer for a single argument (which might be possible in the future...)

# Imports
Annotation Commands uses these classes:
```java
import featherpowders.commands.ArgumentsMatch;
import featherpowders.commands.Command;
import featherpowders.commands.MatchingEntry;
import featherpowders.commands.Pattern;

// or you can just do this
import featherpowders.commands.*;
```

# Creating new command
To create new command using annotations, you simply extends ``Command`` from ``featherpowders.commands`` package:

```java
class MyCommand extends Command {
}
```

That's it. You've created new command.

# Register command
You can register command just like how you do with ``CommandExecutor``:

```java
getCommand("mycommand").setExecutor(new MyCommand());
```

Tab completer will be registered as well

# Add subcommand
To add subcommand, just add new method with ``ArgumentsMatch`` annotation:

```java
@ArgumentsMatch(pattern = {})
public void help(CommandExecutor sender) {
    sender.sendMessage("help message? nope!");
}
```

Everytime you run the command without arguments, it will send the message "help message? nope!" to you. Congrats! You've created your first subcommand

# Arguments matching
To actually make this API powerful, we've added arguments pattern annotation, which allow you to tell the API when to call your method. The annotation can be written like this:

```java
@ArgumentsMatch(pattern = { @Pattern(), @Pattern()/*, ...*/ })
public void myMethod(CommandExecutor sender) {}
```

Each pattern match with one argument. In this case, myMethod requires you to type in 2 arguments for the command for the method to be called.

## Literals
```java
@Pattern(literal = "literal")
@Pattern(literal = { "one", "two", "three" })
```

List of literals that the input argument must equals at least one of many literals declared inside ``literal`` array

```java
@ArgumentsMatch(pattern = { @Pattern(literal = "ban") })
public void banWho(CommandExecutor sender) {
    sender.sendMessage("ban who? you?");
}
```

## Contains text
```java
@Pattern(contains = "censoredword")
@Pattern(contains = { "one", "two", "three" })
```

List of texts that the input argument must contains all of them. In the second line, you must have ``one``, ``two`` and ``three`` in your argument (so ``onetwothree`` is valid, while ``one`` is not)

## Nothing
```java
@Pattern()
```

Accept all kind of arguments. This also won't give the user any suggestions, unless ``suggest`` is present

## Suggestions addition
```java
@Pattern(suggest = { "@a", "@e", "@s" })
```

Provide user with suggestions. You should use this if you don't declare argument check

## Command argument as method argument
```java
@Pattern(asMethodArg = true)
```

This will feed your method with command argument. It's always in ``String`` (subject to be changed in the future), and your method will be called with the command argument behind ``CommandSender``

```java
@ArgumentsMatch(pattern = @Pattern(asMethodArg = true))
public void ban(CommandSender sender, String playerName) {
    Player p = Bukkit.getPlayer(playerName);
    // ban player here
}
```

You must put your method arguments in order with what you've declared in ``pattern`` array. Here is the example:

```java
@ArgumentsMatch(pattern = { @Pattern(asMethodArg = true), @Pattern(asMethodArg = true) })
public void subcommand(CommandSender sender, String firstArg, String secondArg) {}
```

## Read everything until end
```java
@Pattern(readToEnd = true)
```

This will read everything until end of command. This pattern must be placed at the end of ``pattern`` array