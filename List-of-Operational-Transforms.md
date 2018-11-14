Minimal set of edit deltas:
- new (op, funcall) / del 
- move obj [t, r, s] / unmove
- connect / disconnect

System deltas:
- sequence (just a list of operations)
- repath { oldpath, newpath }
- snapshot { copy of current graph, previous history ref? }

More edit deltas to implement later:
- obj: attr change / change back [runtime vs. static attrs?]
- add to numeric value attr (e.g. knob twiddle)
- expose-outside-patcher (attr?) / hide
- new abstraction-fundef [from card?]  / del abstraction
- group [group? group+comment?] / deencapsulate-ungroup
- collapse-squish (turn group into single obj) / unsquish
- enable connection / disable
- enable obj (like comment out) / disable
- replace (tries to maintain connections)?
- import library / remove library
- annotate-link
- connection attr change

Personal history data
- user pose
- selection
- is copy/paste an OT? (does rebasing a copy change the copy?)
- database of copies
- thinking-process-edits, e.g. browsing library

References:
- https://github.com/JoshData/jot
- https://github.com/quilljs/delta
- https://github.com/ottypes/docs
- https://github.com/ottypes/json0

Schema of a graph
- list of nodes (path, position, attrs)
- list of arcs (from-path, to-path)

```javascript
// data representation of a graph for the sake of rendering etc. convenience
graph = {
  nodes: {
    a: { path:"a", pos:[10, 10], attrs:{} },
    b: { path:"b", pos:[10, 50], attrs:{} },
  },
  arcs: [
    ["a", "b"],   // or { from: "a", to: "b" }
  ]
};
```

Can translate from/to the above and below:

```javascript
// list of delta (edit) operations (in order) to create a graph
// each delta is potentially rebase-able (mainly in terms of path changes)
deltas = [
  [{ op:"newnode", path:"a", pos:[10,10] }, { op:"newnode", path:"b", pos:[10,50] }],
  { op:"connect", paths: ["a", "b"] },
];
```

Notes:
- Rebasing by path, rather than character position, so that graph structure changes can be captured.
- Every op should be invertible (this means, del needs an argument for what is being deleted)

Composing (merging, rebasing)
- When two people make simultaneous edits, these need to be merged; one must be rebased against the other first to make it compatible for merge.
- For example, a `repath` in one would need to repath the other delta to match before merging
- For example, a `del-node` in one might need to `del-arc` in the other
- A compose() of two or more deltas might also perform compression, to reduce the overall delta count, rather like a snapshot (though the original history may still be stored elsewhere)