# Flexbox Wrap and Gap

This section covers what happens when flex items do not fit in one row, and how to add space between them.

---

## 1. `flex-wrap`

- By default, flex items stay in one row and shrink when there is not enough space.
- If they cannot shrink any further, they overflow the container.
- `flex-wrap: wrap` moves items that do not fit to a new row. An item only shrinks if it is wider than the whole row.

## 2. `gap`

- `gap` adds space between items, but not around the outside of the container.
- One value applies to both rows and columns: `gap: 20px`.
- With two values, the first is for rows and the second for columns: `gap: 40px 10px`.
- `margin` belongs to a single item and also adds space at the outer edges.

## 3. Item width

- Without a `width`, an item is only as wide as its content, padding, and border.
- Wide items wrap early, small items wrap late.

---

## Example

```css
.cards {
	display: flex;
	flex-wrap: wrap;
	gap: 20px;
}
```

## Key Takeaways

- `flex-wrap` and `gap` are set on the parent, not on the items.
- With `justify-content: center`, each row is centered separately, so the last row may not line up with the rows above.
- If a change is not visible, save the file and refresh the browser first.
