Chyrp Lite has its own flavour of [Markdown](https://commonmark.org/help/), the plain text format for writing structured documents. Chyrp-Flavoured Markdown extends [Github-Flavored Markdown](https://github.github.com/gfm/) with some extra features that make it easier to write blog-style articles.

## Syntax

#### Headings

Markdown formatting:

````
# Heading
## Heading
### Heading
#### Heading
##### Heading
###### Heading
````

HTML output:

````
<h1>Heading</h1>
<h2>Heading</h2>
<h3>Heading</h3>
<h4>Heading</h4>
<h5>Heading</h5>
<h6>Heading</h6>
````

#### Strong

Markdown formatting:

````
**Strong**
__Strong__
````

HTML output:

````
<strong>Strong</strong>
<strong>Strong</strong>
````

#### Emphasis

Markdown formatting:

````
*Emphasis*
_Emphasis_
````

HTML output:

````
<em>Emphasis</em>
<em>Emphasis</em>
````

#### Citations

Markdown formatting:

````
*_Citation_*
````

HTML output:

````
<cite>Citation</cite>
````

#### Strikethrough

Markdown formatting:

````
~~Strikethrough~~
````

HTML output:

````
<del>Strikethrough</del>
````

#### Inline Code

Markdown formatting:

````
`Inline Code`
````

HTML output:

````
<code>Inline Code</code>
````

#### Pre-formatted Code Blocks

Markdown formatting:

`````
````
Code block
````

~~~~
Code block
~~~~
`````

HTML output:

````
<pre><code>Code block</code></pre>

<pre><code>Code block</code></pre>
````

#### Highlighting

Markdown formatting:

````
==Highlight==
````

HTML output:

````
<mark>Highlight</mark>
````

#### Superscript and Subscript

Markdown formatting:

````
++Superscript++
--Subscript--
````

HTML output:

````
<sup>Superscript</sup>
<sub>Subscript</sub>
````

#### Hyperlinks

Markdown formatting:

````
[title](URL)
````

HTML output:

````
<a href="URL">title</a>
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
> Blockquote
````

HTML output:

````
<blockquote>Blockquote</blockquote>
````

#### Asides

Markdown formatting:

````
< Aside
````

HTML output:

````
<aside>Aside</aside>
````

#### Figures and Captions

Markdown formatting:

````
: Figure
:: Caption

:: Caption
: Figure
````

HTML output:

````
<figure>Figure<figcaption>Caption</figcaption></figure>

<figure><figcaption>Caption</figcaption>Figure</figure>
````

#### Footnotes

Markdown formatting:

````
A *simple* footnote[^1] and one with a label.[^label] Labels can be anything.[^✳&|^"]

[^1]: The *first* footnote, with [inline](https://example.org/) formatting.
[^third]: Out of order
    and with
    multiple lines.
[^label]: Labelled footnote (number 2)
also with
multiple lines.
[^✳&|^"]: Any characters are allowed.

Footnotes can be defined out of order[^third] (both where they're called and defined).

Block elements such as…

## …headers…[^block]

* …lists…[^block]

> …and quotes…[^block2]

…can contain footnotes, and footnotes can contain block elements.
One footnote can be referenced multiple times.

[^block]: A footnote (number 5) with block elements.
    
    The blocks must be _intented_
    
    * by the same *amount*, and
    * with a tab or four spaces.
    
    They can also contain
    
        code blocks.

[^block2]:
    Block footnotes can start
    
    on or after the first line.
````

HTML output:

````

<p>A <em>simple</em> footnote<sup id="fnref-1" class="footnote-ref"><a href="#fn-1" role="doc-noteref">1</a></sup> and one with a label.<sup id="fnref-2" class="footnote-ref"><a href="#fn-2" role="doc-noteref">2</a></sup> Labels can be anything.<sup id="fnref-3" class="footnote-ref"><a href="#fn-3" role="doc-noteref">3</a></sup></p>
<p>Footnotes can be defined out of order<sup id="fnref-4" class="footnote-ref"><a href="#fn-4" role="doc-noteref">4</a></sup> (both where they're called and defined).</p>
<p>Block elements such as…</p>
<h2>…headers…<sup id="fnref-5-1" class="footnote-ref"><a href="#fn-5" role="doc-noteref">5</a></sup></h2>
<ul>
<li>…lists…<sup id="fnref-5-2" class="footnote-ref"><a href="#fn-5" role="doc-noteref">5</a></sup></li>
</ul>
<blockquote><p>…and quotes…<sup id="fnref-6" class="footnote-ref"><a href="#fn-6" role="doc-noteref">6</a></sup></p>
</blockquote>
<p>…can contain footnotes, and footnotes can contain block elements.
One footnote can be referenced multiple times.</p>

<div class="footnotes" role="doc-endnotes">
<hr>
<ol>
<li id="fn-1">
<p>The <em>first</em> footnote, with <a href="https://example.org/">inline</a> formatting.</p>

<p class="footnote-backrefs"><a href="#fnref-1" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-2">
<p>Labelled footnote (number 2)
also with
multiple lines.</p>

<p class="footnote-backrefs"><a href="#fnref-2" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-3">
<p>Any characters are allowed.</p>

<p class="footnote-backrefs"><a href="#fnref-3" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-4">
<p>Out of order
and with
multiple lines.</p>

<p class="footnote-backrefs"><a href="#fnref-4" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-5">
<p>A footnote (number 5) with block elements.</p>
<p>The blocks must be <em>intented</em></p>
<ul>
<li>by the same <em>amount</em>, and</li>
<li>with a tab or four spaces.</li>
</ul>
<p>They can also contain</p>
<pre><code>code blocks.
</code></pre>

<p class="footnote-backrefs"><a href="#fnref-5-1" role="doc-backlink">↩︎</a>
<a href="#fnref-5-2" role="doc-backlink">↩︎</a></p>
</li>
<li id="fn-6">
<p>Block footnotes can start</p>
<p>on or after the first line.</p>

<p class="footnote-backrefs"><a href="#fnref-6" role="doc-backlink">↩︎</a></p>
</li>
</ol>
</div>
````
