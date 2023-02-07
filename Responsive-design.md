## Why use responsive design

When designing components it's important to keep in mind that users have different screen sizes which can affect how elements appear on their page. Setting height, width, or positions to fixed values (i.e. hard-coding) can have unintended consequences as a result. Components should be styled in a way that changes dynamically in response to their container.

## Flexbox and CSS Grid

The easiest way to achieve a responsive design is by using Flexbox and/or CSS grid. Read more: 

- [[Flexbox|https://css-tricks.com/snippets/css/a-guide-to-flexbox/]]
- [[CSS Grid|https://css-tricks.com/snippets/css/complete-guide-grid/]]

## Example (using flex-grow):

Here we are separating the items in this header component into two groups, one on the left and one on the right.

![image](https://user-images.githubusercontent.com/36934022/217104818-50a536d5-3ea4-45de-9c0d-2acde58c2074.png)

In the parent component we use the following:

```scss
.controls {
  display: flex;
  justify-content: center;
}
```

This will line up all the child components horizontally and align each item on the center horizontal axis.

In the center we use a filler element that grows and shrinks depending on the width of the parent. To do this we use the flex-grow property.

```scss
.filler {
   flex-grow: 1;
}
```

Now the two groups of items will be properly separated even when the size of the item changes.

![image](https://user-images.githubusercontent.com/36934022/217113305-c469ad2f-a393-4221-994b-7cc30cd574d9.png)

## Example (setting height dynamically):

Here the content element's height needs to equal the height of its parent (which is the height of the screen) minus the height of the toolbar + spacing. The toolbar is 3.5rem tall and the spacing is 1rem.

![image](https://user-images.githubusercontent.com/36934022/217356761-151ad82b-725a-48c1-9bbf-d825220d6bd5.png)

We want to avoid specifying an exact height since this value will change depending on the viewport. In order to set the height dynamically we use the calc function:

```scss
.content {
   margin-top: 1rem;
   height: calc(100% - 4.5rem);
}
```

## Example (CSS Grid):

We want to lay out the row element of this form in the following way:

![image](https://user-images.githubusercontent.com/36934022/217370876-33f0e0a5-f6f5-4f97-a3da-66fb5e562c5b.png)

The HTML:

![image](https://user-images.githubusercontent.com/36934022/217374056-aa4c8f19-2d03-4a2b-adf1-b5180d516595.png)

In the parent component we specify names of columns and set each column width:

```scss
.row {
    display: grid;
    grid-template-columns: [checkbox] 1.5rem [type] auto [size] 3.5rem [color] 3.5rem;
}
```

Then we place each child component into a column using grid-column:

```scss
.size-label {
    grid-column: size;
}
```

```scss
.color-label {
    grid-column: color;
}
```

```scss
.checkbox {
    grid-column: checkbox;
}
```

```scss
.type {
    grid-column: type;
}
```

```scss
.size-input {
    grid-column: size;
}
```

```scss
..color-input {
    grid-column: color;
}
```

Finally, the divider. We use grid-column to place the divider at the beginning of column 1, and extend it to the end of the row:

![image](https://user-images.githubusercontent.com/36934022/217375319-0b87cdd5-0bcf-460f-af80-373e9831c993.png)

```scss
.divider {
    grid-column: 1/-1;
    margin: 1.5rem 0;
}
```
