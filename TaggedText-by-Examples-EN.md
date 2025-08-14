# Examples of TaggedText syntax

Let’s suppose we want to write an article, an HTML page, a report, a book, or something where we want to focus solely on its content. Sometimes, that content needs to be in markdown format for a post, in HTML for a newsletter, and perhaps we also want it in different languages. It could be very useful to write the content only once and have various templates that can produce different publications simultaneously. Especially when we want to update the text, we could simply modify the single source of the content and propagate the change everywhere.

These examples are meant to suggest possible use cases, but they won’t show all the features of TaggedText, for which you can refer to the _technical documentation_ and the _user manual_ in the [docs](https://github.com/Silvan87/TaggedText/tree/master/docs/eng) folder.

A classic case is writing a book, with a table of contents, chapters, titles, inline formatting, and images. Let’s look at the source content, skipping the templates part because it’s the one that needs to be studied the most, but also, once it’s ready, it’s the one you can “forget” about:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-content-example-en.png|alt=Example of content written in Tagged Text]]

Note the main style of TaggedText. A hash symbol is used to define a tag that qualifies a portion of text that can either remain inline or break to a new line. You can also indent the content without affecting it. Syntax highlighting distinguishes between first-level tags (with only 1 hash) and second-level or deeper tags (with 2 or more hashes). The second distinctive aspect is the qualification of a portion of text within a tagged text. This is done using the **/\***inline**\*/** comment style found in various programming languages, with the addition of an end qualifier **\*/**. It’s also possible to specify an inline tag without content; for example, **#**N**#** serves as a placeholder for inserting a note that will be automatically numbered. The **#** symbol itself is also related to a common way of defining comments in various programming languages. The basic idea is to have the text as-is, inserting tags that, like comments, will specify how the text should be processed.

Let’s now look at a possible publication based on the content we just saw:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-publication-example-en.png|alt=Example of a publication produced with Tagged Text]]

The templates that create a publication are, of course, reusable for many of our contents. We could have a basic template that generates e‑books, and then we would only need to customize certain aspects when producing future e‑books.

Another recurring example is writing a report, where we might have objects to describe with various properties—for example, tests. In this way, we can define the abstract content of the object and then use it in a template to build a table or a paragraph that reports, in a more discursive or formatted way, the status of this object. Here’s an example of source content:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-content-example-2-en.png|alt=Example of content written in Tagged Text]]

And here’s an example of what a TaggedText template could generate:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-publication-example-2-en.png|alt=Example of a publication produced with Tagged Text]]

We will now outline some rules for templates to give you an idea of how to move from source content to publication, which in these cases is always an HTML file, but could be any text file. This mini guide with examples is very introductory, and for complete mastery of TaggedText, please refer to the _technical documentation_ and the _user manual_.

The author is free to invent any tags they like: title, paragraph, name, color, publication-date, emphasize, etc. Then they will need to create a rule in the template file to handle these invented tags. Here are just a few examples; the rules for templates are explained in the _technical documentation_ (currently more complete) and in the _user manual_ (not yet ready), both in the [docs](https://github.com/Silvan87/TaggedText/tree/master/docs/eng) folder.