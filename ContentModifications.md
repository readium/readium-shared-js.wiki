> THIS IS WORK IN PROGRESS...

# EPUB Content Modifications (CSS, DOM, Javascript, etc.)

To perform as a "reading system", Readium's underlying rendering / layout engine injects additional functionality ; such as styling ; into each EPUB content document that it loads (i.e. HTML, SVG).

This page of documentation aims to provide an accurate and exhaustive description of all the CSS, DOM and Javascript modifications that may affect authored content. This is meant to be read in a linear fashion (from top to bottom), as some background information presented at the beginning is not repeated further down.

***

## Fixed layout (FXL)

### "Page Blanche" EPUB sample

https://readium.firebaseapp.com/?epub=epub_content%2Fpage-blanche

Note that the above link points to Readium's online "cloud reader". This is the default deployment URL at *Firebase*, which is the static hosting service currently used for continuous integration of the application builds generated from the develop branches of the ReadiumJS GitHub repositories.

There is an alternate app deployment URL at *Surge*:

https://readium.surge.sh/?epub=https%3A%2F%2Freadium.firebaseapp.com%2Fepub_content%2Fpage-blanche

Also note that the offline Chrome extension provides near-identical functionality to the online cloud reader (they are both based off the same source code):

https://chrome.google.com/webstore/detail/readium/fepbnnnkkadjhjahcafoaglimekefifl

### Styling

By definition, fixed-layout ebooks (aka "pre-paginated" EPUB3) are geared towards visual fidelity, so reading systems are expected to preserve the original layout and styling rules specified by content creators. Readium does *not* inject any user-defined style preferences in FXL documents, unlike reflowable publications where authored CSS can be overridden, e.g. font-size, line-height, color scheme, etc.

### Layout

With pre-paginated ebooks, each spine item (i.e. HTML or SVG content document) corresponds to a single page. Each HTML page declares its intrinsic dimensions using the "viewport" metadata, for example: `html > head > meta @name="viewport" @content="width=1024, height=768"`. The pages may be displayed on their own, or side-by-side as part of a page spread, or even as a full sequence of pages when the scroll layout is enabled ("continuous" view mode). Irrespective of the rendering mode, each page is hosted in an HTML `iframe`. Each frame "sandbox" defines the scope of authored styling and scripted behaviors, for one particular HTML / SVG document. From each frame, Readium captures a number of user events in order to perform its reading system logic, see sections down below about keyboard handling and pointing devices.

### Scaling

By default, Readium displays pages so that they fit entirely within the visible viewport, while preserving the aspect ratio. In other words, wide/tall pages must be scaled down, and ; conversely ; narrow/short pages must be scaled up in order to fit the available screen real estate. Users can choose to display pages at any arbitrary scaling (100% = original dimensions, 200% = twice as large, 50% = half the size, etc.). When the page become larger than the visible viewport, the view can be scrolled / panned.

The actual page scaling is implemented on the HTML root element of each spine item document, using the style attribute to apply a CSS transform:

```css
transform: scale(0.5);
transform-origin: 0px 0px 0px;

opacity: 1;
```

There is an additional `opacity` rule to handle the transition from hidden to visible. No actual fading visual effects are applied.


## Reflow

...

## EPUB3 Media Overlays

The visually-highlighted synchronization of the text structure with audio clips requires the insertion of CSS styles and classes into the document markup.

## MathML and MathJax

...

## navigator.epubReadingSystem

...

## Annotation highlights

...

## Keyboard handling

...

## Pointing device (mouse, touch, etc.)

...
