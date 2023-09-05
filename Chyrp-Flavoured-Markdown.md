Chyrp Lite has its own flavour of [Markdown](https://commonmark.org/help/), the plain text format for writing structured documents. Chyrp-Flavoured Markdown extends [Github-Flavored Markdown](https://github.github.com/gfm/) with some extra features that make it easier to write blog-style articles.

## Syntax

#### Headings

Markdown formatting:

````
# This is a heading
## This is a heading
### This is a heading
#### This is a heading
##### This is a heading
###### This is a heading
````

HTML output:

````
<h1>This is a heading</h1>
<h2>This is a heading</h2>
<h3>This is a heading</h3>
<h4>This is a heading</h4>
<h5>This is a heading</h5>
<h6>This is a heading</h6>
````

#### Strong

Markdown formatting:

````
This is **strong text**
This is __strong text__
````

HTML output:

````
This is <strong>strong text</strong>
This is <strong>strong text</strong>
````

#### Emphasis

Markdown formatting:

````
This text has *emphasis*
This text has _emphasis_
````

HTML output:

````
This text has <em>emphasis</em>
This text has <em>emphasis</em>
````

#### Citations

Markdown formatting:

````
This is a *_citation_*
````

HTML output:

````
This is a <cite>citation</cite>
````

#### Strikethrough

Markdown formatting:

````
This text has a ~strikethrough~~
````

HTML output:

````
This text has a <del>strikethrough</del>
````

#### Inline Code

Markdown formatting:

````
This is `inline code`
````

HTML output:

````
This is <code>inline code</code>
````

#### Pre-formatted Code Blocks

Markdown formatting:

`````
````
This is a code block
````

~~~~
This is a code block
~~~~
`````

HTML output:

````
<pre><code>This is a code block</code></pre>

<pre><code>This is a code block</code></pre>
````

#### Highlighting

Markdown formatting:

````
This text has a ==highlight==
````

HTML output:

````
This text has a <mark>highlight</mark>
````

#### Superscript and Subscript

Markdown formatting:

````
This text ++Superscript++ and this text is --Subscript--
````

HTML output:

````
This text is <sup>Superscript</sup> and this text is <sub>Subscript</sub>
````

#### Hyperlinks

Markdown formatting:

````
This is a hyperlink [title](URL) in the text
````

HTML output:

````
This is a hyperlink <a href="URL">title</a> in the text
````

#### Images

Markdown formatting:

````
![description](URL)
````

HTML output:

````
<img src="URL" alt="description">
````

#### Unordered and Ordered Lists

Markdown formatting:

````
- Item
- Item
- Item

1. Item
2. Item
3. Item
````

HTML output:

````
<ul>
<li>Item</li>
<li>Item</li>
<li>Item</li>
</ul>

<ol>
<li>Item</li>
<li>Item</li>
<li>Item</li>
</ol>`
````

#### Quotes

Markdown formatting:

````
> This is a blockquote
````

HTML output:

````
<blockquote>
<p>This is a blockquote</p>
</blockquote>
````

#### Asides

Markdown formatting:

````
< This is an aside, otherwise known as a call-out
````

HTML output:

````
<aside>
<p>This is an aside, otherwise known as a call-out</p>
</aside>
````

#### Figures and Captions

Markdown formatting:

````
: This is a figure
:: This is a caption

:: This is a caption
: This is a figure

: > Therefore, send not to know\
: > For whom the bell tolls,\
: > It tolls for thee.\
:: Figures and captions can contain block and __inline__ formatting
````

HTML output:

````
<figure>
<p>This is a figure</p>
<figcaption>
<p>This is a caption</p>
</figcaption>
</figure>

<figure>
<figcaption>
<p>This is a caption</p>
</figcaption>
<p>This is a figure</p>
</figure>

<figure>
<blockquote>
<p>Therefore, send not to know<br>
For whom the bell tolls,<br>
It tolls for thee.<br>
</p>
</blockquote>
<figcaption>
<p>Figures and captions can contain block and <strong>inline</strong> formatting</p>
</figcaption>
</figure>
````

#### Footnotes

Markdown formatting:

````
A *simple* footnote[^1] and one with a label.[^label] Labels can be anything.[^✳&|^"]

[^label]: Labelled footnote (number 2)
with multiple lines.
[^1]: The *first* footnote, with [inline](https://example.org/) formatting.
[^✳&|^"]: Any characters are allowed.

Footnotes can be defined out of order (both where they're called and defined).
Block elements such as headers, lists, and quotes can contain footnotes,
and footnotes can contain block elements. One footnote can be referenced multiple times.
````

HTML output:

````

<p>
A <em>simple</em> footnote
<sup id="fnref-1" class="footnote-ref"><a href="#fn-1" role="doc-noteref">1</a></sup>
and one with a label.
<sup id="fnref-2" class="footnote-ref"><a href="#fn-2" role="doc-noteref">2</a></sup>
Labels can be anything.
<sup id="fnref-3" class="footnote-ref"><a href="#fn-3" role="doc-noteref">3</a></sup>
</p>
<p>
Footnotes can be defined out of order (both where they're called and defined).
Block elements such as headers, lists, and quotes can contain footnotes,
and footnotes can contain block elements. One footnote can be referenced multiple times.
</p>

<div class="footnotes" role="doc-endnotes">
<hr>
<ol>
<li id="fn-1">
<p>The <em>first</em> footnote, with <a href="https://example.org/">inline</a> formatting.</p>
<p class="footnote-backrefs"><a href="#fnref-1" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-2">
<p>Labelled footnote (number 2)
with multiple lines.</p>
<p class="footnote-backrefs"><a href="#fnref-2" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-3">
<p>Any characters are allowed.</p>
<p class="footnote-backrefs"><a href="#fnref-3" role="doc-backlink">↩︎</a></p>
</li>
</ol>
</div>
````
