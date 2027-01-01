---
description: Find the C# type behind a type hash in a PurrNet Lion error message.
icon: hashtag
---

# Type Hash Resolver

Lion sends a number, the type's hash, instead of the name of a type. Some error messages only contain that number, for example when a type isn't registered. This tool tells you which type it is.

1. Open **Tools > PurrNet > Analysis > Type Hash Resolver**.
2. Paste the number from the message into **Hash ID**. Decimal, negative and `0x` numbers all work.
3. Press **Resolve**.

You see the type's name, its assembly, and whether it's registered with Lion. **Copy** copies the name, and **AQN** copies it with its assembly.

## Good to know

* **No match.** The type isn't in this project, or its assembly didn't compile. If the number came from another player, check that you both run the same version of the game.
* **It only looks things up.** It doesn't register the type or change your project.
