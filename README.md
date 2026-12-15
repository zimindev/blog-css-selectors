# CSS Selectors: A Practical Guide with Examples 🎯

![CSS Selectors: A Practical Guide with Examples](cover.png)

> Simple selectors, combinators, attribute selectors, pseudo-classes, pseudo-elements and :has(), each with a code example.

📖 Read on the blog: [blog.zimin.dev/css-selectors-guide-with-examples](https://blog.zimin.dev/css-selectors-guide-with-examples/)

▶️ Live demo: [zimindev.github.io/blog-css-selectors](https://zimindev.github.io/blog-css-selectors/)

Hi, friends! Selectors tell the browser which elements to style. The better you know them, the fewer extra classes you need in your HTML. Here are the ones I find most useful.

## Simple selectors

```css
p { }          /* every <p> */
.card { }      /* elements with class="card" */
#header { }    /* the element with id="header" */
* { }          /* everything */
```

## Combinators

Combinators describe the relationship between elements.

```css
.menu a { }       /* any link inside .menu, at any depth */
.menu > li { }    /* only direct children */
h2 + p { }        /* the paragraph right after an h2 */
h2 ~ p { }        /* all sibling paragraphs after an h2 */
```

## Attribute selectors

```css
input[type="email"] { }        /* exact value */
a[href^="https://"] { }        /* starts with */
a[href$=".pdf"] { }            /* ends with */
a[href*="github"] { }          /* contains */
```

## Pseudo-classes

A pseudo-class describes a state or a position of an element.

```css
a:hover { text-decoration: none; }

/* a visible outline for keyboard users */
button:focus-visible { outline: 2px solid #1f6feb; }

/* zebra table */
tbody tr:nth-child(even) { background: #f6f8fa; }

/* a border on every item except the last one */
.list li:not(:last-child) { border-bottom: 1px solid #d0d7de; }
```

## Pseudo-elements

A pseudo-element styles a part of an element or adds decorative content. Remember: `::before` and `::after` do not appear without the `content` property.

```css
.external::after {
  content: " ↗";
}

::selection {
  background: #ffdf5d;
}
```

## Modern helpers: :is(), :where() and :has()

```css
/* instead of three separate selectors */
:is(h1, h2, h3) a { color: inherit; }

/* the same, but with zero specificity: easy to override */
:where(h1, h2, h3) { margin-block: 1em 0.5em; }

/* a label that contains a checked checkbox */
label:has(input:checked) { font-weight: 700; }
```

`:has()` lets you style a parent depending on what is inside it. For years this was possible only with JavaScript.

## Tips

- Keep selectors short: `.card-title` is better than `.page .content .card h3`.
- Never remove `outline` without adding your own visible focus style.
- Use `:where()` for base styles that should be easy to override.

Full list: [CSS selectors on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors).

## Code examples

All snippets from the article as separate files:

- [01-simple-selectors.css](examples/01-simple-selectors.css)
- [02-combinators.css](examples/02-combinators.css)
- [03-attribute-selectors.css](examples/03-attribute-selectors.css)
- [04-pseudo-classes.css](examples/04-pseudo-classes.css)
- [05-pseudo-elements.css](examples/05-pseudo-elements.css)
- [06-modern-helpers-is-where-and-has.css](examples/06-modern-helpers-is-where-and-has.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
