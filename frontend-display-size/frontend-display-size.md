---
title: Exposing frontend display dimensions to Jupyter kernels
authors:
  - name: David Brochart
    github: davidbrochart
issue-number: 156
pr-number: null
date-started: 2026-11-09
---

# Exposing frontend display dimensions to Jupyter kernels

## Summary

A frontend may include a `display_size` object in the metadata of an
`execute_request` message. It tells the kernel how many monospace character
columns fit in the output area and, optionally, how many lines the frontend
prefers to display. Both hints are independent and apply only to that request.
Kernels and libraries can use them to format tracebacks, tables and other text.

## Motivation

A traceback formatter has to choose where to wrap source code and how much
space to give local variables. If it draws a frame 100 columns wide in a
72-column output area, the frontend may wrap the right border onto a separate
line. A conservative fixed width wastes space when the same notebook is
opened on a wider screen.

The frontend knows the layout and font. The kernel knows how to lay out the
traceback before sending it. A common convention in the Jupyter messaging
protocol lets independently developed frontends and kernels share this
information without a separate integration for each pair.

## Guide-level explanation

Suppose a notebook cell has 800 pixels available for text and each monospace
character occupies 8 pixels. The frontend sends the following fragment with
its execution request.

```json
{
  "metadata": {
    "display_size": {
      "columns": 100
    }
  }
}
```

The kernel can now format a traceback to fit within 100 columns, including
the frame. The notebook lets output grow vertically, so it omits `lines`.
A console with 40 visible rows might instead send both hints.

```json
{
  "metadata": {
    "display_size": {
      "columns": 100,
      "lines": 40
    }
  }
}
```

A table renderer could use the height to choose how many rows to show in a
preview. The user can still print a 200-line table.

If the user opens a sidebar and runs the cell again, the frontend measures
the new width. The next traceback can fit the narrower space. Existing
output stays as it was formatted.

## Reference-level explanation

### Message format

Extend the [Jupyter messaging specification](https://jupyter-client.readthedocs.io/en/stable/messaging.html)
with an optional `display_size` key in the top-level `metadata` dictionary
of `execute_request`. The request content and reply are unchanged.

| Field | Type | Meaning |
| --- | --- | --- |
| `columns` | Positive integer | Estimated number of monospace character cells that fit across one line of text output. |
| `lines` | Positive integer | Preferred vertical extent of text output in lines. |

Both fields are optional. A frontend should omit unknown dimensions and
omit `display_size` if it has neither hint. A kernel should ignore a
non-object `display_size`, unknown keys and invalid fields independently.
For example, `{"columns": 0, "lines": 40}` supplies only a height hint.
Strings, booleans and fractional values are invalid. An empty object has the
same effect as omitting the key.

Kernels may ignore either hint or bound it to a reasonable range before
formatting. A missing or ignored dimension leaves the formatter's usual
behavior in effect for that dimension. A malformed hint must not cause
the kernel to reject execution. Neither hint imposes a limit on the output
the kernel may send.

### Measuring the output area

A graphical frontend should estimate the usable width of the requesting
cell's text output area, excluding prompts, padding and other space
unavailable to text. It can divide this width by the advance width of a
monospace character in the output font and round down. This estimates
display cells. A single Unicode character may occupy several cells.

A frontend may estimate the size from the surrounding layout if the cell
has no output yet. If the area is hidden and no useful estimate is
available, it should omit the hint. A notebook with no preferred output
height can omit `lines` even when it knows the browser window height.

### Request lifetime and multiple frontends

The hints describe the frontend initiating execution at the time it sends
the request. A kernel using them should associate them with that request's
execution context. It must not carry them forward as defaults for subsequent
requests. For example, if a second client sends a request without hints
while the first is running, the second execution uses the usual defaults.
This also applies to concurrent executions on different subshells.

Asynchronous work that retains the originating request's context may use
its hints. Output without an associated request uses the usual defaults.
Resizing a frontend sends no additional messages. Other clients observing
the execution receive the same formatted text, even if it wraps differently
in their views.

### Kernel and library integration

Kernels may expose the hints to user code through a language-specific API.
For example, a Python kernel could provide a context-local accessor that a
library consults when formatting a table. An explicit width chosen by the
user should take precedence. Updating process-wide environment variables
for each execution risks exposing one request's size to another.

Frontends can send the hints without negotiating support. Kernels that
ignore the metadata continue to format output as before. This proposal
requires no changes to notebook files, output messages or HTML rendering.

## Rationale and alternatives

Putting the hints on the request associates them with the relevant cell
and client, even when two views of the same notebook have different widths.
Taking the minimum across clients would let a narrow, idle viewer constrain
every execution. It would also require tracking clients and expiring stale
measurements.

A kernel could query frontends when it needs a width. That would add a
round trip and require a timeout when no frontend responds. A resize
notification could help long-running displays but would still need a way
to identify the relevant view. The request already provides a useful point
at which to measure.

Sending pixels would require kernels to estimate font metrics. Character
columns map directly to the width accepted by many text formatters.

## Prior art

[Python's terminal size API](https://docs.python.org/3/library/shutil.html#shutil.get_terminal_size)
reports columns and lines for a terminal. A notebook can provide a useful
width even when it has no meaningful row count.

[Rich](https://rich.readthedocs.io/en/stable/_modules/rich/console.html)
reads `JUPYTER_COLUMNS` and `JUPYTER_LINES` when constructing a Jupyter
console. These settings provide useful defaults but cannot by themselves
distinguish requests from different views sharing a kernel.

## Unresolved questions

- Should the specification recommend a common upper bound for each hint?
- Would frontend authors benefit from a shared measurement example for
  cells whose output area has yet to be rendered?
- Should kernel projects agree on a common way to expose these hints
  to libraries within each language?

## Future possibilities

Live progress displays could benefit from resize notifications during an
execution. A future proposal could define how a display subscribes to
changes in a particular view and when that subscription ends.
