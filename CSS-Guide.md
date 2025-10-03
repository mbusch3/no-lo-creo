# CSS: It's Not What You Think. It's Actually Good!

Cascading Style Sheets (CSS) have been around for a long time. When done right, CSS doesn't just make websites look amazing, but also makes cleaner code, sets easy-to-understand rules, and allows for responsive and intuitive design systems. If you've looked at bad CSS code, it probably doesn't feel that way. Bad CSS is a confusing mass of contradictions and specificity rules.

## How to Write Bad CSS

Every web browser comes with its own boilerplate CSS code. It may not be very elegant, but it makes sure that even if you don't have a line of your own CSS, the HTML is at least readable. It typically adds some `margin` to the `<body>` so that nothing in the page touches the edge of the window. It will also usually add some spacing around `<p>` tags and formats headings.

There isn't really a way to remove those browser-imposed styles, so what do you do if you don't like them? Leave them be, and just put something else on top! This is just fine, and our new styles will override the browser ones by default. So assume that we change the font and the color for our headings like this:

```CSS
h1, h2, h3, h4, h5, h6 {
  color: green;
}
```

Later on, as you keep building, you start putting headings in different places, like on cards or something, and the background color needs to change because the card background is a little too dark. Add another style! And make it more specific, so it will override the old one.

```CSS
.card {
  background-color: lightgray;
  h1, h2, h3, h4, h5, h6 {
    color: darkgreen;
  }
}
```

Eventually, you have the site working, but need to add a dark mode. No problem! Add another style for the headings! But remember that there are TWO places to change the color. (In this case, imagine that when dark mode is activated, the `dark` class is added to the `<body>` tag.)

```CSS
body.dark {
  background-color: black;

  h1, h2, h3, h4, h5, h6 {
    color: mediumseagreen;
  }

  ...

  .card {
    background-color: darkgray;
    h1, h2, h3, h4, h5, h6 {
      color: lightgreen;
    }
  }
}
```

All is well, until someone decides that green is okay, but now we want to change the primary color to blue. How many places does it need to change? In what ways? 