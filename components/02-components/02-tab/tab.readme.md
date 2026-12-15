# Tab Documentation

Original source from [https://utsa-asc.github.io/college-dls/college-dls/reference/behavior.html#tab-component](https://utsa-asc.github.io/college-dls/college-dls/reference/behavior.html#tab-component)

## Implementation Notes

This component may be big enough to promote to a section component.


### Linking to a tab

Add a panel's `id` to the page URL to open that tab on load: `page.html#tab-03`. Selecting a tab also updates the address bar, so the link can be copied from there. A link to any element with an `id` inside a panel opens that panel and scrolls to the element.

This behavior is in the "TAB DEEP LINKS" section of `src/js/bundle/college-dls-umd.js`. Without JavaScript, all panels are shown and the tabs act as jump links.

### Tab ids

- Each `id` must be unique on the page, including across multiple tab groups.
- Use lowercase letters, numbers and hyphens, starting with a letter, e.g. `admissions-deadlines`.
- Avoid ids based on position or title. Shared links break when an `id` changes.
- The tab link needs `id="{id}-tab"`, `href="#{id}"` and `aria-controls="{id}"`. The panel needs `id="{id}"` and `aria-labelledby="{id}-tab"`.
