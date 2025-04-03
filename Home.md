# CSS Flexbox Lesson

## Introduction to Flexbox
CSS Flexbox (Flexible Box Layout) is a layout model designed to arrange elements efficiently, even when their sizes are dynamic. It is particularly useful for building responsive web layouts.

## Enabling Flexbox
To use Flexbox, set the `display` property of a container to `flex`:
```css
.container {
  display: flex;
}
```
This makes all direct children of `.container` flex items.

## Main Flexbox Properties
### 1. **Flex Container Properties**
These properties are applied to the parent container.

- **`display: flex;`** – Enables Flexbox.
- **`flex-direction`** – Defines the direction of flex items.
  - `row` (default) – Items are placed in a row.
  - `column` – Items are placed in a column.
  - `row-reverse` – Items are placed in a reversed row.
  - `column-reverse` – Items are placed in a reversed column.

  ```css
  .container {
    flex-direction: row;
  }
  ```

- **`justify-content`** – Aligns items along the main axis.
  - `flex-start` (default) – Items align to the start.
  - `flex-end` – Items align to the end.
  - `center` – Items are centered.
  - `space-between` – Items are evenly spaced.
  - `space-around` – Items have equal space around them.

  ```css
  .container {
    justify-content: center;
  }
  ```

- **`align-items`** – Aligns items along the cross axis.
  - `stretch` (default) – Items stretch to fill the container.
  - `flex-start` – Items align at the start.
  - `flex-end` – Items align at the end.
  - `center` – Items are centered.
  - `baseline` – Items align by their text baseline.

  ```css
  .container {
    align-items: center;
  }
  ```

- **`flex-wrap`** – Controls whether items wrap.
  - `nowrap` (default) – Items do not wrap.
  - `wrap` – Items wrap onto multiple lines.
  - `wrap-reverse` – Items wrap in reverse order.

  ```css
  .container {
    flex-wrap: wrap;
  }
  ```

- **`align-content`** – Controls spacing of wrapped rows.
  - `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `stretch`

  ```css
  .container {
    align-content: space-between;
  }
  ```

### 2. **Flex Item Properties**
These properties apply to individual flex items.

- **`flex-grow`** – Determines how much an item grows relative to others.
  ```css
  .item {
    flex-grow: 1;
  }
  ```
- **`flex-shrink`** – Controls how much an item shrinks relative to others.
  ```css
  .item {
    flex-shrink: 2;
  }
  ```
- **`flex-basis`** – Sets the default size of an item before growing/shrinking.
  ```css
  .item {
    flex-basis: 100px;
  }
  ```
- **`align-self`** – Aligns an item differently from others.
  ```css
  .item {
    align-self: flex-end;
  }
  ```
- **`order`** – Specifies the order of items.
  ```css
  .item {
    order: 2;
  }
  ```

## Example Layout
```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```
```css
.container {
  display: flex;
  justify-content: space-around;
  align-items: center;
  height: 200px;
  background: lightgray;
}
.item {
  width: 50px;
  height: 50px;
  background: steelblue;
  color: white;
  text-align: center;
  line-height: 50px;
}
```


