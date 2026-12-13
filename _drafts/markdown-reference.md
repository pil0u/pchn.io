---
title: Markdown reference
lang: en
date: 2026-12-11
---

* Table of contents
{:toc}

## Text

*Italic*, **bold**, ***both***, ~~struck~~, `code`, `` `backticks` ``, <mark>highlight</mark>, H<sub>2</sub>O, x<sup>2</sup>, <kbd>⌘</kbd> <kbd>K</kbd>.

"Quotes", -- en dash, --- em dash, ellipsis..., &copy;, \*escaped\*.

Two trailing spaces  
force a line break.

## Headings {#custom-id}

### Level 3

#### Level 4

##### Level 5

###### Level 6

## Links and images

[Inline](https://pchn.io), [with a title](https://pchn.io "Title"), [reference][ref], <https://pchn.io>, [anchor](#custom-id).

![Image](/favicon.png) [![Linked image](/favicon.png)](https://pchn.io)

[ref]: https://pchn.io

## Lists

- Bullet
  - Nested

1. First
2. Second

7. Starts at seven
{: start="7"}

- [x] Done
- [ ] To do

Term
: Definition

## Quote

> Quote
> > Nested quote

## Code

```sh
$ dig +short NS pchn.io
```

    Indented block

## Table

| Left | Center | Right |
|:-----|:------:|------:|
| a    | b      | c     |

## Other

A footnote[^1] and an abbreviation: SPF.

---

<details markdown="1">
<summary>Collapsible</summary>

Hidden **content**.
</details>

<!-- A comment, visible only in the page source. -->

[^1]: The footnote.
*[SPF]: Sender Policy Framework
