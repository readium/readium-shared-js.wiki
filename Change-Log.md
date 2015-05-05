# Change Log

## [0.18](https://github.com/readium/readium-shared-js/tree/0.18) (2015-05-05)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/0.17...0.18)

**Merged pull requests:**

- CSS column count/width fix for two-page synthetic spread layout \(fixes Firefox video flickering, and native WebView touch event support\) [\#169](https://github.com/readium/readium-shared-js/pull/169) ([danielweck](https://github.com/danielweck))

- add a check before setting members of ele.style [\#178](https://github.com/readium/readium-shared-js/pull/178) ([chine](https://github.com/chine))

- New event: CONTENT\_DOCUMENT\_UNLOADED [\#175](https://github.com/readium/readium-shared-js/pull/175) ([JCCR](https://github.com/JCCR))

- \[feature\]\[32703\] pagination [\#170](https://github.com/readium/readium-shared-js/pull/170) ([aDaewookJung](https://github.com/aDaewookJung))

## [0.17](https://github.com/readium/readium-shared-js/tree/0.17) (2015-03-20)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/0.16...0.17)

**Fixed bugs:**

- Embedded videos in 1+ column \(paginated reflow\) fail to interact / play \(OSX WebView, WebKit Safari/Chrome/Opera?\) [\#54](https://github.com/readium/readium-shared-js/issues/54)

**Closed issues:**

- annotations\_module.js  addHighlight\(\) ReferenceError: WebKitCSSMatrix is not defined [\#166](https://github.com/readium/readium-shared-js/issues/166)

- Media Overlays playback touch / click event not triggered on Chrome-Windows8 \(because of dual mouse-trackpad pointing device + touch display\) [\#165](https://github.com/readium/readium-shared-js/issues/165)

- jQuery needs updating [\#156](https://github.com/readium/readium-shared-js/issues/156)

- CFI generation [\#146](https://github.com/readium/readium-shared-js/issues/146)

## [0.16](https://github.com/readium/readium-shared-js/tree/0.16) (2014-12-31)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/0.15...0.16)

**Implemented enhancements:**

- prefixed CSS properties \(jQuery auto, Modernizer?\) [\#135](https://github.com/readium/readium-shared-js/issues/135)

- Web browser window resize, "bookmark" location is saved+restored several times: actual reading position gets lost in the page spread [\#118](https://github.com/readium/readium-shared-js/issues/118)

- Populate navigator.epubReadingSystem with Git hash info [\#104](https://github.com/readium/readium-shared-js/issues/104)

**Fixed bugs:**

- sdk.css needs updating to reflect Chrome app / cloud reader support for pan-zoom \(overflow:auto\) [\#133](https://github.com/readium/readium-shared-js/issues/133)

- Reflowable page in FXL document is not laid out properly when in two-up mode [\#115](https://github.com/readium/readium-shared-js/issues/115)

- Doesn't support non-ASCII characters in resource paths/names [\#110](https://github.com/readium/readium-shared-js/issues/110)

- Font size option \(user preference\) does not work when defined explicitly in author-provided CSS [\#34](https://github.com/readium/readium-shared-js/issues/34)

**Closed issues:**

- Anchor links in Readium [\#145](https://github.com/readium/readium-shared-js/issues/145)

- Highlights not displaying over highlighted text [\#140](https://github.com/readium/readium-shared-js/issues/140)

- spine item rendition "spread-none" is only accounted for first item in the synthetic spread [\#128](https://github.com/readium/readium-shared-js/issues/128)

- Rendering book with SVG in spine, some of the pages are not rendered  [\#53](https://github.com/readium/readium-shared-js/issues/53)

- When window size is changed any image is re-scaled so to match the aspect ratio of the window [\#45](https://github.com/readium/readium-shared-js/issues/45)

**Merged pull requests:**

- Add JS doc comments. [\#143](https://github.com/readium/readium-shared-js/pull/143) ([JCCR](https://github.com/JCCR))

- CSS prefixes, including special treatment for transitions on transforms [\#137](https://github.com/readium/readium-shared-js/pull/137) ([danielweck](https://github.com/danielweck))

- review and clean-up of the CSS 3D GPU-accelerated code routines \(now off by default\) [\#134](https://github.com/readium/readium-shared-js/pull/134) ([danielweck](https://github.com/danielweck))

- video controls CSS 3D GPU acceleration \(FXL\) [\#132](https://github.com/readium/readium-shared-js/pull/132) ([danielweck](https://github.com/danielweck))

- spine item rendition:spread-none correctly handled in synthetic spread [\#131](https://github.com/readium/readium-shared-js/pull/131) ([danielweck](https://github.com/danielweck))

- \#115: Reflowable page in FXL document is not laid out properly when in two-up mode [\#129](https://github.com/readium/readium-shared-js/pull/129) ([JCCR](https://github.com/JCCR))

- Fix \#118: Web browser window resize, "bookmark" location is saved+restored several times \(throttled\): actual reading position gets lost in the page spread [\#120](https://github.com/readium/readium-shared-js/pull/120) ([JCCR](https://github.com/JCCR))

- Added prefixed css-rules when resetting transform on showIFrame [\#136](https://github.com/readium/readium-shared-js/pull/136) ([kaarholt](https://github.com/kaarholt))

- Fix \#115: Reflowable page in FXL document is not laid out properly when in two-up mode [\#122](https://github.com/readium/readium-shared-js/pull/122) ([JCCR](https://github.com/JCCR))

## [0.15](https://github.com/readium/readium-shared-js/tree/0.15) (2014-09-12)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/Release-0.14...0.15)

**Implemented enhancements:**

- Audio background soundtrack does not support non-iBooks epub:type values \(non-normative EPUB3 vocabulary extension\) [\#103](https://github.com/readium/readium-shared-js/issues/103)

- Pagination API to detect start/end of publication + per-spine page / spread count-progression [\#79](https://github.com/readium/readium-shared-js/issues/79)

- reflow deduceSyntheticSpread should also take into account optimal column width, instead of just aspect ratio [\#65](https://github.com/readium/readium-shared-js/issues/65)

- Media Overlays + scroll view: user-invoked scroll =\> playback shifts to visible element [\#57](https://github.com/readium/readium-shared-js/issues/57)

- Previous/Next buttons are not disabled when at beginning/end of epub [\#56](https://github.com/readium/readium-shared-js/issues/56)

- navigator.epubReadingSystem injected in EPUB content documents with delay [\#41](https://github.com/readium/readium-shared-js/issues/41)

- In 2 pages mode, the second page may not show up entirely [\#37](https://github.com/readium/readium-shared-js/issues/37)

**Fixed bugs:**

- Non-linear spine item: both left/right buttons are disabled, even if document has multiple pages [\#108](https://github.com/readium/readium-shared-js/issues/108)

- Regression \(Chrome, etc.\): Japanese RTL page progression direction [\#107](https://github.com/readium/readium-shared-js/issues/107)

- Arabic RTL blank pages navigation, when spine page-progression-direction is forced onto XHTML content [\#106](https://github.com/readium/readium-shared-js/issues/106)

- SVG with image is cropped in half [\#99](https://github.com/readium/readium-shared-js/issues/99)

- unicode internal links not followed \(spine item href not matched, escaped characters\) [\#94](https://github.com/readium/readium-shared-js/issues/94)

- regression: SVG url\(\#xxx\) xml:base incorrect when HTML head injected with base tag [\#90](https://github.com/readium/readium-shared-js/issues/90)

- Visibility computations by client rectangles, vertical writing mode \(column layout\) [\#87](https://github.com/readium/readium-shared-js/issues/87)

- SVG missing width/height viewport dimensions, fallback to reader's own viewport space? [\#84](https://github.com/readium/readium-shared-js/issues/84)

- The viewbox attribute is not being applied when SVG is rendered from the spine [\#83](https://github.com/readium/readium-shared-js/issues/83)

- FXL rendition page-spread "center", "right", "left" combinations on spine item: erratic iframe positioning [\#68](https://github.com/readium/readium-shared-js/issues/68)

- Media Overlays RTL vertical writing mode + Right To Left page progression direction: page does not turn [\#67](https://github.com/readium/readium-shared-js/issues/67)

- Reflow pagination sometimes blank/empty second page when should be single CSS column [\#66](https://github.com/readium/readium-shared-js/issues/66)

- In Safari OSX, the scrollbar does not show-up in scrolling view \(works in Chrome\) [\#62](https://github.com/readium/readium-shared-js/issues/62)

- Weird reflowable content iframe clipping issue in WebView \(WebKit\) in SDK-LauncherOSX [\#60](https://github.com/readium/readium-shared-js/issues/60)

- squished FXL pages on initial viewing \(scroll mode, iOS Launcher\) [\#55](https://github.com/readium/readium-shared-js/issues/55)

- FXL Viewport is smaller than specified on iPad running iOS 7 [\#50](https://github.com/readium/readium-shared-js/issues/50)

- Weird small square clipping \(partial render\) with FXL books in OSX WebView, maybe new "scaler" div regression? [\#39](https://github.com/readium/readium-shared-js/issues/39)

- Broken pagination \(CSS columns\) with Right To Left page progression direction and vertical writing mode [\#38](https://github.com/readium/readium-shared-js/issues/38)

- Reading position is lost when resizing the browser window in a reflow document [\#36](https://github.com/readium/readium-shared-js/issues/36)

**Closed issues:**

- SVG images don't get resized properly [\#111](https://github.com/readium/readium-shared-js/issues/111)

- Support for rendition:viewport [\#86](https://github.com/readium/readium-shared-js/issues/86)

- Zoom value of 100% creates unexpected results \(over-zoomed and clipped\) [\#85](https://github.com/readium/readium-shared-js/issues/85)

- Media Overlays play/pause/resume, playback at visible element OR preserved previous location? [\#58](https://github.com/readium/readium-shared-js/issues/58)

- Text highlighting  [\#24](https://github.com/readium/readium-shared-js/issues/24)

**Merged pull requests:**

- Visibility computations by client rectangles, vertical writing mode \(column layout\) \#87 [\#113](https://github.com/readium/readium-shared-js/pull/113) ([JCCR](https://github.com/JCCR))

- Split apart @larsvoigt's work that adds support for next/previous button... [\#100](https://github.com/readium/readium-shared-js/pull/100) ([dmitrym0](https://github.com/dmitrym0))

- getWidthFactor \(shared-js\) [\#93](https://github.com/readium/readium-shared-js/pull/93) ([danielweck](https://github.com/danielweck))

- MathJax support, non-delayed epubReadingSystem & iframe security fix [\#76](https://github.com/readium/readium-shared-js/pull/76) ([JCCR](https://github.com/JCCR))

- Added missing getElementByCfi\(\) to ReadiumSDK.Views.ScrollView [\#31](https://github.com/readium/readium-shared-js/pull/31) ([jansc](https://github.com/jansc))

- Made removeHighlight work in IE. elem.remove\(\) was experimental DOM API [\#30](https://github.com/readium/readium-shared-js/pull/30) ([jansc](https://github.com/jansc))

- spineItem inherits rendition properties from package [\#29](https://github.com/readium/readium-shared-js/pull/29) ([danielweck](https://github.com/danielweck))

- Hotfix/one page view spine item passing [\#25](https://github.com/readium/readium-shared-js/pull/25) ([aadamowski](https://github.com/aadamowski))

- Fixes bug 76 where fixed page background was incorrectly scaled. \(take 2\) [\#28](https://github.com/readium/readium-shared-js/pull/28) ([becka11y](https://github.com/becka11y))

- Bug76 [\#27](https://github.com/readium/readium-shared-js/pull/27) ([becka11y](https://github.com/becka11y))

- jQuery automatically adds css prefix when necessary. No need to add them [\#23](https://github.com/readium/readium-shared-js/pull/23) ([ghusse](https://github.com/ghusse))

## [Release-0.14](https://github.com/readium/readium-shared-js/tree/Release-0.14) (2014-04-30)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/0.10...Release-0.14)

**Closed issues:**

- There is no getCurrentSelectionCfi\(\) function in reader\_view.js [\#17](https://github.com/readium/readium-shared-js/issues/17)

**Merged pull requests:**

- Workaround for fetching spine items with encoded URIs [\#21](https://github.com/readium/readium-shared-js/pull/21) ([yuriyp](https://github.com/yuriyp))

- If clientRects are empty, try next element [\#20](https://github.com/readium/readium-shared-js/pull/20) ([yuriyp](https://github.com/yuriyp))

- Prefixes for transform: scale [\#19](https://github.com/readium/readium-shared-js/pull/19) ([yuriyp](https://github.com/yuriyp))

- Special treatment of the hidden elements in navigation logic [\#18](https://github.com/readium/readium-shared-js/pull/18) ([yuriyp](https://github.com/yuriyp))

- Cross-browser navigation logic for reflowable view [\#16](https://github.com/readium/readium-shared-js/pull/16) ([yuriyp](https://github.com/yuriyp))

- Feature/deep link cfi resolve [\#14](https://github.com/readium/readium-shared-js/pull/14) ([bormind](https://github.com/bormind))

- Allow the CSS URL for annotations to be specified via an option has to the reader\_view constructor [\#10](https://github.com/readium/readium-shared-js/pull/10) ([dmitrym0](https://github.com/dmitrym0))

- Feature/web annotations after refactor \(spine idrefs, not spine indeces\) [\#8](https://github.com/readium/readium-shared-js/pull/8) ([dmitrym0](https://github.com/dmitrym0))

- Preliminary implementation of Audio Player support for Desktop Browsers. [\#6](https://github.com/readium/readium-shared-js/pull/6) ([yuriyp](https://github.com/yuriyp))

- Cross-browser navigation logic for reflowable view [\#15](https://github.com/readium/readium-shared-js/pull/15) ([yuriyp](https://github.com/yuriyp))

- Removing the secondary player [\#13](https://github.com/readium/readium-shared-js/pull/13) ([yuriyp](https://github.com/yuriyp))

- Expose the current spine item using a getCurrentSpineItem\(\) getter method on reflowable, scrollable and one page views. [\#12](https://github.com/readium/readium-shared-js/pull/12) ([aadamowski](https://github.com/aadamowski))

- Annotations refactor & more [\#11](https://github.com/readium/readium-shared-js/pull/11) ([JCCR](https://github.com/JCCR))

- Allow the CSS URL for annotations to be set via reader\_views updateSettings functionality. [\#9](https://github.com/readium/readium-shared-js/pull/9) ([dmitrym0](https://github.com/dmitrym0))

- Feature/web annotations [\#7](https://github.com/readium/readium-shared-js/pull/7) ([dmitrym0](https://github.com/dmitrym0))

## [0.10](https://github.com/readium/readium-shared-js/tree/0.10) (2013-12-20)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/Release-0.10...0.10)

## [Release-0.10](https://github.com/readium/readium-shared-js/tree/Release-0.10) (2013-12-19)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/Release-0.9...Release-0.10)

**Closed issues:**

- Can't see epub on Android [\#2](https://github.com/readium/readium-shared-js/issues/2)

**Merged pull requests:**

- Added a way to manually notify shared-js that I have changed the view… [\#5](https://github.com/readium/readium-shared-js/pull/5) ([ryanackley](https://github.com/ryanackley))

- Removed unnecessary calls to \_.template [\#4](https://github.com/readium/readium-shared-js/pull/4) ([ryanackley](https://github.com/ryanackley))

- Fix infinite loop bug [\#3](https://github.com/readium/readium-shared-js/pull/3) ([korprulu](https://github.com/korprulu))

## [Release-0.9](https://github.com/readium/readium-shared-js/tree/Release-0.9) (2013-09-04)

[Full Changelog](https://github.com/readium/readium-shared-js/compare/Release-0.7...Release-0.9)

**Merged pull requests:**

- Fixing indexing and text offset problems in injectCFIMarkerIntoText. [\#1](https://github.com/readium/readium-shared-js/pull/1) ([marcuswu](https://github.com/marcuswu))

## [Release-0.7](https://github.com/readium/readium-shared-js/tree/Release-0.7) (2013-07-19)



\* *This Change Log was automatically generated by [github_changelog_generator](https://github.com/skywinder/Github-Changelog-Generator)*