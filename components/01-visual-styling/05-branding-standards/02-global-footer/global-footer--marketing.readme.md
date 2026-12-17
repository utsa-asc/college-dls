# Marketing Footer

- **Handle:** `@global-footer--marketing`
- **Root element:** `<footer id="footer" class="secondary-footer">`

A larger university footer with a full set of quick links and the stacked university logo. To compare it with the other footers, see [Choosing a variant](global-footer#footer-variants).

## When to use it

- Use it on university-level and campaign pages that need the quick links, such as Report Fraud, Title IX Reporting and Clery Information.
- Do not use it on college or department sites. Use the [College](global-footer) footer, or see [Choosing a variant](global-footer#footer-variants) for sites on older CMS templates.
- Use it as the only global footer on the page.

## What it contains

| Part | Content |
| --- | --- |
| Follow Us | Facebook, X, YouTube, LinkedIn, Instagram (university accounts) |
| Contact Information | One UTSA Circle San Antonio, TX 78249, and 210-458-4011 as a phone link |
| Quick Links, column 1 | Careers, Maps & Directions, Directories, University Organization |
| Quick Links, column 2 | Report Fraud, Title IX Reporting, Sexual Harassment and Sexual Misconduct Policy, Clery Information |
| Quick Links, column 3 | Counseling/Mental Health, ADA Resources, Free Speech & Civil Discourse |
| University logo | Stacked UT San Antonio logo for dark backgrounds, 130px tall, linked to `https://www.utsa.edu/` |
| Copyright line | © year and The University of Texas at San Antonio |
| Policy links | Emergency Response Guide, Policies, Web Accessibility, Required Links, UT System |

## Data requirements

None. All content is written in the template, and the variant reads no fields.

- Do not add unit content, or change links or their order, on an individual site.
- The copyright year is typed into the template. Update it each year, or output it automatically in the CMS.

## Layout and responsive behavior

| Screen width | Layout |
| --- | --- |
| Under 768px | Everything stacked in one column |
| 768px to 991px | Social icons and contact information first, then quick links in three columns |
| 992px and up | Social icons and contact information on the left (4 of 12), quick links in three columns on the right (8 of 12) |

The logo, copyright and policy links are centered below the columns at every width.

## Accessibility

- Place the footer outside `<main>`, and use one per page. Its styles depend on `id="footer"`, which must be unique.
- "Follow Us", "Contact Information" and "Quick Links" are `<h2>` headings. Do not change their level.
- Keep the `aria-label` on each social icon. The icon has no other name.
- White text on navy measures 16.2:1, and the light blue headings 11.7:1.
- With keyboard focus, text links turn navy on light grey, social icons get an orange background, and the logo gains an orange line below it. Do not remove these styles.

## Dark mode

The footer looks the same in light and dark mode.
