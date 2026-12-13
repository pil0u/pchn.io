---
title: Markdown reference
date: 2026-12-11
---

Every Markdown feature this blog supports, to check how each one looks. This file lives in `_drafts/`, so it is never published.

## Contents
{:.no_toc}

* Generated from the headings below
{:toc}

## Text

A plain paragraph. Line breaks inside a paragraph are ignored,
so this sentence continues on the same line.

End a line with two spaces to force a break  
like this.

*Italic*, **bold**, ***bold italic***, ~~strikethrough~~, and `inline code`.

Escaped characters: \*not italic\*, \`not code\`, 1\. not a list.

A code span that contains backticks: `` `dig` `` and HTML entities: &copy; &rarr; &nbsp;(non-breaking space).

Typographic quotes and dashes are automatic: "quotes", 'single', -- en dash, --- em dash, and an ellipsis...

## Headings

### Level 3

#### Level 4

##### Level 5

###### Level 6

### A heading with a custom ID {#custom-id}

Headings get an ID automatically (from their text) or a chosen one, so you can [link to this heading](#custom-id).

## Links

An [inline link](https://pchn.io), a [link with a title](https://pchn.io "pchn.io homepage"), a [reference link][ref], and an autolink: <https://github.com/pil0u>.

A link to a section of this page: [jump to Tables](#tables).

An image that is also a link: [![pchn.io](/favicon.png)](https://pchn.io)

A reference-style image: ![Favicon][logo]

[logo]: /favicon.png

[ref]: https://jekyllrb.com

## Images

![The pchn.io favicon](/favicon.png)

An image with a title: ![Favicon](/favicon.png "Hover me")

## Lists

Unordered:

- First item
- Second item
  - Nested item
  - Another nested item
    - Third level
- Third item

Ordered:

1. Step one
2. Step two
   1. Sub-step
   2. Another sub-step
3. Step three

An ordered list starts at 1 whatever its first number, unless you add `{: start="7"}` right below it:

7. Seventh
8. Eighth
{: start="7"}

Task list:

- [x] Move DNS to Porkbun
- [x] Transfer the domain
- [ ] Write the first post

A list item with several paragraphs:

1. First item, short.

2. Second item, with a second paragraph.

   This paragraph belongs to the second item.

## Blockquotes

> A quote on one line.

> A longer quote that spans several lines and wraps naturally when the
> window is narrow.
>
> > A nested quote.
>
> Back to the first level, with **bold** and `code`.

## Code

Inline: run `dig +short NS pchn.io`.

A fenced block with a language:

```sh
$ dig +short NS pchn.io
curitiba.ns.porkbun.com.
fortaleza.ns.porkbun.com.
```

```ruby
def greet(name)
  "Hello, #{name}!"
end
```

A fenced block without a language:

```
plain text, no highlighting
```

An indented block (four spaces):

    indented code
    keeps its spacing

A very long line, to check horizontal scrolling:

```
v=spf1 include:_spf.protonmail.ch mx ~all ; this line is deliberately long so that the block has to scroll sideways on a phone
```

## Tables

| Record | Type  | Purpose                     |
|:-------|:-----:|----------------------------:|
| `@`    | MX    | Where mail is delivered     |
| `@`    | TXT   | SPF: who may send as me     |
| `_dmarc` | TXT | What to do with failures    |

Left, centered and right alignment come from the colons in the separator row.

## Horizontal rule

Text above the rule.

---

Text below the rule.

## Hidden comments

Visible text.<!-- A comment: hidden from readers, but anyone can read it in the page source. -->

Only "Visible text." appears above.

## Footnotes

Proton hosts the mail[^1] and GitHub hosts the site[^2].

[^1]: Through the MX records `mail.protonmail.ch` and `mailsec.protonmail.ch`.
[^2]: On GitHub Pages, built by Jekyll.

## Definition lists

DNS
: The system that turns names into addresses.

DKIM
: A signature that proves a mail really comes from your domain.
: It relies on public keys published in DNS.

## Abbreviations

The SPF and DMARC records protect the domain.

*[SPF]: Sender Policy Framework
*[DMARC]: Domain-based Message Authentication, Reporting and Conformance

## Inline HTML

Press <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>N</kbd> for a private window.

H<sub>2</sub>O and E = mc<sup>2</sup>, with a <mark>highlighted</mark> word.

<details markdown="1">
<summary>A collapsible section</summary>

Hidden until opened. Markdown works inside when the tag has `markdown="1"`: **bold**, `code`.

</details>
