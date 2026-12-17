# Global Footer Documentation
Original source from [https://utsa-asc.github.io/college-dls/college-dls/reference/navigation-standard.html#footer](https://utsa-asc.github.io/college-dls/college-dls/reference/navigation-standard.html#footer)

<h2 id="footer-variants">Choosing a variant</h2>

Each variant has its own documentation page. This page covers the default, College.

| Variant | Use it when | Unit contact information |
| --- | --- | --- |
| **College** (default), [below](#college-footer) | The site is a college or department site on this design system. Place it below the [Site Footer](site-footer), or use it alone if the page needs only the university footer. | None. The Site Footer supplies it. |
| [**Two Column**](global-footer--two-col) (WIP) | The site is on an older CMS template, one unit owns it, and its contact information fits in a logo, social icons and three contact lines. Not for college sites on this design system yet. | Yes, in the left column. |
| [**Marketing**](global-footer--marketing) | The page is a university-level or campaign page that needs the larger set of university quick links. | None. |
| [**Outdated**](global-footer--outdated) | Never on new work. Kept for reference. | None. |

Use one global footer per page, and the same variant across a whole site.

<h2 id="college-footer">College footer</h2>

- **Handle:** `@global-footer`
- **Root element:** `<footer id="footer">`

The standard university footer for college and department sites. It shows the university's own information only, so it is the same on every site.

### When to use it

- Use it at the bottom of college and department pages. The reference pages in this library use it.
- Place the [Site Footer](site-footer) directly above it to show the unit's address, phone and email. Custom landing pages and one-page sites can leave the Site Footer out.
- Do not use it on a page that has the Two Column footer. That variant already includes the university information.

### What it contains

| Part | Content |
| --- | --- |
| University logo | Horizontal UT San Antonio logo for dark backgrounds, 42px tall, linked to `https://www.utsa.edu/` |
| Address | One UTSA Circle San Antonio, TX 78249 |
| Information line | 210-458-4011, as a phone link |
| Social icons | Facebook, X, YouTube, LinkedIn, Instagram (university accounts) |
| University links | Careers, Campus Map, Directories, University Organization |
| Copyright line | © year and The University of Texas at San Antonio |
| Policy links | Emergency Response Guide, Policies, Web Accessibility, Required Links, UT System |

### Data requirements

None. All content is written in the template, and the variant reads no fields. The `text` value in the component's context is not used.

- Do not add unit content, or change links or their order, on an individual site.
- The copyright year is typed into the template. Update it each year, or output it automatically in the CMS.

### Layout and responsive behavior

| Screen width | Layout |
| --- | --- |
| Under 992px | Stacked: logo and address, then social icons and university links |
| 992px and up | Side by side: logo and address on the left (4 of 12), icons and links on the right (8 of 12) |

- The navy background runs the full width of the window. The content sits in a `.container`.
- Icons and university links stay right-aligned at every width.
- The copyright and policy links are centered under a dotted line and wrap on narrow screens.

### Accessibility

- Place the footer outside `<main>`, and use one per page. Its styles depend on `id="footer"`, which must be unique.
- The footer has no headings.
- Keep the `aria-label` on each social icon. The icon has no other name.
- White text on navy measures 16.2:1.
- With keyboard focus, text links turn navy on light grey, social icons get an orange background, and the logo gains an orange line below it. Do not remove these styles.

### Dark mode

The footer looks the same in light and dark mode.
