# EPUB Content Modifications (CSS, DOM, Javascript, etc.)

To perform its "reading system" functions, Readium's underlying rendering / layout engine injects additional styling ; as well as various other behaviors ; into each EPUB document that it loads (i.e. HTML, SVG). This wiki page aims to provide an accurate description of all the CSS, DOM and Javascript modifications that affect authored content.

***

## Fixed layout (FXL)

### Basic example

https://readium.firebaseapp.com/?epub=epub_content%2Fpage-blanche
(this is a link to Readium's online "cloud reader", but the offline Chrome extension provides near-identical functionality https://chrome.google.com/webstore/detail/readium/fepbnnnkkadjhjahcafoaglimekefifl )

### Long story

By definition, fixed-layout ebooks (aka "pre-paginated" EPUB3) are geared towards visual fidelity, so reading systems are expected to preserve the original layout and styling rules specified by content creators. Readium does *not* inject any user-defined style preferences in FXL documents, unlike reflowable publications where authored CSS can be overridden, e.g. font-size, line-height, color scheme, etc.

With pre-paginated ebooks, each spine item (i.e. HTML or SVG content document) corresponds to a single page. Each page declares its intrinsic dimensions using the HTML "viewport" metadata, for example: `html > head > meta @name="viewport" @content="width=1024, height=768"`. The pages may be displayed on their own, or side-by-side as part of a page spread, or even as a full sequence of pages when the scroll layout is enabled ("continuous" view mode). Irrespective of the rendering mode, each page is hosted in an HTML `iframe`. By default, Readium displays pages so that they fit entirely within the visible viewport, whilst preserving the aspect ratio. In other words, wide/tall pages must be scaled down, and conversely: narrow/short pages must be scaled up in order to fit the available screen real estate. Users can choose to display pages at 100% scaling (i.e. the original dimensions), in which case the viewport can be scrolled / panned. 

### Short story

The actual page scaling is implemented on the HTML root element of each spine item document, using the style attribute:

```css
transform: scale(0.5);
transform-origin: 0px 0px 0px;
opacity: 1;"
```



## Reflow

...

## EPUB3 Media Overlays

The visually-highlighted synchronization of the text structure with audio clips requires the insertion of CSS styles and classes into the document markup.