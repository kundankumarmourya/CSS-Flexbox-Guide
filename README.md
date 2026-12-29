# CSS-Flexbox-Guide
 CSS3 Flexbox, you start by setting display: flex (or display: inline-flex) on a parent container, which unlocks a specific set of properties for both the container and its direct children (flex items).


## Quick Reference

| Property | Applies To | Default | Summary |
| :--- | :--- | :--- | :--- |
| `flex-direction` | Container | `row` | Sets how flex items are ordered along the main or cross axis |
| `flex-wrap` | Container | `nowrap` | Controls whether items stay on one line or wrap onto multiple lines |
| `flex-flow` | Container | — | Shorthand for `flex-direction` and `flex-wrap` |
| `justify-content` | Container | `flex-start` | Aligns items along the main axis |
| `align-items` | Container | `stretch` | Aligns items along the cross axis within a single line |
| `align-content` | Container | `stretch` | Aligns lines along the cross axis (multi-line wrapped containers only) |
| `order` | Item | `0` | Controls the visual order of a flex item relative to its siblings |
| `flex-grow` | Item | `0` | Defines how much an item grows when extra space is available |
| `flex-shrink` | Item | `1` | Defines how much an item shrinks when space is limited |
| `flex-basis` | Item | `auto` | Sets the initial size of a flex item |
| `align-self` | Item | `auto` | Overrides `align-items` for a single flex item |

---

## Container Properties

### `flex-direction`

Defines how flexbox items are ordered within a flexbox container.

| Value | Default | Description |
| :--- | :---: | :--- |
| `row` | Yes | Items are ordered in the same direction as text along the main axis |
| `row-reverse` | No | Items are ordered opposite to the text direction along the main axis |
| `column` | No | Items are ordered in the same direction as text along the cross axis |
| `column-reverse` | No | Items are ordered opposite to the text direction along the cross axis |

```css
.container {
  display: flex;
  flex-direction: row; /* default */
}
```

### `flex-wrap`

Defines whether flexbox items stay on a single line or wrap onto multiple lines.

| Value | Default | Description |
| :--- | :---: | :--- |
| `nowrap` | Yes | Items remain on a single line and may overflow |
| `wrap` | No | Items wrap onto multiple lines as needed |
| `wrap-reverse` | No | Items wrap onto multiple lines, with additional lines placed before previous ones |

```css
.container {
  display: flex;
  flex-wrap: nowrap; /* default */
}
```

### `flex-flow`

Shorthand property for setting `flex-direction` and `flex-wrap` together.

```css
.container {
  display: flex;
  flex-flow: row wrap;
}
```

### `justify-content`

Defines how flexbox/grid items are aligned along the main axis within a container.

| Value | Default | Description |
| :--- | :---: | :--- |
| `flex-start` | Yes | Pushes items toward the start of the main axis |
| `flex-end` | No | Pushes items toward the end of the main axis |
| `center` | No | Centers items along the main axis |
| `space-between` | No | Distributes remaining space evenly between items |
| `space-around` | No | Distributes remaining space around items, including before the first and after the last item |

```css
.container {
  display: flex;
  justify-content: flex-start; /* default */
}
```

### `align-items`

Defines how flexbox items are aligned along the cross axis within a single line of a flexbox container. By default, the cross axis is vertical.

| Value | Description |
| :--- | :--- |
| `flex-start` | Aligns items at the start of the cross axis (top by default) |
| `flex-end` | Aligns items at the end of the cross axis (bottom by default) |
| `center` | Centers items along the cross axis (vertically centered by default) |
| `baseline` | Aligns items along their text baseline on a horizontal line |
| `stretch` | Stretches items to fill the full cross axis (full height by default) |

```css
.container {
  display: flex;
  align-items: stretch;
}
```

### `align-content`

Defines how each line is aligned within a flexbox/grid container. It applies only when `flex-wrap: wrap` is set and there are multiple lines of items.

| Value | Default | Description |
| :--- | :---: | :--- |
| `stretch` | Yes | Stretches each line to distribute remaining cross-axis space equally among lines |
| `flex-start` | No | Lines fill only needed space and pack toward the start of the cross axis |
| `flex-end` | No | Lines fill only needed space and pack toward the end of the cross axis |
| `center` | No | Lines fill only needed space and pack toward the center of the cross axis |
| `space-between` | No | Lines fill only needed space with remaining space placed between lines |
| `space-around` | No | Lines fill only needed space with remaining space distributed before the first line, between lines, and after the last line |

```css
.container {
  display: flex;
  flex-wrap: wrap;
  align-content: stretch; /* default */
}
```

---

## Item Properties

### `order`

Defines the visual order of a flexbox item relative to its siblings. Negative values are allowed, and final ordering takes every sibling's `order` value into account.

| Value | Default | Description |
| :--- | :---: | :--- |
| `0` | Yes | Preserves the order defined in HTML |
| `<integer>` (e.g. `1`, `-1`, `9`) | No | Repositions the item relative to sibling `order` values |

```css
.item {
  order: 0; /* default */
}

.item-first {
  order: -1;
}

.item-later {
  order: 1;
}
```

### `flex-grow`

Defines how much a flexbox item should grow relative to its siblings when extra space is available.

| Value | Default | Description |
| :--- | :---: | :--- |
| `0` | Yes | Item does not grow; it uses only the space it needs |
| `1` | No | Item grows by a factor of `1`, filling remaining space if no sibling grows |
| `2` (or any relative number) | No | Item receives a proportional share of remaining space relative to sibling `flex-grow` values |

```css
.item {
  flex-grow: 0; /* default */
}

.item-grow-1 {
  flex-grow: 1;
}

.item-grow-2 {
  flex-grow: 2;
}
```

### `flex-shrink`

Defines how much a flexbox item should shrink relative to its siblings when there is not enough space along the main axis.

| Value | Default | Description |
| :--- | :---: | :--- |
| `1` | Yes | Item shrinks by a factor of `1` and wraps its content when space is tight |
| `0` | No | Item refuses to shrink or wrap, which can cause overflow if siblings cannot yield enough space |
| `2` (or any relative number) | No | Item yields a proportional share of space relative to sibling `flex-shrink` values |

```css
.item {
  flex-shrink: 1; /* default */
}

.item-no-shrink {
  flex-shrink: 0;
}

.item-shrink-2 {
  flex-shrink: 2;
}
```

### `flex-basis`

Defines the initial size of a flexbox item before remaining space is distributed. Accepts pixel, `em`, or `rem` values; content wraps to prevent overflow.

| Value | Default | Description |
| :--- | :---: | :--- |
| `auto` | Yes | Sizes the element from its content or any explicit `width`/`height` |
| `<length>` (e.g. `80px`) | No | Sets an explicit initial size and wraps content to avoid overflow |

```css
.item {
  flex-basis: auto; /* default */
}

.item-fixed {
  flex-basis: 80px;
}
```

### `align-self`

Works like `align-items`, but applies only to a single flexbox item instead of all items in the line.

| Value | Default | Description |
| :--- | :---: | :--- |
| `auto` | Yes | Inherits the container's `align-items` value |
| `flex-start` | No | Aligns only this item at the start of the cross axis |
| `flex-end` | No | Aligns only this item at the end of the cross axis |
| `center` | No | Centers only this item along the cross axis |
| `baseline` | No | Aligns only this item along the text baseline |
| `stretch` | No | Stretches only this item across the full cross axis |

```css
.item {
  align-self: auto; /* default */
}

.item-center {
  align-self: center;
}
```
