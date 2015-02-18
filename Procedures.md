#### `checkDirectory: name$, label$`

`include ../../procedures/check_directory.proc`

This procedure is to be used when receiving the path of a file as an argument 
in an initial `form` block. Traditionally, one can find scripts with something 
like `/path/to/directory/` hardcoded as the default value of the scripts 
argument, so that the specific user can change it appropriately.

This means the user needs to be able to type (or copy and paste) the full path
from somewhere, which is not always easy.

A solution is to enter the path using Praat's directory selectors, but if the
user does know the full path to the directory, they will still have to use the
selector to traverse the tree until the appropriate directory. Additionally, 
this makes it impossible to pass the path as an argument to the script from a 
terminal.

This script solves this by providing the best of both solutions.

Given the string `name$`, the procedure tests if it is the empty string. If it
is (ie, if the user did not specify a path) the script opens a directory 
selector using the string in `label$` as the title text.

If the user cancels this selector, the script exits. Otherwise, the internal
variable `.name$` will hold the directory. This script also makes sure the
resulting variable has a trailing `/`.

Usage:

~~~~
form Enter a path...
  sentence Path
endform

include ../procedures/check_directory.proc

@checkDirectory: path$, "Choose a directory..."
path$ = checkDirectory.name$
~~~~

#### `checkFilename: name$, label$`

`include ../../procedures/check_filename.proc`

This procedure is to be used when receiving a filename as an argument in
an initial `form` block. Traditionally, one can find scripts with something
like `/path/to/file` hardcoded as the default value of the scripts argument, so
that the specific user can change it appropriately.

This means the user needs to be able to type (or copy and paste) the full path
to the file from somewhere, which is not always easy.

A solution is to enter the file's path using Praat's file selectors, but if the
user does know the full path to the file, they will still have to use the
selector to traverse the tree until the appropriate file. Additionally, this
makes
it impossible to pass the path as an argument to the script from a terminal.

This script solves this by providing the best of both solutions.

Given the string `name$`, the procedure tests if it is the empty string. If it
is (ie, if the user did not specify the path to a file) the script opens a file 
selector using the string in `label$` as the title text.

If the user cancels this selector, the script exits. Otherwise, the internal
variable `.name$` will hold the path to the file.

Usage:

~~~~
form Enter a file path...
  sentence File
endform

include ../procedures/check_filename.proc

@checkFilename: file$, "Choose a file..."
file$ = checkFilename.name$
~~~~

#### `comparePraatVersionString: a$, b$`

`include ../../procedures/require.proc`

Given two strings formatted like the Praat version string (eg, "A.BB.CC"), the
procedure checks which one is "newer".

The test results in 1 if `a$` is greater than `b$`; -1 if `b$` is greater than
`a$`, and 0 if they are the same. This result is stored in the internal
`.return` variable.

#### `countPointsInRange: tier, start, end`

`include ../../procedures/count_points_in_range.proc`

Called with a `TextGrid` object selected, the procedure counts the points in
the specified `tier` between the provided `start` and `end` times. The tier
must be a point tier.

If `end` is zero, the end will be the end of the TextGrid.

#### `extractStrings: regex$`

`include ../../procedures/extract_strings.proc`

Called with a `Strings` object selected, the procedure creates a new `Strings`
object which contains a subset of the strings in the original object. The
strings in this new object will be those that match the pattern prvided as
argument.

#### `findLabel: tier, target$`

`include ../../procedures/find_label.proc`

#### `findNthLabel: tier, target$, index`

`include ../../procedures/find_label.proc`

#### `findFromStart: tier, target$, after`

`include ../../procedures/find_label.proc`

#### `findFromStart: tier, target$, before`

`include ../../procedures/find_label.proc`

#### `makeTierTimesEqual()`

`include ../../procedures/make_tier_times_equal.proc`

#### `mktemp: template$`

`include ../../procedures/utils.proc`

Similar to mktemp(1), this procedure creates a temporary directory with a name
that is ensured to be unique. The process to generate the name is similar to
that used in mktemp(1): the provided string sets a template of the form
`fixedRANDOM` in which the `prefix` stays fixed and `RANDOM` part is made of
repetitions of the upper-case "X" up to the end of the string, which will be
replaced with a random string. The template must contain _at least_ 3
placeholders for random characters. The prefix can contain "X" characters, as
long as they are separated from the random part by a different character.

If provided with an empty string, the default template is `tmp.XXXXXXXXXX`.

The procedure generates names following that template and attempts to create a
new directory with that name under Praat's preferences directory. If the
directory already exists, a new name is generated and the process repeats up to
100 times.

On success, the procedure saves the full path of the created directory in the
internal variable `.name$`. If the procedure fails to find a suitable name, this
variable will be set to `undefined`.

#### `moveToZeroCrossings: tier, max_shift`

`include ../../procedures/move_to_zero_crossings.proc`

#### `numchar: string$, target$`

`include ../../procedures/utils.proc`

Counts the number of occurences of `target$` in `string$`. The resulting count
is stored in the internal variable `.return`.

Opposite to what the name might suggest, the procedure will also happily count
occurrences of targets made up of more than one character.

#### `pitchTwoPass: floor, ceiling`

`include ../../procedures/pitch_two-pass.proc`

#### `pwgen: length`

`include ../../procedures/utils.proc`

This extremely limited version of pwgen(1) currently acts simply as an alias for
`rndstr()`. Hopefully future versions will make it attempt some degree of
legibility, like the program that served as its inspiration.

The resulting string is stored in the internal `.return$` variable.

#### `require: version$`

`include ../../procedures/require.proc`

Ensures that the current version of Praat is `version$` or newer. The script
exits if this is not the case. If some other result is needed, consider using
[`comparePraatVersionString: a$, b$`](#comparepraatversionstring-a-b)

#### `rndstr: length, charset$`

`include ../../procedures/utils.proc`

Generates a random string with `length` characters derived from a set of
character sets. The desired character sets are specified by including the set's
id in the string passed as `charset$`.

The character sets are as follows:

~~~~
  id  characters
  ------------------------------
  a   abcdefghijkmlnopqrstuvwxyz
  A   ABCDEFGHIJKMLNOPQRSTUVWXYZ
  1   0123456789
  %   !?@#$%&+_
~~~~
    
If `charset$` is empty, the procedure will default to the lowercase alphanumeric
set (ie, `charset$ = "a1"`).

The resulting string is stored in the internal `.return$` variable.
    
#### `split: separator$, string$`

`include ../../procedures/utils.proc`

Splits `.string$` on `.separator$` and store each found element in `.array$` and
the length of `.array$` in `.length`.

**Example**
~~~~
# include ../../procedures/utils.proc

string$ = "for by with"
@split: " ", string$
for i to split.length
  appendInfoLine: split.array$[i], " the people" +
    ... if i = split.length then "." else "," fi
endfor
~~~~

Since `.length` stores the number of items separated by a string, it is always
equal to the amount of occurences of that string plus one, which means
it can be used to count occurences as well (but if that's what you want, you
might as well try [`numchar(string$, target$)`](#numchar-string-target)).

#### `toNonOverlappingIntervals()`

`include ../../procedures/to_non-overlapping_intervals.proc`

#### `zeropad: number, length`

`include ../../procedures/utils.proc`

Adds zeros to the left of `number`. To keep the zeros in place, the procedure
returns the modified value as a string, stored in the internal `return$`
variable.

The resulting string will have the number of characters specified in `length`,
but no attempt is made at determining whether or not the number contained in the
generated string is meaningful or not; this is left to the user.

This means that, if `length` is less than the number of digits in `number`, Bad
Things™ will happen:

~~~~
# include ../../procedures/utils.proc

@zeropad: "3.141592", 5
appendInfoLine: "π is... most definitely not ", zeropad.return$
~~~~
