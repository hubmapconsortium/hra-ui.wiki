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

