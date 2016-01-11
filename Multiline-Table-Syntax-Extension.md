# Multiline Table Syntax Extension

This document contains a proposal to extend Hoedown to support splitting table
rows across multiple text rows, as an optional extension (guarded by a
`--multiline-tables` flag). Throughout this document, we refer to tables that
use this feature as "multiline tables". We discuss justification for the syntax
chosen, as well as [several alternatives](#alternatives-considered) that were
considered before coming to this proposal, some ideas from some of which
contributed to the final design.

Summary:

*   Add the ability to continue table rows onto a following line, using
    continuation markers.
*   Add the ability to separate table rows with optional row separators.

A [more detailed description of the design]
(#proposal-row-continuation-markers-and-optional-row-separators) follows the
background sections below.

## Background

The current syntax for tables in Hoedown is good, but insufficient. In
particular, it does not handle cells with a lot of content very well, because it
doesn't provide a facility for wrapping the contents of cells. This is a
readability problem, since reading tables in source form can be quite painful
(neither soft wrapping nor hard wrapping make very wide tables particularly
readable), as well as a writeability problem, since many editors struggle with
displaying very wide text.

There is **no existing winning standard** for multiline tables that Hoedown can
adopt, although there are a few variants in various parsers. The Markdown world
is still stuck at the stage of acknowledging that the pipe table (the syntax
used by Hoedown) is the clearly winning single line standard, and CommonMark has
not even started the process of standardizing simple tables.

This is a good opportunity to introduce a multiline table implementation, and
have it be used in the real world, so it can help inform that eventual
discussion.

## Criteria

These are some of the explicit criteria considered when weighing options for
implementing multiline tables:

*   Is this one table syntax to rule them all, or "simple" and "complex" table
    syntaxes? Having a single table syntax reduces the number of Markdown
    features a user needs to know, but may make simple cases necessarily more
    complex.

*   Is the syntax intuitive? Markdown has the wonderful property that it tends
    to look as if someone was just writing a legible ASCII file. The new table
    syntax should look something like what someone would write if they were
    writing readable ASCII multiline tables.

*   Is the syntax backwards compatible? Are we going to break any existing
    Markdown?

*   Is the syntax readable? Should be able to easily distinguish headers, rows,
    and columns. It should fit in with Markdown (i.e. shouldn't look like Wiki
    syntax, or something totally different).

*   Is the syntax writeable?

    Can you write the table sloppily (without too much regard for whitespace)
    and have it render correctly? The current single line table syntax has this
    property, but table syntaxes that rely overly on whitespace (such as one of
    pandoc's styles) do not.

    Can you easily write an aesthetically pleasing table by hand, without a lot
    of busy work?

*   Human input column widths should not be significant. Some multiline table
    syntaxes make relative source column widths match the relative HTML column
    widths. This is bad because it requires too many deliberate, and usually
    unnecessary, decisions by the writer.

    Tables are hard enough to write without forcing the author to worry about
    relative column widths.

*   Is there a reasonable way to extend the syntax in the future to do colspans,
    rowspans, captions, or other extensions? A syntax that is too bare may lack
    natural points for these future extensions. For example, a commonly
    suggested way to do colspans is to terminate table cells with multiple
    pipes, so using pipes is a bonus.

*   Is the syntax used elsewhere? The current Hoedown table syntax is widely
    used. Ideally a new multiline syntax wouldn't shock anyone either. This is a
    plus for existing multiline solutions.

*   Does it reasonably gracefully degrade (e.g. on Github) when not supported?

*   Is it feasible to implement in Hoextdown as an extension?

## Proposal: row continuation markers and optional row separators

Example (see [more detailed examples](#examples) below):

```none
| foo               | wrapped             | baz
:                   : header              : tab
| ----------------- | ------------------- | ---------
| this is a wrapped | this is not wrapped | this is
: cell              :                     : wrapped
:                   :                     : even more
| ----------------- | ------------------- | ---------
| this is a new row | omits separator     | last cell
| this is another   | row                 | words
```

renders to:

foo                    | wrapped header      | baz tab
---------------------- | ------------------- | -------------------------
this is a wrapped cell | this is not wrapped | this is wrapped even more
this is a new row      | omits separator     | last cell
this is another        | row                 | words

This idea borrows from the "Modified MultiMarkdown" idea below, while making the
syntax a simpler extension of existing tables by making row separators optional.

### Row continuation marker

Rows that are continued on a following line use the colon character (":") rather
than the pipe ("|") character, to delimit values. The use of a different
character for continued rows allows for row separators to be optional, which
provides greater flexibility in table style, and makes tables with continued
rows very writeable, since to transition from a non-multiline table to a
multiline table, only local changes are required. Otherwise, for a non-multiline
table with N body rows, at least N separator rows must be added to add a single
continuation row.

Continued rows are required to start with a leading ":" (unlike regular rows
which can omit the leading pipe) in order to distinguish them visually as
continued rows.

The header row can be continued in the same way as other rows.

#### No leading pipe is required for regular rows, why require a leading colon?

Requiring the leading colon makes it obvious which lines in a table represent
new table rows, and which are continuations of previous rows. Consider a
slightly messily formatted table like this, without a leading colon on the
continued line:

```none
foo | bar | baz
--- | --- | ---
Lorem ipsum dolor sit amet | consectetur adipiscing elit | sed do
tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
quis nostrud exercitation : ullamco laboris nisi ut : aliquip ex ea
Lorem ipsum dolor sit amet | consectetur adipiscing elit | sed do
```

From scanning the table, it is quite difficult to tell that the third body text
row is actually a continuation of the second body text row. Compare that to a
version with a leading colon, where it is quite obvious:

```none
foo | bar | baz
--- | --- | ---
Lorem ipsum dolor sit amet | consectetur adipiscing elit | sed do
tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
: quis nostrud exercitation : ullamco laboris nisi ut : aliquip ex ea
Lorem ipsum dolor sit amet | consectetur adipiscing elit | sed do
```

**That said**, there is no *technical* reason that a leading colon is required.
A prescan of the row can determine whether it is a continued row or not, based
on the number of colons.

We decided in the first version of this syntax to require the leading colon. It
would be easy in subsequent revisions to make it optional. By contrast, if we
made it optional now, we would not be able to later make it required, since it
would break existing users.

#### Why colon as the continuation marker?

*   The colon looks like a vertical ellipsis, which is an intuitive way to grasp
    that it is continuing something from above.

*   The colon is the character used in some common tools (like `less`) to
    indicate that more text is to follow.

*   The colon is not claimed by other major Markdown syntax, so it's
    unambiguous. Many other characters that might make sense in this role (like
    `+`, `>`, `!`, as examples considered) already have functions (list marker,
    block quote, and image, respectively).

#### Why colon as the continued row cell separator?

Conceivably, we could require a leading colon, and then use pipes as the cell
separators. Why not?

*   It is nice for the entire continued row to be consistent. It means that the
    reader can look at any cell boundary and see the role of the row, without
    having to scan to the beginning of the row.

*   In a table with leading pipes, the inconsistency between the left column and
    the cell boundary columns if we used pipes would be jarring:

    ```none
    | foo               | wrapped             | baz
    :                   | header              | tab
    | ----------------- | ------------------- | ---------
    | this is a wrapped | this is not wrapped | this is
    : cell              |                     | wrapped
    :                   |                     | even more
    | ----------------- | ------------------- | ---------
    | this is a new row | omits separator     | last cell
    | this is another   | row                 | words
    ```

    In the above table, looking at the last column of the header, it's unclear
    whether "baz" and "tab" are in the same row, or different rows.

*   Significantly reduces the likelihood of breaking existing tables, since
    continued rows are distinguished from regular rows by more than just the
    leading character.

*   This leaves open the possibility of making the leading colon optional.

*   Literal colons can still be included on continued lines, by escaping them
    with a `\ `.

### Optional row separators

In some cases, source readability of a table may suffer if rows are adjacent,
and would be improved with row separators. This proposal allows any row to be
followed by an optional row separator. Since continued rows are distinguished by
a leading ":", it is not necessary for rows to be separated to be parsed
correctly. The row separator has no effect on the rendered HTML - it is for
readability purposes only.

A row separator is the same as the separator between the table header and body
(it is made up of runs of at least 3 dashes split by "|" or "+" characters, and
may have a leading and/or trailing "|"), except it does not allow for alignment.

#### Why **optional** row separators?

*   Allows a smooth transition from regular, single line tables to multiline
    tables. Any regular table is also a multiline table that just happens to not
    have any continued rows.

*   Allows for authorial discretion along the readability-writeability spectrum.
    Our feeling is that it is easier to write multiline tables that omits row
    separators, but easier to read tables with row separators. Requiring
    separators removes this flexibility.

*   Different uses of tables may or not need row separators to be readable.

    For example, this is a fine table, since we can easily distinguish rows by
    the first column, which is short:

    ```none
    | Thing | Description                                                         |
    | ----- | ------------------------------------------------------------------- |
    | foo 1 | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do     |
    :       : eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim :
    :       : ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut  :
    :       : aliquip ex ea commodo consequat.                                    :
    | foo 2 | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do     |
    :       : eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim :
    :       : ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut  :
    :       : aliquip ex ea commodo consequat.                                    :
    | foo 3 | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do     |
    :       : eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim :
    :       : ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut  :
    :       : aliquip ex ea commodo consequat.                                    :
    ```

    But for a table like this, where this natural separation isn't present,
    separators help to distinguish rows:

    ```none
    | Text                                 | Translation                          |
    | ------------------------------------ | ------------------------------------ |
    | Lorem ipsum dolor sit amet,          | Lorem ipsum dolor sit amet,          |
    : consectetur adipiscing elit, sed do  : consectetur adipiscing elit, sed do  :
    : eiusmod tempor incididunt ut labore  : eiusmod tempor incididunt ut labore  :
    : et dolore magna aliqua. Ut enim ad   : et dolore magna aliqua. Ut enim ad   :
    : minim veniam, quis nostrud           : minim veniam, quis nostrud           :
    : exercitation ullamco laboris nisi ut : exercitation ullamco laboris nisi ut :
    : aliquip ex ea commodo consequat.     : aliquip ex ea commodo consequat.     :
    | ------------------------------------ | ------------------------------------ |
    | Lorem ipsum dolor sit amet,          | Lorem ipsum dolor sit amet,          |
    : consectetur adipiscing elit, sed do  : consectetur adipiscing elit, sed do  :
    : eiusmod tempor incididunt ut labore  : eiusmod tempor incididunt ut labore  :
    : et dolore magna aliqua. Ut enim ad   : et dolore magna aliqua. Ut enim ad   :
    : minim veniam, quis nostrud           : minim veniam, quis nostrud           :
    : exercitation ullamco laboris nisi ut : exercitation ullamco laboris nisi ut :
    : aliquip ex ea commodo consequat.     : aliquip ex ea commodo consequat.     :
    | ------------------------------------ | ------------------------------------ |
    | Lorem ipsum dolor sit amet,          | Lorem ipsum dolor sit amet,          |
    : consectetur adipiscing elit, sed do  : consectetur adipiscing elit, sed do  :
    : eiusmod tempor incididunt ut labore  : eiusmod tempor incididunt ut labore  :
    : et dolore magna aliqua. Ut enim ad   : et dolore magna aliqua. Ut enim ad   :
    : minim veniam, quis nostrud           : minim veniam, quis nostrud           :
    : exercitation ullamco laboris nisi ut : exercitation ullamco laboris nisi ut :
    : aliquip ex ea commodo consequat.     : aliquip ex ea commodo consequat.     :
    ```

### Inline elements only to start, but easily extended to block elements

Initially, we only support inline elements, and multiline tables are only
syntactic sugar for regular tables. However, if desired, it would be trivial in
a later revision of the syntax to allow block elements in a multiline cell, by
changing the `parse_inline` call to a `parse_block` call in certain conditions.
This could be done in a backwards compatible way with existing uses of multiline
cells.

We decided not to support block elements right now, because we feel that it
would encourage excessively complex Markdown constructs that would be difficult
to read and modify, and because there is no way to undo block level element
parsing once it's released.

### Examples

*   Regular tables behave exactly as before:

    ```none
    foo                         | bar                                | baz
    --------------------------- | ---------------------------------- | -------------
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
    quis nostrud exercitation   | ullamco laboris nisi ut            | aliquip ex ea
    ```

    renders to:

    foo                         | bar                                | baz
    --------------------------- | ---------------------------------- | ---
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
    quis nostrud exercitation   | ullamco laboris nisi ut            | aliquip ex ea

*   To use wrapped source text, all that is required is a leading colon
    beginning the continuation of a row, and the use of colons instead of pipe
    column separators:

    ```none
    foo                         | bar                                | baz
    --------------------------- | ---------------------------------- | -------------
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
    : quis nostrud exercitation : ullamco laboris nisi ut            : aliquip ex ea
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    ```

    renders to:

    foo                                                   | bar                                                        | baz
    ----------------------------------------------------- | ---------------------------------------------------------- | ---
    Lorem ipsum dolor sit amet                            | consectetur adipiscing elit                                | sed do
    tempor incididunt ut labore quis nostrud exercitation | et dolore magna aliqua. Ut enim ad ullamco laboris nisi ut | minim veniam aliquip ex ea
    Lorem ipsum dolor sit amet                            | consectetur adipiscing elit                                | sed do

*   You can use an arbitrary number of row continuation lines:

    ```none
    foo                         | bar                                | baz
    --------------------------- | ---------------------------------- | -------------
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
    : quis nostrud exercitation : ullamco laboris nisi ut            : aliquip ex ea
    : quis nostrud exercitation : ullamco laboris nisi ut            : aliquip ex ea
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    ```

    renders to:

    foo                                                                             | bar                                                                                | baz
    ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do
    tempor incididunt ut labore quis nostrud exercitation quis nostrud exercitation | et dolore magna aliqua. Ut enim ad ullamco laboris nisi ut ullamco laboris nisi ut | minim veniam aliquip ex ea aliquip ex ea
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do

*   To add clarity about where rows begin and end, optional row separators may
    be added, which don't affect the rendered version:

    ```none
    foo                         | bar                                | baz
    --------------------------- | ---------------------------------- | -------------
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    --------------------------- | ---------------------------------- | -------------
    tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam
    : quis nostrud exercitation : ullamco laboris nisi ut            : aliquip ex ea
    : quis nostrud exercitation : ullamco laboris nisi ut            : aliquip ex ea
    --------------------------- | ---------------------------------- | -------------
    Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do
    ```

    renders to:

    foo                                                                             | bar                                                                                | baz
    ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do
    tempor incididunt ut labore quis nostrud exercitation quis nostrud exercitation | et dolore magna aliqua. Ut enim ad ullamco laboris nisi ut ullamco laboris nisi ut | minim veniam aliquip ex ea aliquip ex ea
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do

    The choice of whether or not to use the optional row separators lets the
    author decide on the tradeoff between readability and writeability of their
    table.

*   Leading and trailing pipes can be used, as with ordinary tables:

    ```none
    | foo                         | bar                                | baz           |
    | --------------------------- | ---------------------------------- | ------------- |
    | Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do        |
    | --------------------------- | ---------------------------------- | ------------- |
    | tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam  |
    : quis nostrud exercitation   : ullamco laboris nisi ut            : aliquip ex ea :
    : quis nostrud exercitation   : ullamco laboris nisi ut            : aliquip ex ea :
    | --------------------------- | ---------------------------------- | ------------- |
    | Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do        |
    ```

    renders to:

    foo                                                                             | bar                                                                                | baz
    ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do
    tempor incididunt ut labore quis nostrud exercitation quis nostrud exercitation | et dolore magna aliqua. Ut enim ad ullamco laboris nisi ut ullamco laboris nisi ut | minim veniam aliquip ex ea aliquip ex ea
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do

*   Row continuations can be used for the header as well:

    ```none
    | foo                         | bar                                | baz           |
    : bar                         : baz                                : bat           :
    | --------------------------- | ---------------------------------- | ------------- |
    | Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do        |
    | --------------------------- | ---------------------------------- | ------------- |
    | tempor incididunt ut labore | et dolore magna aliqua. Ut enim ad | minim veniam  |
    : quis nostrud exercitation   : ullamco laboris nisi ut            : aliquip ex ea :
    : quis nostrud exercitation   : ullamco laboris nisi ut            : aliquip ex ea :
    | --------------------------- | ---------------------------------- | ------------- |
    | Lorem ipsum dolor sit amet  | consectetur adipiscing elit        | sed do        |
    ```

    renders to:

    foo bar                                                                         | bar baz                                                                            | baz bat
    ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | -------
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do
    tempor incididunt ut labore quis nostrud exercitation quis nostrud exercitation | et dolore magna aliqua. Ut enim ad ullamco laboris nisi ut ullamco laboris nisi ut | minim veniam aliquip ex ea aliquip ex ea
    Lorem ipsum dolor sit amet                                                      | consectetur adipiscing elit                                                        | sed do

### Pros

*   One table syntax to rule them all. Only one syntax for users to understand.

*   Adding multiline cells to a table doesn't require that other rows become
    more verbose, due to row separators being optional.

*   The syntax, with only two small additions, provides a range of choices for
    formatting tables. You can have either very simple continued rows, using
    only the colon syntax, or choose to use row separators for a heavier, more
    readable feel.

*   Fairly intuitive syntax for programmers familiar with UNIX tools, since it's
    similar to the continuation marker in `less`, for instance.

*   This doesn't interfere with any existing syntax.

*   Humans can write sloppily and things still work, since there's no dependence
    on whitespace.

*   Colspans can work reasonably. For example, for the "||" colspan proposal,
    continued lines could use "::". See the "Modified MultiMarkdown" alternative
    for an example of this type of syntax.

*   Very feasible to implement in Hoextdown (see commits!).

*   Could be easily extended to handle block-level Markdown elements.

### Cons

*   May lack intuitiveness. You may wonder what the colon means.

*   Readability may suffer if not using row separators.

*   Have to escape literal colons on continued rows.

*   Not an existing syntax. However, similar to existing proposals, like
    "Modified MultiMarkdown" below.

## Alternatives considered

These are some of the main multiline table syntaxes that we considered but
ultimately did not want to adopt.

### A second, similar, but "heavier" syntax for complex tables

The idea is to have two similar table formats - one for simple tables (the
existing table syntax), and one for complex, multiline tables.

The complex syntax would look reminiscent of the simple syntax, except instead
of using `-` for the header bar, it would use `=` for the header bar, and `-`
for row separators.

Cells would allow arbitrary block level Markdown elements.

For example:

```none
foo      | bar                 | baz
======== | =================== | ===========================
this     | * list item         | > You can even have a block
is       | * another list item | > quote.
one      |                     |
cell     |                     |
-------- | ------------------- | ---------------------------
this     | * list item         | > You can even have a block
is       | * another list item | > quote.
another  |                     |
cell     |                     |
```

Like with the simple syntax, leading and trailing pipes would be optional, so
this would also be valid:

```none
| foo      | bar                 | baz                         |
| ======== | =================== | =========================== |
| this     | * list item         | > You can even have a block |
| is       | * another list item | > quote.                    |
| one      |                     |                             |
| cell     |                     |                             |
| -------- | ------------------- | --------------------------- |
| this     | * list item         | > You can even have a block |
| is       | * another list item | > quote.                    |
| another  |                     |                             |
| cell     |                     |                             |
```

Whitespace would be unimportant, so this kind of messy table would also be
valid:

```none
|foo|bar|baz|
| ======== | =================== | =========================== |
|this| * list item| > You can even have a block |
| is       | * another list item | > quote.                    |
| one      |                     |                             |
| cell| |                             |
| -------- | ------------------- | --------------------------- |
| this     | * list item         | > You can even have a block |
| is| * another list item | > quote.                    |
| another  | |                             |
| cell     |                     |                             |
```

A table level attribute would be supported:

```none
foo | bar {#id}
=== | ===
foo | bar
--- | ---
foo | bar
```

Column alignment would work the same way as in the simple syntax:

```none
default | left | center | right
======= | :=== | :====: | ====:
foo     | bar  | baz    | bat
```

A closing bar is optional:

```none
foo | bar
=== | ===
foo | bar
--- | ---
foo | bar
--- | ---
```

#### Pros

*   Intuitive. This looks like a reasonable way to lay out a table in ASCII. It
    makes sense that the heavier bar would be the header line, and the lighter
    line would be the row separator.

    There's precedent in this type of syntax similarity in SETEXT headers.

    Which table type you're using is more clear in this case than the difference
    between the SETEXT header types. SETEXT header differentiation is hard
    because of a confusion about number. Is "=" an H2 because it has two lines,
    or an H1 because it's "heavier"? The table syntax doesn't have that problem
    since it's not translated to H1/H2 (or a similar numerical concept). The "="
    syntax is clearly heavier, and thus it can be remembered that it's for the
    heavier-weight complex tables.

*   This doesn't interfere with any existing syntax.

*   Very readable, to a level similar to "simple" tables. Doesn't introduce a
    lot of extraneous syntax to wade through. It's easy to see where cell and
    row boundaries are.

    This syntax simple looks like Markdown. It's consistent.

*   No multiline table syntax is particularly writeable, since adding a line to
    a cell is pretty hard no matter what. However, this syntax has the nice
    property that you can change words inside a cell as much as you want without
    worrying about how it affects the rest of the table, or cell boundaries.
    This is **not** true of syntaxes that rely on whitespace to delimit cells.

*   Any colspan solution for the simple syntax would work equally well for this
    complex syntax since their structure is basically the same. A win for
    consistency.

*   The syntax is easily recognizable by a parser (that is, you only need to
    look at the first two lines to realize you're looking at a multiline table),
    unlike some other syntaxes. This makes it quite feasible to implement in
    Hoextdown.

#### Cons

*   Multiple syntaxes, although very similar. They both look like tables.

*   You have to write a bunch of extra characters for row delimiters.

*   This is not exactly a syntax that is used elsewhere, that we have seen.

    It is fairly similar in flavor to pandoc's [grid tables]
    (http://pandoc.org/README.html#extension-grid_tables) though.

    We also don't think that anyone would be surprised by what this syntax does.

*   Doesn't degrade very nicely if not supported. However, you don't get
    graceful degradation from any proposal I've seen.

### [Pandoc Multiline tables](http://pandoc.org/README.html#extension-multiline_tables)

Example:

```none
-------------------------------------------------------------
 Centered   Default           Right Left
  Header    Aligned         Aligned Aligned
----------- ------- --------------- -------------------------
   First    row                12.0 Example of a row that
                                    spans multiple lines.

  Second    row                 5.0 Here's another one. Note
                                    the blank line between
                                    rows.
-------------------------------------------------------------
```

This syntax is nice because it isn't too verbose, and allows multiline headers.
However, it suffers a lot in writeability because of its heavy reliance on
semantic whitespace. This doesn't feel very Markdown-y to us.

Here's an illustration of the problem. Suppose you wanted to add some more words
to the upper left cell ("more words" in the example below). With the proposal I
gave, it would be a simple matter of adding those words at the end of the cell.
In this case, however, doing that would break the table, since which column
cells fall into is determined by whitespace:

```none
-------------------------------------------------------------
 Centered   Default           Right Left
  Header    Aligned         Aligned Aligned
----------- ------- --------------- -------------------------
   First more words   row        12.0 Example of a row that
                                    spans multiple lines.

  Second    row                 5.0 Here's another one. Note
                                    the blank line between
                                    rows.
-------------------------------------------------------------
```

A very important note is that not only does the table look bad, but in fact it
is just broken. It would not parse correctly.

To fix this, a huge amount of the table would have to be modified by hand:

```none
-------------------------------------------------------------
 Centered            Default           Right Left
  Header             Aligned         Aligned Aligned
-------------------- ------- --------------- ----------------
   First more words   row               12.0 Example of a row that
                                             spans multiple lines.

  Second              row                5.0 Here's another one. Note
                                             the blank line between
                                             rows.
-------------------------------------------------------------
```

This problem of intermediate invalidity alone is enough to rule out this
strategy, in my opinion.

However, it also suffers from being very different than the ordinary table
syntax. This means if a transformation of one style to the other would feel very
drastic.

It is also hard to see by inspection that the table is correct. It's quite easy
to accidentally put text in the wrong column.

### [Pandoc Grid tables](http://pandoc.org/README.html#extension-grid_tables)

Example:

```none
+---------------+---------------+--------------------+
| Fruit         | Price         | Advantages         |
+===============+===============+====================+
| Bananas       | $1.34         | - built-in wrapper |
|               |               | - bright color     |
+---------------+---------------+--------------------+
| Oranges       | $2.10         | - cures scurvy     |
|               |               | - tasty            |
+---------------+---------------+--------------------+
```

This is basically the same as my the first alternative considered, but more
verbose, and less similar to the simple table syntax. The row separators are
mandatory, unlike my proposal, which makes it less flexible.

### [Modified MultiMarkdown](http://justatheory.com/computers/markup/markdown-table-rfc.html)

Example:

```none
|               |            Grouping            ||
+---------------+---------------------------------+
| First Header  |  Second Header  |  Third Header |
+---------------+-----------------+---------------+
| Content       |           *Long Cell*          ||
: continued     :                                ::
: content       :                                ::
| Content       |    **Cell**     |          Cell |
: continued     :                 :               :
: content       :                 :               :

| New section   |      More       |          Data |
| And more      |             And more           ||
[Table caption]
```

This has a lot more features than this table is trying to support at this time,
but overall isn't bad. This was a main inspiration for my proposal. The main
addition made in my proposal is optional row separator bars.

The additional features, such as grouping, colspans, and captions, could be
easily retrofitted in the future.