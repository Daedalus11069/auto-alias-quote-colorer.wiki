Auto Quote Colorer is an mIRC script that adds the `$chrcol` identifier. It lets you color the action text, quoted speech, and optional "thought" markers of a character's messages automatically from an alias.

## Contents

- [Installation](#installation)
- [Changing your aliases](#changing-your-aliases)
- [Syntax](#syntax)
- [Colorless text](#colorless-text)
- [Alternate symbols](#alternate-symbols)
- [Colored backgrounds](#colored-backgrounds)
- [Custom start/end markers](#custom-startend-markers)
- [Color number padding](#color-number-padding)

---

## Installation

1. Put `Auto_Quote_Colorer.mrc` into your mIRC scripts folder.
2. Load it in one of two ways:
   - Open the mIRC script editor, go to **Remotes**, then **File > Load > Auto_Quote_Colorer.mrc**.
   - Or open the script file, copy its contents, and paste them into your **Remotes**.
3. Go to the **Aliases** tab and change your aliases as described below.

## Changing your aliases

**Before** (or similar):

```
/aliasname /say <characterName> $1-
```

Example:

```
/ch /say <~Chris> $1-
```

**After**:

```
/aliasname /say $chrcol(<characterName>,actionColorNumber,speakingColorNumber,$1-)
```

Example:

```
/ch /say $chrcol(<~Chris>,10,14,$1-)
```

## Syntax

| Part                  | Meaning                                               |
| --------------------- | ----------------------------------------------------- |
| `/aliasname`          | The alias you will type                               |
| `<characterName>`     | The character name, including any brackets or symbols |
| `actionColorNumber`   | Color number for action text                          |
| `speakingColorNumber` | Color number for quoted (spoken) text                 |
| `$1-`                 | The text you type after the alias                     |

## Colorless text

If you want either color to be colorless, replace the number with the Control+K symbol.

---

## Alternate symbols

Starting in 1.3 you can specify extra symbols in groups. Each group is the symbol followed by its color, placed before the `$1-` parameter. The basic usage is unchanged.

```
/ch $chrcol(<~Chris Wales>,10,14,~,6,$1-)
/ch $chrcol(<~Chris Wales>,10,14,~,6,*,7,$1-)
```

> **Note:** 1.5 replaced this with the improved syntax below.

## Colored backgrounds

Because of how mIRC handles identifiers, a workaround is needed to use colored backgrounds. Build the `foreground,background` value with `$+` and `$chr(44)` (a comma):

```
/ch $chrcol(<~Chris Wales>,$+(10,$chr(44),7),$+(5,$chr(44),4),$1-)
```

or

```
/ch $chrcol(<~Chris Wales>,10 $+ $chr(44) $+ 7,5 $+ $chr(44) $+ 4,$1-)
```

## Custom start/end markers

The syntax for additional symbols was improved in 1.5. You can now control the start and end characters (other than quotes), and each may consist of multiple characters.

```
/A /say $chrcol(B,C,D,E{text}F,$1-)
```

| Part | Meaning                                                                 |
| ---- | ----------------------------------------------------------------------- |
| `A`  | Command to use                                                          |
| `B`  | Alias (character name)                                                  |
| `C`  | Preferred action color number (no Control+K symbol unless colorless)    |
| `D`  | Preferred quotation color number (no Control+K symbol unless colorless) |
| `E`  | Opening thought marker, such as `.oO(`                                  |
| `F`  | Closing thought marker, such as `)`                                     |

Color `E`, `F`, and `{text}` to match the color scheme you want.

Example:

```
/ch $chrcol(<~Chris Wales>,10,14,.oO({text}),$1-)
```

The additional snippets may contain normally color-coded text, as long as `{text}` appears between the start and end parts. Separate each additional snippet with a comma:

```
/ch $chrcol(<~Chris Wales>,10,14,.oO({text}),~{text}~,$1-)
```

> **Important:** `{text}` is a marker showing where to split. Do not replace the word `text` inside it.
