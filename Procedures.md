#### `checkDirectory: name$, label$`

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

Given two strings formatted like the Praat version string (eg, "A.BB.CC"), the
procedure checks which one is "newer".

The result of the test is stored in the internal `.return` variable.

#### `countPointsInRange: tier, start, end`

Called with a `TextGrid` object selected, the procedure counts the points in
the specified `tier` between the provided `start` and `end` times. The tier
must be a point tier.

If `end` is zero, the end will be the end of the TextGrid.

#### `extractStrings: regex$`

Called with a `Strings` object selected, the procedure creates a new `Strings`
object which contains a subset of the strings in the original object. The
strings in this new object will be those that match the pattern prvided as
argument.

#### `findLabel: tier, target$`

#### `findNthLabel: tier, target$, index`

#### `findFromStart: tier, target$, after`

#### `findFromStart: tier, target$, before`

#### `makeTierTimesEqual()`

#### `mktemp: template$`

#### `moveToZeroCrossings: tier, max_shift`

#### `numchar: string$, target$`

#### `pitchTwoPass: floor, ceiling`

#### `pwgen: length`

#### `require: version$`

#### `rndstr: length, charset$`

#### `split: separator$, string$`

#### `toNonOverlappingIntervals()`

#### `zeropad: number, length`

