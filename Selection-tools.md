# Selection tools

The file [`selection.proc`](https://github.com/jjatria/plugin_jjatools/blob/master/procedures/selection.proc) defines a set of procedures to try to make it easier to manage the selection of objects in Praat. It is an attempt at providing some sort of informal API of sorts to save various selections, restore them at will, modify them, etc.

## Usage

~~~~
include ../../procedures/selection.proc
~~~~

## Overview

Praat does not allow for the creation of custom object types, so it was necessary to generate some abstraction of a selection that could be represented using the existing object types. A **selection table** is a object of type `Table` that represents a given selection. The procedures provide ways to generate them based on the existing selection, to create new ones procedurally, and to make them either from subsets, or as combinations of existing tables.

A **selection table** is simply a `Table` that contains the following fields:

* `type`, holding the type of a given object as a string
* `name`, holding the name of a given object as a string
* `n`, a placeholder variable holding the value `1`
* `id`, holding the id number of the corresponding object

**Any** `Table` that contains _at least_ these columns will be considered a **selection table**, and can be used with these procedures.

Almost every procedure here uses **selection tables** to manage the selection, with two exceptions: [`saveSelection()`](https://github.com/jjatria/plugin_jjatools/wiki/Selection-tools#saveselection) and [`restoreSelection()`](https://github.com/jjatria/plugin_jjatools/wiki/Selection-tools#restoreselection).

## Procedures

### `saveSelection()`

This procedure takes no arguments. It will loop through the selected objects and save them into an internal indexed variable. This indexed variable can then be used directly to select individual objects.

This procedure **does not** save the selection anywhere but in the so-called local variable of the procedure, which makes it _extremely_ fragile: each time the procedure is called, the selection that was `saved` will be overwritten. If there's any chance more than one selection will need to be saved, then prefer `saveSelectionTable()` instead. Otherwise, this procedure is still useful for simple scripts.

~~~~
clearinfo
@saveSelected()
for i to saveSelected.n
  selectObject: saveSelected.id[i]
  appendInfoLine: selected$()
endfor
@restoreSelection()
~~~~

### `restoreSelection()`

The companion procedure to [`saveSelection()`](https://github.com/jjatria/plugin_jjatools/wiki/Selection-tools#saveselection), it will read the internal indexed variable from that procedure and restore the selection saved in it. This means that if this procedure is called before a call to [`saveSelection()`](https://github.com/jjatria/plugin_jjatools/wiki/Selection-tools#saveselection), Praat will complain.

The equivalent procedure to restore a selection table is `restoreSavedSelection()`.



