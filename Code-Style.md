This project tries to follow standard Android conventions as much as possible, as outlined on the page [Code Style for Contributors][1].

## Import statements order

1. All imports from `org.fbluemle.*`
2. Android imports
3. Imports from third parties (com, io, junit, net, org)
4. java and javax

When using Android Studio, see **Settings -> Editor -> Code Style -> Java -> Imports -> Import Layout**

## XML style

Most XML elements used in Android have multiple attributes. It is important to **treat all attributes equally** when formatting XML documents:

1. Each attribute name appears on a separate line (only preceded by 4 indenting spaces relative to the element's  opening `<`)
2. Each attribute value is directly followed by a line break

This means the element type name is followed by a line break, and the closing greater sign `>` of the start tag (or `/>` for self-closing elements) appears on a **separate** line (at the same indentation level as the attributes).

The only exception to this rule are elements containing **less than two** attributes. In this case the entire element can be written on the same line.

The order of the attributes follows the default Android Studio formatter rules.

It is easier to use line-based tools when working with documents formatted this way, and moving/adding/removing **one** attribute will result in exactly a **one** line change diff (rather than potentially two lines if the attribute happens to be at the beginning or end of the element).

[1]: https://source.android.com/source/code-style.html