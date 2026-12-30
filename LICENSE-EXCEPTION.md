# lfn Built Program Exception

Version 1.0

Programs that you build with lfn are yours to license as you like, although parts of lfn end up inside them. lfn itself stays under the GNU GPLv3.

This is an additional permission under section 7 of the GNU General Public License, version 3 ("GPLv3"). It applies to every file of lfn that is under the GPLv3, whether or not the file mentions it.

## Definitions

- **lfn**: the Lisp Flavoured Nim compiler, runtime and library distributed with this file, and modified versions of it that carry this exception.
- **Build Tool**: lfn, or another program that includes lfn, is itself distributed under the GPLv3, and builds programs from source code that its user supplies.
- **Built Program**: a program or library that a Build Tool produces from such source code, for example with `lfn compile` or `lfn run`.
- **Runtime Parts**: the parts of lfn, in source or binary form, that a Build Tool places in a Built Program or beside it for the program to run. They may include the runtime helpers and code expanded from lfn's preamble.

## Permission

You may convey a Built Program that contains or is combined with Runtime Parts under terms of your choice, and the GPLv3 does not apply to the Built Program because of them, provided that:

1. if you changed the Runtime Parts, you offer the source code of the changed Runtime Parts under the GPLv3; and
2. the Built Program's main purpose is not to offer lfn's own functions: compiling or interpreting Lisp or Nim, or serving as a library for that.

## What this does not cover

- Conveying lfn itself, changed or not.
- An application that imports or embeds lfn and is not a Built Program.

Both follow the GPLv3 alone.

## Your changes to lfn

If you modify lfn, you may extend this exception to your version, but you are not obliged to. If you do not, delete this file and the statements that refer to it from your version.
