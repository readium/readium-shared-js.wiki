## Digital Publishing Roles (WAI ARIA)

> You have hopefully seen the announcement ( https://www.w3.org/blog/2016/12/dpub-aria-1-0-is-released-as-a-candidate-recommendation/ ) about releasing DPUB-ARIA 1.0 ( https://www.w3.org/TR/dpub-aria-1.0/ ) as a Candidate Recommendation. We are now seeking feedback and looking for implementations to fulfill the exit criteria ( https://www.w3.org/TR/dpub-aria-1.0/#exit_criteria ) so we can move to the last stage of publishing the spec. We have some samples of content using dpub-aria roles or their predecessors in the epub:type vocabulary. It would be very helpful to include samples of reading systems that alter their actions based on the presence of these terms in our tests. We may not be able to create standard tests in the way that we can for content samples, but we will be able to use a testimonial-style report about what you do with the roles or epub:type terms.
 
List of roles: https://www.w3.org/TR/dpub-aria-1.0/#roles

Readium's prototype implementation of "popup footnotes" handles the following `epub:type` values: `noteref`, `footnote`, `note`, `rearnote`.

See Pull Requests:
https://github.com/readium/readium-shared-js/pull/270/
https://github.com/readium/readium-js-viewer/pull/505

