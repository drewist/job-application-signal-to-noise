## Summary

<!-- One or two sentences: what this changes and why. Link the issue with
"addresses #N" (never closes/fixes/resolves #N -- closing is the owner's
call). Add one small visual (call tree, pseudocode, shaped diff) only if it
makes the change clearer than words. No preamble. -->

## Files changed

<!-- Every file in this PR, as an ASCII tree inside a diff block. Marker in
the first column: + added, - deleted, ~ modified, > renamed. One
"# what changed" comment per file. -->

```diff
 path/to/
~|-- modified_file.py      # what changed in it
+`-- new_file.md           # what it is for
```

## Evidence

<!-- A before and an after, not a claim. The exact test or command that
failed and now passes, the output that changed, or a screenshot. "Tests are
green" alone is not evidence. -->

- **Before:** <failing test, old output, or screenshot>
- **After:** <passing test, new output, or screenshot>

## Merge Danger

<!-- See CONTRIBUTING.md for this repo's list of changes that are always
one-way doors. -->

**Door:** <one-way | two-way> -- <how this would be undone>

**Breaks by design:** <what stops working or behaves differently for users,
other files, or tests even if this change is correct -- or "Nothing", with
the reason>

**Blast radius:** <what could break if this change is wrong>
