Nylon Syntax is a way for you to dynamically alter the text in your game based on the characters participating in a scene and the surrounding game state.

You might use Nylon Syntax to randomly select from a number of worlds, insert character names and descriptors, read scene variables, and more.

The Nylon Text Parser can be extended to suit your need. Either with custom patterns, or by adding new functionality to the existing nylon syntax.

**Here's a a sampling of some simple use cases for Nylon Syntax:**

```
Hello my name is {player|name}!
Today is {rng|sunny|cold|overcast|hot}!
The chest is {if|chest_scene|chest_opened|already open|closed}.
```

**Which creates:**

```
Hello my name is Ramina!
Today is hot!
The chest is already open.
```

Nylon Syntax is read only. This means that while it can access and see the properties of your scenes, characters, and game, it can not alter them. To do that I encourage the use of specialized Nylon Nodes.

The reason for this is to keep it simple. Writers shouldn't need to program, and text should stay as readable as possible.

`You see {char_a|name}, {char_a|heshe} is wearing a {char_a|armor}.`

You see Ramina, she is wearing a leather coat.

The default Nylon Syntax is currently somewhat verbose. But you could easily add aliases for common operations.

`You see {ca|name}, {ca|heshe} is wearing a {a|armor}.`

---

Detailed Example uses of the built in Nylon Syntax are documented in the Example Scenes provided as part of Nylon-Core or the Nylon Example project.