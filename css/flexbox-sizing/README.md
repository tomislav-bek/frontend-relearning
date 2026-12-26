# Flexbox Sizing

This section covers how flex items grow, shrink, and get their starting size.

---

## 1. `flex-grow`

- Decides if an item may take some of the empty space in the row.
- The default is `0`, so items do not grow.
- Only the empty space is shared. Each item keeps its own width first, so the items can still have different widths.
- The number is a share: an item with `2` grows twice as much as an item with `1`, but is not always twice as wide.

## 2. `flex-shrink`

- Decides if an item may get smaller when there is not enough space.
- The default is `1`, so items shrink.
- `flex-shrink: 0` keeps the size of an item, and the other items have to make room. This is useful for logos and icons.

## 3. `flex-basis`

- The size an item starts with, before it grows or shrinks.
- In a row, it works almost like `width`.

## 4. `flex: 1`

- A shortcut that sets `flex-grow: 1`, `flex-shrink: 1`, and `flex-basis: 0`.
- Items with `flex: 1` share the row equally, no matter how long their text is.
- Example: three items with `flex: 1` each get one third of the row, minus the gaps.
- In a very narrow row, an item stays at least as wide as its longest word.

---

## Example

```css
.logo {
	width: 200px;
	flex-shrink: 0;
}

.equal {
	flex: 1;
}
```

## Key Takeaways

- These properties are set on the items, not on the parent.
- `flex-grow: 1` fills the row, but keeps the differences between the items.
- `flex: 1` fills the row and makes all items equally wide.
