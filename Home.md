Welcome to the Typc wiki!

This wiki contains everything that didn't fit in the README file.

# About

This section explains a few details about the program, along with some lore.

## Purpose

Typc was created to address the lack of open-source, command-line-based typing
trainers. While there are alternatives built with languages like Rust (e.g.,
Typerr), they often require additional dependencies. By building Typc in C, it
can be easily cross-compiled and offers high performance without extra
installation overhead.

## Naming

The name "Typc" is inspired by an existing Rust typing trainer named Typerr.
The name was adapted by modifying it slightly and appending a "C" to signify
that this program is written in C.

# Features

This section explains all the features that the program has. If you just want
to get the program up and running, see the **Installation** section.

## Randomization

The random number generator is seeded with the current time, ensuring a
different order of text selection each time you run the program. To ensure
efficiency - especially with large texts - [Reservoir sampling](https://en.wikipedia.org/wiki/Reservoir_sampling) is used.

## CLI

The program has a basic parser with a few arguments. See details in the
**Usage** section.

## Results page

When you finish a text, a results page shows up, telling you how you did in the
form of metrics such as WPM, CPM, etc.

### Words per minute

This metric calculates the number of words you would have typed in 1 minute.

### Characters per minute

This shows the number of characters you would have typed per minute.

### Accuracy

Accuracy is determined by the number of correctly typed characters relative to
the total characters in the text:

$$
accuracy = \frac{correct\text{ }characters \cdot 100}{total\text{ }characters}
$$

### Consistency

Consistency measures the proportion of keystrokes made without errors, even if
the mistakes were later corrected:

$$
consistency = \frac{(keystrokes - errors) \cdot 100}{keystrokes}
$$


# Installation

As of commit [c3e1972](https://github.com/JoshAU-04/typc/commit/c3e1972ccd9eeaf8c4789952fd0cfc65657d20a4) you can now install the program globally (at least on Linux). This is done with `sudo make install`. A few things to note about this though. It'll install the executable into `/usr/local/bin/typc`, and everything else is installed into `/usr/local/lib/typc`

> [!IMPORTANT]
>
> Running from source will require you to run the executable *inside* the
> directory that you've cloned.

# Usage

This section explains how to use the program.

## Arguments

Key arguments that exist in the limited CLI parser that the program provides.

### Wrap text with `--wrap`

You can wrap text by launching with the `--wrap` argument. Like so:

```sh
typc --wrap
```

> [!NOTE]
>
> By default the `--wrap` argument is not enabled.

### Additional debug output using `--debug`

You can enable debug mode with `--debug`. This'll show additional output that
is relevant for when you're trying to solve an issue. If there's a serious issue,
[create a ticket](https://github.com/JoshAU-04/typc/issues).

## Adding Texts

Adding new texts is straightforward. Create a new file in the `texts` directory.
While you can name the file anything, it's best to use descriptive names. For
example, if the text is a Bible verse, you might name it
`bible_verse_corinthians_12.txt`. The default texts are similarly named to
reflect their content.
