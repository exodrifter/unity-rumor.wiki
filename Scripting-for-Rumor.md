Rumor is a scripting language that is heavily inspired by [Ren'Py](https://www.renpy.org/). If you are used to scripting for that engine, then learning how to script in Rumor should be pretty easy. If you have never used Ren'Py, don't worry, this guide will do its best to tell you everything you need to know to get started.

<a name="The-Stage" />
# The Stage
The Rumor dialog system uses an abstract concept of a "stage". The stage is the current state of the dialog. For example, if someone says "orange", the stage now contains that person saying "orange". It's possible for multiple people to be saying something on the stage at once, as would be the case if people were speaking at the same time.

<a name="Commands" />
# Commands
<a name="expression" />
## $ (expression)
You can also define variables with the expression command.

```
$ me = "Me"
```

Here we can see an example of an expression command, which starts with `$`. An expression command executes the expression that follows it. In this case, you are setting the variable `me` to the value `Me`.

<a name="say" />
## say
A statement is something that can be understood by the Rumor dialog system. Every statement in Rumor starts with a command. For example, if you want to say something, use the `say` command.

```
say "Hello world!"
```

The `say` command clears the previous stage, if there was any, and replaces it with the dialog "Hello world!". You can also specify a speaker:

```
$ me = "Me"
say me "Hello world!"
```

As you can see, commands be used in different ways. The `say` command can either take the dialog to say, or a speaker _and_ the dialog you want the speaker to say.

<a name="add" />
## add
The `add` command is like the `say` command, except it doesn't clear the previous stage. This is useful if you want to show two people speaking at the same time.

```
$ me = "Me"
$ you = "You"
say me "I'm speaking at the same time as you."
add you "Hello!"
```

When this is executed, the stage will contain the speaker "Me" saying "I'm speaking at the same time as you.", and then it will also contain the speaker "You" saying "Hello!"

The `add` command can also be used to append more dialog to the end of the previous say. This only works if the speaker is the same person.

```
$ me = "Me"
say me "Hi..."
add me "how are you?"
```

When this is executed, the stage will contain the speaker "Me" saying "Hi...", and then it will contain the speaker "Me" saying "Hi... how are you?".

<a name="pause" />
## pause
Sometimes it may be nice to pause execution of the script for a moment before continuing.

```
$ me = "Me"
say me "Hi..."
pause 1
add me "how are you?"
```

This will pause for a second before "how are you?" is added to the stage.

<a name="choice" />
# choice
The choice command is used to offer the player a choice between several options.

```
say "What would you like to do?"
choice "Open the closet":
    say "You open the closet."
choice "Go to the living room":
    say "You go to the living room."
choice "Eat an orange":
    say "You eat an orange."
```

Here, the player sees the dialog "What would you like to do?" right before being offered the choices "Open the closet", "Go to the living room", and "Eat an orange".

If the player chooses "Eat an orange", they will then see the dialog "You eat an orange.". None of the other paths are executed.