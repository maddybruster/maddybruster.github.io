---
title: How to use this blog
date: 2026-05-01
draft: true
display_title: How to use this blog
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis.

## Heading two

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt.

### Heading three

Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit. At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque.

(all plain text)
#### Heading four
##### Heading five
###### heading six

---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Temporibus autem quibusdam et aut officiis debitis aut rerum necessitatibus saepe eveniet ut et voluptates repudiandae sint et molestiae non recusandae.

> Nam libero tempore, cum soluta nobis est eligendi optio cumque nihil impedit quo minus id quod maxime placeat facere possimus, omnis voluptas assumenda est, omnis dolor repellendus.

Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat.

> Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?
>
> Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam.

## Lists

Unordered:

- Lorem ipsum dolor sit amet
- Consectetur adipiscing elit
- Sed do eiusmod tempor incididunt
- Ut labore et dolore magna aliqua
- Ut enim ad minim veniam

Ordered:

1. Lorem ipsum dolor sit amet
2. Consectetur adipiscing elit
3. Sed do eiusmod tempor incididunt ut labore
4. Duis aute irure dolor in reprehenderit
5. Excepteur sint occaecat cupidatat non proident

Nested:

- Lorem ipsum dolor sit amet
  - Consectetur adipiscing elit
  - Sed do eiusmod tempor incididunt
- Ut labore et dolore magna aliqua
  - Ut enim ad minim veniam
  - Quis nostrud exercitation

## Inline styles

Lorem ipsum dolor sit amet, **consectetur adipiscing elit**, sed do eiusmod tempor. Ut enim ad minim veniam, *quis nostrud exercitation* ullamco laboris. Nisi ut aliquip ex ea commodo consequat, `inline code here`, duis aute irure dolor.

Here is a [link to nowhere](https://example.com) and some more text after it. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## Code

Inline: `const lorem = "ipsum";`

Block:

```javascript
function lorem(ipsum, dolor = 1) {
  const sit = ipsum == null ? 0 : ipsum.sit;
  dolor = sit - amet(dolor);
  return sit ? consectetur(ipsum, 0, dolor < 0 ? 0 : dolor) : [];
}
```

```css
.lorem-ipsum {
  display: flex;
  align-items: center;
  gap: 1rem;
  color: var(--text-color);
}
```

## Table

| Column one | Column two | Column three |
|------------|------------|--------------|
| Lorem      | ipsum      | dolor        |
| sit        | amet       | consectetur  |
| adipiscing | elit       | sed          |
| do         | eiusmod    | tempor       |

## Dividers

There are two kinds. Put either one on its own line, with a blank line above and below. Without the blank line above, `---` turns the line of text above it into a heading.

### Space

Type `---` for a blank gap of 96px.

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris.

---

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

### Line

Type `{{</* line */>}}` for a thin grey line.

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris.

{{< line >}}

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Last notes:

- `---` on its own line: 96px of blank space
- `![description](image.jpg "caption")`: image with a caption
- Leave a blank line above dividers.

{{< line >}} on its own line: a thin grey line

