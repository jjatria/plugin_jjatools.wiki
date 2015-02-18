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

Called with a ``TextGrid`` object selected, the procedure counts the points in
the specified `tier` between the provided `start` and `end` times. The tier
must be a point tier.

If `end` is zero, the end will be the end of the `TextGrid`.

#### `extractStrings: regex$`

`include ../../procedures/extract_strings.proc`

Called with a `Strings` object selected, the procedure creates a new `Strings`
object which contains a subset of the strings in the original object. The
strings in this new object will be those that match the pattern prvided as
argument.

#### `findLabel: tier, target$`

`include ../../procedures/find_label.proc`

Called with a `TextGrid` object selected, this procedure iterates through the
items in the specified tier (be these points or intervals) looking for the first
occurence of the string provided `target$` as a label.

The procedure searches the entire object, and returns as soon as a match is
found. The index number of the item whose label matches `target$` is stored in
the internal variable `.return`. If no match is found, the value of this
variable will be 0.

#### `findNthLabel: tier, target$, index`

`include ../../procedures/find_label.proc`

Similar to [`findLabel`](#findlabel-tier-target), but this procedure looks for
the _nth_ occurence of `target$` as a label. The occurence to find is specified
with the value passed as `index`.

The procedure searches the entire object, and returns as soon as a match is
found. The index number of the desired matching label is stored in the internal
variable `.return`. If no match is found, the value of this variable will be 0.

#### `findFromStart: tier, target$, from`

`include ../../procedures/find_label.proc`

Similar to [`findLabel`](#findlabel-tier-target), but instead of iterating
through the entire object, this procedure starts with the item specified in
`from`.

The procedure searches the remaining items in the object, and returns as soon as
the next match is found. The index number of the matching item is stored in the
internal variable `.return`. If no match is found, the value of this variable
will be 0.

#### `findFromEnd: tier, target$, until`

`include ../../procedures/find_label.proc`

Similar to [`findLabel`](#findlabel-tier-target), but instead of iterating
through the entire object, this procedure starts with the _last_ item in the
object and searches backwards until the item specified in `until`.

The procedure returns as soon as the next match is found. The index number of
the matching item is stored in the internal variable `.return`. If no match is
found, the value of this variable will be 0.

#### `makeTierTimesEqual()`

`include ../../procedures/make_tier_times_equal.proc`

Praat allows for tiers of different durations to be merged into a single
annotation file. However, this is contrary to the expectations of most
scripts in existence. Since it is also hard to check whether a given `TextGrid`
will suffer from this, this script extends all tiers of insufficient length
until they reach the duration of the longest.

The procedure acts inline on the selected `TextGrid` object.

#### `mktemp: template$`

`include ../../procedures/utils.proc`

Similar to [`mktemp(1)`][mktemp], this procedure creates a temporary directory
with a name that is ensured to be unique. The process to generate the name is
similar to that used in mktemp(1): the provided string sets a template of the
form `fixedRANDOM` in which the `fixed` stays fixed and `RANDOM` part is made
of repetitions of the upper-case "X" up to the end of the string, which will be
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

[mktemp]: http://linux.die.net/man/1/mktemp

#### `moveToZeroCrossings: tier, max_shift`

`include ../../procedures/move_to_zero_crossings.proc`

The procedure requires a selection of a `Sound` and a `TextGrid` objects.

Given a tier number to act upon, the procedure iterates through the items in the
corresponding tier in the selected `TextGrid` (intervals or points) and shifts
them to the nearest zero-crossing in the selected `Sound`.

The procedure measures things twice: the first time, it simply calculates what
the time shifts will be, and ensures none of them exceeds the value specified in
`max_shift`. If _any_ time shift would result in a larger shift than the
maximum, then _none_ are performed. A value of 0 forces shifts to take place.

If this check passes, then each corresponding point or interval boundary will be
shifted to the nearest zero-crossing. The selection remains unchanged.

#### `numchar: string$, target$`

`include ../../procedures/utils.proc`

Counts the number of occurences of `target$` in `string$`. The resulting count
is stored in the internal variable `.return`.

Opposite to what the name might suggest, the procedure will also happily count
occurrences of targets made up of more than one character.

#### `pitchTwoPass: floor, ceiling`

`include ../../procedures/pitch_two-pass.proc`

This procedure generates a Pitch object using utterance-specific estimations for
minimum and maximum f0. The estimation is done with an implementation of the
algorithm described in [Hirst (2011)][hirst2011] and
[De Looze and Hirst (2008)][delooze2008], and shared also in the
[mailing list][twopassmail].

The procedure is based on a two-pass process: first a Pitch object is generated
using  abroad range for the pitch estimation (initially of 60 to 700 Hz). From
the values detected by this first pass, the first and third quartiles are
derived and then corrected with a "floor factor" and a "ceiling factor". The
values obtained from this correction are then used for the much narrower range
used for the detection of a second Pitch object.

In their paper, De Looze and Hirst recommend a 0.75 factor for the floor value
and a 1.5 factor for the ceiling value, although they say that this value might
have to be increased for "expressive speech".

The two arguments to this procedure are these factors.

[hirst2011]: http://journalofspeechsciences.org/index.php/journalofspeechsciences/article/viewArticle/21
[delooze2008]: http://sprosig.isle.illinois.edu/sp2008/papers/id148.pdf
[twopassmail]: http://uk.groups.yahoo.com/neo/groups/praat-users/conversations/topics/6199

#### `pwgen: length`

`include ../../procedures/utils.proc`

This extremely limited version of [`pwgen(1)`][pwgen] currently acts simply as
an alias for [`rndstr()`](#rndstr-length-charset). Hopefully future versions
will make it attempt some degree of legibility, like the program that served as
its inspiration.

The resulting string is stored in the internal `.return$` variable.

[pwgen]: http://linux.die.net/man/1/pwgen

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

This procedure helps detect non-overlapping intervals in a multi-tiered
`TextGrid`. Executed with a selected `TextGrid` object, it will generate a new
`TextGrid` object with a single tier containing intervals obtained by "flattening"
those of all tiers in the original `TextGrid`.

Depending on the label of those intervals, it will be possible to determine
whether they were silent in the original (no label), whether they have an
overlap across tiers ("0" as the label), or whether they are a _non-overlapping
interval_, in which case the number of the tier in the original `TextGrid` to
which they correspond will be the label.

The procedure was written based on the scenario described in [this email] on the
mailing list, which is summarised below:

In a recording session with more than one talker, each speaker's interventions
are annotated in separate tiers on a `TextGrid` object.

~~~~
         |               |           |                                   |    |
    Mary | Hi there John |           | When were we going to meet for... |    |
         |             |          |  |                      |                 |
    John |             | Hey Mary |  |                      | At then o'clock |
~~~~

Run on that `TextGrid`, the procedure will generate a new annotation looking like
this:

~~~~
         |             | |        |  |                      |         |       |
 Overlap |      1      |0|   2    |  |          1           |    0    |   2   |
~~~~

This makes it possible to extract those parts in which a single speaker is
talking to concentrate the analysis on relatively clean data. 

[overlapmail]: https://uk.groups.yahoo.com/neo/groups/praat-users/conversations/messages/6947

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
