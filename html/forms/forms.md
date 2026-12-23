## Forms

### `form` — Form element

- The `form` element is used to group input fields and submit them together.
- It is used for collecting or sending data.
- It wraps the whole form.

### `label` — Label element

- The `label` element gives a visible name to an input field.
- It explains what the user should type in that field.
- It is connected to the input with `for` and `id`.

### `input` — Input element

- The `input` element is used for short values, and `type` decides what kind of field it is.
- `type="text"` tells the browser that the field is for text.
- `type="email"` tells the browser that the field should contain an email address.
- Other types are `password`, `number`, `date`, `checkbox` and `radio`.

### `textarea` — Textarea element

- The `textarea` element is used for longer text.
- It shows the full message better than a normal input field.
- It is useful for messages, comments, or anything longer than one line.

### `button` — Button element

- The `button` element is a button the user can click.
- `type="submit"` sends the form. This is the default inside a form.
- `type="button"` does not send the form. It is used with JavaScript.

### `required` — Required attribute

- The `required` attribute makes a field mandatory.
- The form cannot be submitted if the field is empty.
- It is used when the input is important and must be filled in.

### Small difference

- `input` is used for short, single-line values.
- `textarea` is used for longer text that needs more space.
- `label` makes the field clear and easier to understand.
