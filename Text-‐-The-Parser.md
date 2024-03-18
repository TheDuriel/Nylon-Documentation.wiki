# This page is out of date and currently being updated.

Note: While the parser is complete in its functionality. The exact naming of its components and how you use them is subject to change. Its all just a little awkward right now.

The Parser is how Nylon analyses your text and modifies it using Nylon Syntax. This document describes its basic functioning, and how you can extend it to add your own syntax.

This is primarily useful to allow Nylon to pull data from within your game, or to build specific text interactions.

You may add a feature that lets you check your characters health, and then dynamically adapts the text to represent it.

Example:

```
The man scrutinizes your appearance before offering a comment.
{if|player|is_damaged|"You don't look so good."|"Seems like you're fine."} He pauses.
"Take care before things become too much for you to handle."
```

Note that **large** conditional blocks like this should probably be managed using branch nodes. Allowing you to execute entirely different sequences of nodes.

### Parser Structure

By default, Nylon Core contains the following files relating to the parser:

```
NylonParser.gd -> NylonNylonParser # Silly, I know.
Parser.gd -> NylonParser
ParserHelpers.gd -> NylonParserHelpers
ParserStep.gd -> NylonParserStep

As well as the Character.gd Component class.
```

Note: These are likely to be restructured in the future to avoid weird naming conventions.

**NylonParser** is the root class of the parser. It defines the RegEx pattern used to detect Nylon Syntax. You may configure this by modifying the constants exposed at the top of the class.

Note: These may be moved to NylonConfig in a future version.

**ParserHelpers** contains example functions for common operations.

**ParserStep** defines a specific instance of syntax that the parser will scan for.

For example, the default steps are:
int, flag, str, if, rng, char

plus the following aliases for char:
player, chara, char_a, charb, char_b

**NylonNylonParser** extends NylonParser to implement the above NylonParserSteps.

### Extending the Parser

Expanding the default parser can be done at runtime by calling the following function on the Nylon Autoload:

```GDScript
# Construct a Parser Step
var step_prefix: String = "time"
var step_function: Callable = get_time
var step: NylonParserStep = NylonParserStep.new(step_prefix, step_function)

# Add the step to the existing parser
Nylon.nylon_parser.add_parser_step()
```

Note that the order in which step are added is also the order in which they are processed. This may be relevant when nesting patterns.

Alternatively you can create a new Parser from scratch by extending the NylonParser class. The recommended way to do this would be to:

1. Create a new class file for your new parser.
2. Copy the contents of NylonNylonParser into it.
3. Change the class name.
4. Append your custom parser steps in the ready function.

Note: The functions for your parser steps do not actually need to be part of the parser. They could be contained anywhere within your game.

### Parser Step Functions

This is an example for how you may design the get_time function described earlier.

```GDScript
func get_time(args: Array) -> String:
	# First, check that the correct number of arguments was provided.
	# Note that the prefix has already been stripped.
	# Not all functions demand arguments, or require a fixed size.
	if args.size() > 0:
		return "(Error: time wants 0 args, got %s)" % args.size()
	
	# Perform your data lookup or other operation.
	# In this case we want to query the Time of day in the Game.
	
	# Lets assume we have a Time object that stores the current time in Minutes.
	var minutes: int = Game.time.get_minutes()
	var day_time: int = minutes / 360
	
	match day_time:
		0:
			return "morning"
		1:
			return "morning"
		2:
			return "morning"
		3:
			return "morning"
	
	return "(Error: No time string for %s) % day_time"
```