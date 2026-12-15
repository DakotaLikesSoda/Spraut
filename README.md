# A short explanation of the syntax and modularity of Spraut

# Syntax
This is incredibly simple.

Command name (inputs) {code to be ran under the authority of the command}; <- semicolon not necacerry in all cases but add it anyways.

This programming language has a stupidly simple syntax. Anything that isn't hardcoded into the language is inside paranthesis or curlies (with the exception of custom functions.)

The command name is always at the beginning of the command. It tells the intrepeter how to handle the following inputs/curlies if applicable.

Inputs are provided in paranthesis and are utilized by specific commands. you can use another command's output as an input by surrounding it with <> and omiting the semicolon. (examples below)
print (hello); <- regular ahh input
set var (hello count) to (<var(greetings)>)

curlies are passed to functions to execute on their own terms and in their own ways. (example below)
if (true) {
print (this is TRUE);
};

# Modularity
You'd probably like to use commands not provided by default in Spraut, which I have accounted for.

You can add command packs by downloading their sb3 files and backpacking the script(s) you need. Then in the "Modules" custom block in the interpreter, add your new pack's block and plug in the "Line" "Nested?" and "Pararent Lino" (It is supposed to be parent line, however I tried to make them look distinct because I was having trouble with stuff.)

You can also write your own packs by modifying the template provided!

# Other
you are allowed to put anything you want between inputs as long as it's not a symbol used internally, like the parenthesis, semicolons, or vertical bars. you can also spread it across as many newlines as you want! you can have a full game in one line. it definitely won't be one command, though.
COMMENTS ARE NOT YET A THING, THOUGH TEXT WITH NO PROPER COMMAND NAME CAN BE USED AS COMMENTS. JUST BE CAREFUL FOR NOW 

That is all I will explain here. The programming language documents itself through the help command. simply type either of the following into the terminal interface:
help
help (_); (the underscore is a special case that prints all of the data available. command lists, and specialized command info.)
help (INSERT THE NAME OF A SPECIFIC COMMAND)
