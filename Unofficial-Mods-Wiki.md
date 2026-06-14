# Hi There!
This wiki is free for anyone to edit and/or add to, and will be a compilation of elements found in different mods and what they do.

# Legend
## Glyph Stuff
Glyphs are capable of having cells of multiple types, and I will be distinguishing them with shorthand. Each hex will be described by a double letter pair
### Letter 1: I/O significance
- I: if I is the first letter, this means the cell is input only
- O: if O is the first letter, this means the cell is output only
- B: if B is the first letter, this means the cell is both an input and an output
- N: if N is the first letter, this means the cell is neither an input or an output
### Letter 2: Hex Type
- I: if I is the second letter, this means the cell is an Iris
- B: if B is the second letter, this means the cell is a bowl
- H: if H is the second letter, this means the cell is a hole
- M: if M() is the second letter, this means the cell is multiple types, which the letters are in the parenthesis, (eg. a hex described as BM(IH), this means it is both input output, and also is an iris and a hole)
- D: if D is the second letter this means the cell is a "dead" cell, which does nothing but take up a space.
- O: if O is the second letter, this means the cell is some other thing, in which will be described in more detail.

Glyphs will also have the hexes described as H (for hex) 1-N, with N being the number of hexes of course, in order of top left to bottom right.

## General Definitions:

### Metallicity:
- Metallicity is a general property of all metal atoms and quix. It is used for multiple operations, and currently sits at a scale of -6 (anti-gold [AlchInv]) to 6.5 (Osmium [HM]). The standard 6 metals range from 1-6, Lead-Gold, with standard quicksilver being 1 metallicity as well.

### MetalV:
- MetalV, or Metal (Vanilla) is a shorthand for any metal found in the base game.

# Alchemical Inversions (AlchInv Abbrev.)
## Atoms
## Glyphs
### Glyph of Concatenation
![Glyph-Concat-Image](https://i.imgur.com/MjjiKS4.png)
- Hex Definitions:
  - H1-OI: See functions.
  - H2-IH: Accepts any metal atom from vanilla or from AlchInv, must be bonded to another metal atom that is being inputted into hex 3.
  - H3-IH: Accepts any metal atom from vanilla or from AlchInv, must be bonded to another metal atom that is being inputted into hex 2.
  - H4-IH: Accepts Yttrium only.
- Function:
  - The Glyph of Concatenation takes 2 bonded metal atoms and does simple metallicity math, adding together the metallicities to output a single metal of equivalent combined metallicity with hex 1. In order to trigger, there must as well be a yttrium available to consume on hex 4.

### Glyph of Conglomeration
![Glyph-Conglom-Image](https://i.imgur.com/RYJ6JSf.png)
- Hex Definitions:
  - H1-OI: Outputs Tenebrivex.
  - H2-IH: Accepts Vitae or Mors, opposite to hex 3. 
  - H3-IH: Accepts Vitae or Mors, opposite to hex 2.

### Glyph of Corrosion
![Glyph-Corros-Image](https://i.imgur.com/lmz9cGa.png)
- Hex Definitions:
  - H1-IH: Accepts An Anti-Metal or MetalV, opposite to hex 3.
  - H2-OI: See Function.
  - H3-IH: Accepts An Anti-Metal or MetalV, opposite to hex 1.
- Function:
  - The Glyph of Corrosion accepts an anti-metal and a base metal (it MUST be one anti metal and one base metal), and outputs a metal that is their sum. 
  - Special interaction: If you combine a metal with it's anti-metal counterpart, it produces yttrium, which is necessary to use concatenation.

# Neuvolics (NV Abbrev.)
## Atoms
## Glyphs
### Glyph of Consolidation
![Glyph-Consol-Image](https://i.imgur.com/34d8G9k.png)
- Hex Definitions:
  - H1-IH: Accepts Gelaron or Frixon, opposite to hex 3.
  - H2-OI: Outputs Zephiron
  - H3-IH: Accepts Gelaron or Frixon, opposite to hex 1.

### Glyph of Fixation
![Glyph-Fixate-Image](https://i.imgur.com/65ixg1K.png)
- Hex Definitions:
  - H1-OI: See Functions.
  - H2-NO: Empty hex that allows other pieces to be placed on it.
  - H3-NO: Empty hex that allows other pieces to be placed on it.
  - H4-IH: Takes Frixon, Gelaron, or a Neumetal. See Functions for more.
  - H5-IH: Takes Frixon, Gelaron, or a Neumetal. See Functions for more.
  - H6-IH: Takes Frixon, Gelaron, or a Neumetal. See Functions for more.
  - H7-NO: Empty hex that allows other pieces to be placed on it.
  - H8-NO: Empty hex that allows other pieces to be placed on it.
  - H9-OI: Outputs Zephiron.