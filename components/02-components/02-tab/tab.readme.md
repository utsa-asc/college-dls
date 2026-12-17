# Tab Documentation

Original source from [https://utsa-asc.github.io/college-dls/college-dls/reference/behavior.html#tab-component](https://utsa-asc.github.io/college-dls/college-dls/reference/behavior.html#tab-component)

## Implementation Notes

This component may be big enough to promote to a section component.


### Linking to a tab

Add a panel's `id` to the page URL to open that tab on load. For example, `page.html#tab-03` opens the third tab in this preview. Selecting a tab also updates the address bar, so the easiest way to get a link is to select the tab and copy the address. A link to any element with an `id` inside a panel opens that panel and scrolls to the element.

This behavior is in the "TAB DEEP LINKS" section of `src/js/bundle/college-dls-umd.js`. Without JavaScript, all panels are shown and the tabs act as jump links.

### Tab ids

The CMS generates each tab's `id` from its tab group and its position in that group, so ids stay unique when a page has more than one tab group. The ids in this preview (`tab-01`, `tab-02`) are samples and won't match the ones on a CMS page.

- A link points to a position, not to specific content. Adding, removing or reordering tabs can make an existing link open a different tab.
- After changing the tab order, check and update any links to those tabs.
- To keep existing links working, add new tabs at the end.

For developers working on the template:

- Each `id` must be unique on the page, including across multiple tab groups.
- The tab link needs `id="{id}-tab"`, `href="#{id}"` and `aria-controls="{id}"`. The panel needs `id="{id}"` and `aria-labelledby="{id}-tab"`.
