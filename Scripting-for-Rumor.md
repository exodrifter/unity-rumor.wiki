Rumor is a scripting language that is heavily inspired by [Ren'Py](https://www.renpy.org/). If you are used to scripting for that engine, then learning how to script in Rumor should be pretty easy. If you have never used Ren'Py, don't worry, this guide will do its best to tell you everything you need to know to get started.

- [The Stage](#The-Stage)
- [Commands](#Commands)
  - [$ (expression)](#expression)
  - [say](#say)
  - [add](#add)
  - [pause](#pause)
  - [choice](#choice)
- [Control Flow Commands](#Control-Flow-Commands)
  - [if else and elif](#if-else-and-elif)
  - [label](#label)
  - [jump](#jump)
  - [call](#call)
  - [return](#return)

<a name="The-Stage" />
# The Stage
The Rumor dialog system uses an abstract concept of a "stage". The stage is the current state of the dialog. For example, if someone says "orange", the stage now contains that person saying "orange". It's possible for multiple people to be saying something on the stage at once, as would be the case if people were speaking at the same time.

<a name="Commands" />
# Commands
A statement is something that can be understood by the Rumor dialog system. Every statement in Rumor starts with a command.

<a name="expression" />
## $ (expression)
The expression command starts with `$`. It executes any expression that follows it.

```
$ me = "Me"
```

In this case, you are setting the variable `me` to the value `Me`. For more information about expressions and how to use them, see the [Expressions](/exodrifter/unity-rumor/wiki/Expressions) page.

<a name="say" />
## say
If you want to say something, use the `say` command. The `say` command clears the previous stage, if there was any, and replaces it with the specified dialog.

```
say "Hello world!"
```

In this case, the stage is cleared, if there was any, and replaced it with the dialog "Hello world!". You can also specify a speaker:

```
$ me = "Me"
say me "Hello world!"
```

In this case, a speaker along with the dialog they said is added to the stage instead.

<a name="add" />
## add
The `add` command is like the `say` command, except it doesn't clear the previous stage. This can be used two different ways.

You can use it to show two people speaking at the same time.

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

When this is executed, the stage will contain the speaker "Me" saying "Hi...", and then the dialog system will wait for a second before showing the speaker "Me" saying "Hi... how are you?".

<a name="choice" />
## choice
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

<a name="Control-Flow-Commands" />
# Control Flow Commands
Control flow commands are more advanced, but also let you have more interactive scripts.

<a name="if-else-and-elif" />
## if, else, and elif
`if`, `else`, and `elif` can be used to choose different options depending on the value of a variable. For example:

```
$ foo = 3
if foo < 3:
    say "You don't have enough oranges!"
if foo == 3:
    say "You have just enough oranges."
if foo > 3:
    say "You have too many oranges!"
```

<a name="label" />
## label
A label is a location in the script that can be jumped to or called (which we are about to cover). Labels are also ways to categorize sections of code. You can add code to a label by indenting it (by either using tabs or spaces -- but pick one and stick with it!). For example:

```
label start:
    say "Hello world!"
    say "How are you today?"
    say "Do you have the oranges?"
```

<a name="jump" />
## jump
Normally, scripts in rumor execute starting from the top, and proceed line by line until it reaches the bottom. This flow can be altered with a `jump` statement. The `jump` command moves execution to whichever label is specified. For example:

```
label start:
    say "This dialog will never ever end."
    say "Isn't that great?"
    say "We can eat oranges for forever!"
    jump start
    say "This never gets executed"
```

<a name="call" />
## call
A `call` statement is like a `jump`, except that it will return to where you used the `call` command after the label has finished execution. For example:

```
$ s = "someone"
jump start
label forever:
    say s "This dialog will never ever end."
    say s "Isn't that great?"
    say s "We can eat oranges for- wait, where are you going?"
label start:
    call forever
say "You sigh in relief as you exit that deranged world."
```

In this example, the Rumor dialog system will first jump to the start label. Then, it will execute the children of the start label, which is the call command. The call command enters the forever label, prints the three lines of dialog in it, and then exits the forever label. Lastly, the Rumor dialog system will exit the start label and then print the last line of dialog.

<a name="return" />
## return
The return statement is used to exit the label early. For example:

```
label start:
    say "This will be printed."
    return
    say "This will never be printed."
say "This is still printed.
```

It can also be used to end execution, if used outside of a label

```
say "This will be printed."
return
say "The dialog has ended before this is printed.
```