# Frontend Mentor - QR code component solution

This is my solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

I'm starting on the Frontend Mentor learning path as a completionist. I'm already proficient in a lot of things, but working through these challenges will help me refine my note-taking and documentation, and put some fun projects on my GitHub.

### Screenshots

**Desktop**

![Desktop screenshot of the QR code component](./images/desktop-screenshot.png)

**Mobile**

![Mobile screenshot of the QR code component](./images/mobile-screenshot.png)

### Links

- Solution URL: [GitHub repository](https://github.com/niaskywalk/qr-code-component-main)
- Live Site URL: [GitHub Pages](https://niaskywalk.github.io/qr-code-component-main/)

## My process

I like to use CSS custom properties (variables) when I can. I converted the styles provided in the design into custom properties in `:root` so they would be easier to manage and reuse.

### Built with

- Semantic HTML5 markup
- CSS custom tokens
- CSS logical properties
- CSS native nesting
- Flexbox

### Behind the Code

When I first started this challenge in November 2025, design tokens were relatively new to me. Returning to the project in November 2026 gave me an opportunity to revisit my implementation, refine my development practices, and explore how even a small component can benefit from a more intentional approach to coding.

Rather than simply documenting the finished component, I wanted to explore some of the techniques, decisions, and refinements that went into building it.

### 01 — From Figma to CSS: Working with Design Tokens

I've been using CSS custom properties for years to manage colors, typography, spacing, and other reusable values. What interested me about design tokens was how they represent a more structured way of communicating design decisions across tools and platforms. 

While CSS custom properties provide a mechanism for storing and reusing values within CSS, design tokens are independent of their implementation. What's really interesting is that design tokens don't have to represent a fixed value; they can also reference other tokens. When implementing them in CSS, we can take advantage of custom properties referencing one another to establish relationships between our foundational design values and their intended purposes.

Instead of treating colors, typography, spacing, and border radii as isolated values, design tokens allow us to think of them as parts of a larger design system.

For this project, I translated the design tokens provided by Frontend Mentor in Figma into CSS custom properties within `:root`, maintaining a direct relationship between the design specifications and my code.

Take the spacing tokens, for example:
```css
:root {
  --spacing-200: 16px;
  --spacing-300: 24px;
  --spacing-500: 40px;
}
```
Now we can take these tokens and apply them according to their purpose in the components.

Like this:
```css
.qr-card {
  padding: var(--spacing-200);
  padding-bottom: var(--spacing-500);
}
```
Even without knowing the actual values, you can see the relationship between them simply by looking at their names. You know that `--spacing-500` represents a larger spacing value than `--spacing-200` within this particular system.

This is one of the things I like about retaining the design's token naming conventions. I can move between Figma and my CSS without having to mentally translate between two different naming systems.

Of course, this only works well if we are consistent with our naming!

During the review of this project, a rather simple mistake was pointed out. I had defined:
```css
--text-size-normal: 15px;
```
But then referenced it as:
```css
font-size: var(--font-size-normal);
```
And there it is, hiding in plain sight! 😬

I had inadvertently changed `text` to `font` when referencing the custom property. Because that property didn't exist, the intended font size was never applied.

A minor mistake, easily fixed, but a good reminder that creating a system is only part of the process. We also need to be consistent in how we use it.

✅**Takeaway:** Design tokens are more than reusable CSS values. They give designers and developers a shared vocabulary and help keep the decisions made during the design process connected to the code we ultimately write.

---

### 02 — When 320 Pixels Isn't 320 Pixels

One of the things about working with a design in Figma is that we have actual measurements to work with. No estimating how wide something should be or eyeballing the space between elements. It's all right there!

The QR card in this challenge has a width of 320px and padding of 16px on either side. Translating that into CSS seems straightforward enough.

```css
.qr-card {
  width: 320px;
  padding: var(--spacing-200);
}
```

Except that my card was actually 352px wide.

Of course, the browser was doing exactly what I told it to do, just not what I intended. 🤦‍♀️

By default, CSS uses `content-box` for its box-sizing model. The width we specify is the width of the content area, not the entire element. Any padding and borders are added to that measurement.

In my case, this meant:

| Property | Width |
|---|---:|
| Content | 320px |
| Left padding | 16px |
| Right padding | 16px |
| Total width | 352px |

What I really wanted was for the entire card, including its padding, to occupy 320px. This is where `border-box` comes in.

Rather than applying it to individual elements as needed, we can establish it as part of our baseline CSS.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

Now, when we specify a width of 320px, the padding and any borders are included in that measurement, leaving the remaining space available for the content.

| Property | Width |
|---|---:|
| Content | 288px |
| Left padding | 16px |
| Right padding | 16px |
| Total width | 320px |

But there's another little consideration here. Just because the design specifies a width of 320px doesn't mean our card should insist on being 320px wide!

What happens when there isn't enough room? 🤷‍♀️

Instead of giving the card a fixed width, I gave it a maximum width and allowed it to use the available space.

```css
.qr-card {
  max-width: 320px;
  width: 100%;
}
```

I also added padding to the parent container, using one of the spacing tokens from the design.

```css
.flexbox-center {
  padding: var(--spacing-200);
}
```

Now the card has a little breathing room regardless of the viewport width.

Here's how those values work together on a few different screen sizes:

| Viewport width | Card width |
|---|---:|
| 1440px | 320px |
| 375px | 320px |
| 320px | 288px |
| 280px | 248px |

What's really nice about this approach is that we haven't introduced a single media query to manage the width of the card. We've simply given the browser enough information to work out the appropriate size for us.

Sometimes, rather than telling the browser exactly what to do at different screen sizes, it's easier to establish the boundaries and let it do what it's already good at.

✅**Takeaway:** Measurements in a design file don't always translate directly into CSS declarations. Understanding how the browser interprets those measurements, and distinguishing between fixed dimensions and design constraints, can make responsive development a much simpler process.

---

### 03 — Taking Control of Spacing

Now that we've established how much space our card can occupy, let's look at what happens inside it.

One of the interesting, and possibly frustrating, things about working with HTML and CSS is that the browser has already made quite a few design decisions for us before we've even written our first line of CSS.

Headings have margins. Paragraphs have margins. Even the body has a, yup, you guessed it, margin! 😁

These default styles are helpful when displaying an otherwise unstyled document, but when working from a specific design, they can occasionally get in the way.

When I changed the primary text in my QR card from a paragraph to an `h1`, it also gave me a reason to revisit the spacing within the component.

Remember those spacing tokens from earlier? 🧠

```css
--spacing-200: 16px;
--spacing-300: 24px;
--spacing-500: 40px;
```

Rather than relying on the browser's default margins, I could use those values to establish the spacing between my elements.

```css
.call-out {
  margin-top: var(--spacing-300);
  margin-bottom: var(--spacing-200);
}

p {
  margin-block: var(--spacing-200) 0;
  padding: 0;
}
```

There are actually two interesting CSS concepts at work here.

#### Physical vs. Logical Properties

You'll notice that I used `margin-top` and `margin-bottom` on the heading but `margin-block` on the paragraph.

While the traditional margin properties describe physical directions, logical properties describe directions relative to the writing mode of the document.

For example, in a typical English-language website:

```css
margin-block: 16px 0;
```

Produces the same result as:

```css
margin-top: 16px;
margin-bottom: 0;
```

But what happens when we work with a language or layout where the direction of the content changes? 🌏

Logical properties allow the browser to determine the appropriate physical direction based on the writing mode. This makes them particularly interesting when developing components that might eventually be used in multilingual websites.

#### When 16 + 16 = 16

Looking at the heading and paragraph styles, we have a bottom margin of 16px on the heading and a top margin of 16px on the paragraph.

That should give us 32px of space between them, right?

Well... not necessarily!

Under the current layout, these adjacent vertical margins collapse into a single margin of 16px. This behavior is known as *margin collapsing*.

With two positive adjacent margins, the larger of the two generally determines the resulting space.

| Heading bottom margin | Paragraph top margin | Resulting margin |
|---:|---:|---:|
| 16px | 16px | 16px |
| 24px | 16px | 24px |
| 16px | 40px | 40px |

What's really interesting is that we can change this behavior without changing either of those margin declarations.

If I were to make `.card-content` a Flexbox or Grid container, the margins between its children would no longer collapse. Suddenly, those same two 16px margins would occupy 32px of space.

It's a good reminder that changing the layout method of a parent element can have consequences beyond the layout itself.

#### Letting CSS Do a Little Math

Another thing I enjoy about CSS custom properties is combining them with CSS math functions. ➕➗✖️

For this component, I defined the border radius of the card:

```css
--border-radius: 20px;
```

And then used that value to determine the border radius of the image within it.

```css
.qr-card-img {
  border-radius: calc(var(--border-radius) / 2);
}
```

This gives me an image border radius of 10px without having to define that value separately.

Now, dividing a border radius in half isn't some universal rule for creating nested rounded corners. In this particular component, however, it establishes a relationship between two design values.

If I decide to change the card's border radius later, the image radius will adjust along with it.

This brings us back to one of the things I like about working with design tokens: we can establish relationships between values instead of managing every value independently.

**Takeaway:** Spacing isn't just about the numbers we assign to elements. Understanding browser defaults, layout behavior, and the relationships between our design values gives us much more control over how those elements fit together.

## Useful Resources & Further Reading

If any of the topics explored here have piqued your curiosity, here are a few resources to help you dig a little deeper. Some provide quick explanations and interactive examples, while others explore the concepts in considerably more detail.

### Design Tokens & CSS Custom Properties

- [Design Tokens Community Group — Glossary](https://www.designtokens.org/glossary/) — Get familiar with design token terminology, including aliases and relationships between tokens.
- [Design Tokens Format Specification](https://www.w3.org/community/reports/design-tokens/CG-FINAL-format-20251028/) — For those interested in exploring how design tokens can be represented and shared across different tools and platforms.
- [MDN — Using CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties) — A closer look at custom properties, inheritance, scope, and fallback values.

### The CSS Box Model & Responsive Sizing

- [MDN — The Box Model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) — An in-depth explanation of how the browser calculates the dimensions of our elements.
- [W3Schools — CSS Box Sizing](https://www.w3schools.com/css/css3_box-sizing.asp) — A quick, interactive look at the difference between `content-box` and `border-box`.
- [freeCodeCamp — Learn the CSS Box Model](https://www.freecodecamp.org/learn%2Fcss-box-model) — For those who prefer to explore concepts through hands-on exercises.

### Spacing, Logical Properties & CSS Math

- [MDN — Mastering Margin Collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Box_model/Margin_collapsing) — There is a little more to margin collapsing than the examples covered in this project!
- [MDN — Basic Concepts of Logical Properties and Values](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Logical_properties_and_values/Basic_concepts) — Explore how writing modes influence the direction and positioning of our CSS properties.
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/calc) — Letting the browser do a little math for us.

### Semantic HTML & Accessibility

- [W3Schools — HTML Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp) — A quick visual reference for semantic HTML elements.
- [MDN — HTML: A Good Basis for Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML) — Exploring what we can accomplish by using the HTML elements and browser behaviors already available to us.
- [freeCodeCamp — Everything You Need to Know About Web Accessibility](https://www.freecodecamp.org/news/the-web-accessibility-handbook/) — A deeper dive into building more accessible websites.

### Git & Development Practices

- [Conventional Commits](https://www.conventionalcommits.org/en/) — A lightweight convention for writing more meaningful and consistent commit messages.

### The Original Challenge

- [Frontend Mentor — QR Code Component](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H) — The challenge, design specifications, and assets that started this whole exploration.

## Author

**Victoria Kariolic**  
- GitHub: [github.com/victoriakario](https://github.com/victoriakario)  
- Frontend Mentor: [frontendmentor.io/profile/niaskywalk](https://www.frontendmentor.io/profile/niaskywalk)  
- LinkedIn: [linkedin.com/in/vkariolic](https://www.linkedin.com/in/vkariolic)
