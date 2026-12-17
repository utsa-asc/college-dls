# Two Column Footer

- **Status:** WIP. Implement with caution.
- **Handle:** `@global-footer--two-col`
- **Root class:** `.footer-two-col`

One footer that combines a unit's own contact information with the required university information. A light column on the left belongs to the unit (college, department or office). A navy column on the right belongs to the university and is the same on every site.

In this variant, show only the unit's contact and office information. This footer is currently being designed to phase out the older full width site footers in use on older CMS templates. Adoption into the college-dls sites will be saved for a later phase.

**Content authors:** read [When to use it](#two-col-when), [Unit fields](#two-col-unit-fields), [Content rules](#two-col-content-rules) and [Do and don't](#two-col-do-dont).
**Developers:** read the whole page.

<h2 id="two-col-when">When to use it</h2>

Use it when the site is on an older CMS template, one unit owns the whole site, and its contact information fits in a logo, social icons and contact lines. To compare it with the other footers, see [Choosing a variant](global-footer#footer-variants).

The Two Column variant **replaces both** the Site Footer and the College footer. Use one or the other approach across a whole site, not a mix.

Do not use it when:

- The page also renders the Site Footer or another Global Footer variant. Contact details and university links would appear twice.
- The page must show the Marketing quick links directly, such as Report Fraud, Title IX Reporting or Clery Information. This variant does not show them.

<h2 id="two-col-data">Data requirements</h2>

The context has one object, `unit`, which each site fills in. The university column and the copyright line are hard-coded in the template. They are not fields and cannot be changed through the config or the CMS. See [Fixed content](#two-col-fixed).

In the table below:

- **Required** means the footer is incomplete or inaccessible without it. The template does not check for missing values or enforce limits, so check them in the CMS or in review.
- **Limits** keep the layout readable at 320px wide. They are design limits, not limits in the code.

<h3 id="two-col-unit-fields">Unit fields (Site/Content owners)</h3>

| Field | Type | Required | If empty | Limits | Example |
| --- | --- | --- | --- | --- | --- |
| `unit.name` | Text | Yes | The heading is blank when there is also no logo. | 60 characters. Official unit name, no abbreviations. | `University College` |
| `unit.logo.src` | Image path | No | `unit.name` is shown as heading text. | One approved one-line SVG. See [Unit logo](#two-col-logo). | `/college-dls/college/images/logos/University_College_Type_1Line_Blu.svg` |
| `unit.logo.alt` | Text | No | `unit.name` is used. | 60 characters. Must match the words in the logo. | `University College` |
| `unit.social` | List | No | The icon row is omitted. | 0 to 5 items, one per platform. | See the next three rows. |
| `unit.social[].icon` | One of the [allowed values](#two-col-social) | Yes, per item | The link has no visible icon. | Allowed values only. | `instagram` |
| `unit.social[].label` | Text | Yes, per item | The link has no accessible name, which fails WCAG. | 80 characters. Format: unit name + "on" + platform. | `University College on Instagram` |
| `unit.social[].url` | URL | Yes, per item | The link goes nowhere. | Full `https://` address of an official account. | `https://www.instagram.com/your-account/` |
| `unit.contact` | Object | Yes | The contact list is omitted. | At least one of `phone` or `email`. | See the next five rows. |
| `unit.contact.location` | Text | No | The line and its icon are omitted. | 60 characters. Building and room only. | `Main Building, Suite 4.120` |
| `unit.contact.mapUrl` | URL | No | `location` is shown as plain text, not a link. | A `https://map.utsa.edu/` address. | `https://map.utsa.edu/` |
| `unit.contact.phone` | Text | Yes, if there is no email | The line and its icon are omitted. | 12 characters, as `###-###-####`. One number. | `210-555-0100` |
| `unit.contact.phoneLink` | Text | Yes, with `phone` | `phone` is shown as plain text, not a link. | 12 characters: `+1` and 10 digits, no spaces or punctuation. | `+12105550100` |
| `unit.contact.email` | Email address | Yes, if there is no phone | The line and its icon are omitted. | 40 characters. One shared `@utsa.edu` mailbox. | `your-college-email@utsa.edu` |

<h3 id="two-col-fixed">Fixed content (hard-coded)</h3>

This content is the same on every site. To change it, the web team edits `global-footer--two-col.hbs`, and every implementation must then be updated to match.

| Part | Content |
| --- | --- |
| Copyright line | © 2026 The University of Texas at San Antonio |
| University logo | UT San Antonio logo for dark backgrounds, linked to `https://www.utsa.edu/` |
| Social icons | Facebook, X, YouTube, LinkedIn, Instagram (university accounts) |
| Policy link | Emergency Response Guide: `https://www.utsa.edu/safety/` |
| Policy link | Policies: `https://www.utsa.edu/hop/` |
| Policy link | Web Accessibility: `https://www.utsa.edu/accessibility/` |
| Policy link | Required Links: `https://www.utsa.edu/requiredlinks/` |
| Policy link | UT System: `https://www.utsystem.edu/` |
| Address | One UTSA Circle, San Antonio, TX 78249 |
| Information line | 210-458-4011, as a phone link |

**Yearly update:** the copyright year is typed into the template. Change it each January.

### What happens when fields are empty

- An empty optional field is left out along with its icon. No blank line or gap remains.
- **The layout never collapses to one column.** Both columns always appear from 992px up, even if the unit column holds only a name and the copyright line.
- If there is no contact information at all, leave out the whole `contact` object. An object with only empty values produces an empty list in the HTML. A unit with neither a phone nor an email should use the College variant.

<h2 id="two-col-content-rules">Content rules</h2>

### What goes where

The order is fixed by the template.

1. **Unit column:** logo or name, social icons, location, phone, email, copyright.
2. **University column:** university logo, social icons, policy links, address, information line.

List social links in this order: Facebook, X, YouTube, LinkedIn, Instagram. Skip any the unit does not use. The unit column does not take a link list.

### Nothing twice

Keep university content out of the unit column. Leave out "The University of Texas at San Antonio", One UTSA Circle, the 210-458-4011 number, university social accounts and any policy link. The right column and copyright line already cover them.

<h3 id="two-col-logo">Unit logo</h3>

- Use an approved file from University Marketing.
- The file should be an SVG, with blue lettering, a transparent background, a `viewBox` and no empty space around the artwork. Do not use PNG or JPG. If there is no SVG, leave the logo empty and the name appears as text.
- The logo displays about 20px tall. Its width follows from its proportions, and it shrinks to fit on narrow screens.
- **If the unit name is longer than about 30 characters, leave the logo empty.** The name then appears as text, which wraps. A long one-line logo shrinks to about 11px tall on a 320px phone.
- Do not recolor, crop, stretch or recreate a logo, and do not add a second one. If the unit has no approved file, leave the logo empty and use the name.
- The unit logo is not a link. The site header already links home.

<h3 id="two-col-social">Social links</h3>

| Platform | `icon` | Platform name in `label` |
| --- | --- | --- |
| Facebook | `facebook` | Facebook |
| X | `x-twitter` | X |
| YouTube | `youtube` | YouTube |
| LinkedIn | `linkedin` | LinkedIn |
| Instagram | `instagram` | Instagram |

- Use Font Awesome brand names (classes)
- Link only to active accounts the unit owns. Do not link to a personal account or a single post.
- Make sure link/anchor labels are specific to the account "Department on Facebook", not "Facebook".

### Phone and email

- Show phone numbers as `210-458-4110`, to match the university number.
- Enter the email address alone.
- Use a shared mailbox, not a personal address.

### Link text

- Name the destination: "Web Accessibility", not "Click here", "Learn more" or a pasted URL.
- Open every link in the same tab. Do not add `target="_blank"`.

## Layout and responsive behavior

| Screen width | Layout | Column split |
| --- | --- | --- |
| Under 992px | Stacked, unit first and university second | Full width each |
| 992px to 1199px (`lg`) | Side by side | 8 of 12 / 4 of 12 |
| 1200px and up (`xl`) | Side by side | 9 of 12 / 3 of 12 |

- The backgrounds run the full width of the window, so the footer sits outside any `.container`.
- Side by side, the columns match in height and the copyright line sits at the bottom of the unit column. Stacked, it comes just before the navy column.
- Reading order is the same in both layouts.
- Long names, emails and addresses wrap. Nothing scrolls sideways at 320px.

## Implementation notes

- Place the footer outside `<main>`, as a direct child of `<body>` or of a plain wrapper `<div>`. The Fractal preview puts it inside `<main>`, so check landmarks on a real page.
- **Do not add `id="footer"`.** The other variants style everything inside `#footer`, and those rules would override this variant.
- Reference it in a page with the handle `@global-footer--two-col`. In another template, pass the `unit` context shown in this document.
- Colors are set by four custom properties on `.footer-two-col`: `--footer-two-col-bg`, `--footer-two-col-color`, `--footer-two-col-accent` and `--footer-two-col-focus`. Sites should not override them.
- Icons need Font Awesome Pro and the fonts need Adobe Fonts. Both are licensed for `*.utsa.edu` domains.

## Accessibility requirements

- **Landmarks:** one `<footer>` per page, outside `<main>`, so it is announced as the page's content information. The policy links are in a `<nav>` named "University policies and resources".
- **Headings:** the unit name or logo is an `<h2>`, the only heading in the footer. Do not change its level. The page needs its own `<h1>`.
- **Lists:** social, contact and policy links are real lists. Do not replace them with line breaks.
- **Images:** logo alt text gives the words in the logo, without "logo" or "image". The university logo is a link, so its alt text names the destination.
- **Icon links:** every social link needs a `label` that names both the account owner and the platform. Two links called "Facebook" cannot be told apart. The icons themselves are hidden from screen readers.
- **Links:** text links are always underlined, so color is never the only cue. The underline thickens on hover. Social icons gain an underline on hover.
- **Focus:** every link shows a 3px outline with keyboard focus: orange in the unit column, white in the university column. Do not remove it.

Measured contrast:

| Element | Light mode | Dark mode | Minimum |
| --- | --- | --- | --- |
| Unit text, links and social icons | 15.0:1 | 18.3:1 | 4.5:1 |
| Unit contact icons and focus outline | 4.2:1 | 5.4:1 | 3:1 |
| University text, links, icons and focus outline | 16.2:1 | 16.2:1 | 4.5:1 |

The orange passes for icons and outlines only. Do not use it for text in the light unit column. The dotted line is decorative and has no contrast requirement.

## Dark mode

Only colors change. Layout, sizes and content stay the same.

| Part | Light | Dark |
| --- | --- | --- |
| Unit background | `$white-b` | `$grey-e` |
| Unit text and links | `$blue` | `$white` |
| Unit contact icons and focus outline | `$orange-a11y` | `$orange` |
| Unit logo | Blue, as supplied | Shown white with a CSS filter |
| University column | `$blue` with white | No change |

- The filter is the one the site navigation uses for college logos, so one blue file serves both modes. Do not upload a separate white logo.
- In Fractal, dark mode follows `data-bs-theme="dark"`. The production `site.css` follows the visitor's system setting.

<h2 id="two-col-do-dont">Do and don't</h2>

| Do | Don't |
| --- | --- |
| Use this variant as the only footer on the page. | Add it below a Site Footer or another Global Footer. |
| Use an approved one-line blue SVG, or the name as text. | Upload a PNG, a two-line logo or a homemade logo. |
| Write "University College on Instagram" as a social label. | Write "Instagram" or leave the label blank. |
| Give one main phone number and one shared email. | List individual staff or several offices. |
| Leave an unused optional field empty. | Type "N/A", "TBD" or a placeholder link. |
| Keep the university column exactly as supplied. | Add, remove, reorder or restyle its links. |
| Link to accounts the unit owns and updates. | Link to university accounts from the unit column. |
| Test at 320px, 992px and 1200px, in both color modes. | Override the colors or remove the focus outline. |

## Example context

A complete context with placeholder unit data.

```json
{
  "unit": {
    "name": "University College",
    "logo": {
      "src": "/college-dls/college/images/logos/University_College_Type_1Line_Blu.svg",
      "alt": "University College"
    },
    "social": [
      { "icon": "facebook", "label": "University College on Facebook", "url": "#unit-facebook" },
      { "icon": "x-twitter", "label": "University College on X", "url": "#unit-x" },
      { "icon": "youtube", "label": "University College on YouTube", "url": "#unit-youtube" },
      { "icon": "instagram", "label": "University College on Instagram", "url": "#unit-instagram" }
    ],
    "contact": {
      "location": "Building Name, Suite 0.000",
      "mapUrl": "https://map.utsa.edu/",
      "phone": "210-555-0100",
      "phoneLink": "+12105550100",
      "email": "your-college-email@utsa.edu"
    }
  }
}
```

The smallest valid `unit` object has a name and one way to make contact:

```json
{
  "name": "University College",
  "contact": {
    "email": "your-college-email@utsa.edu"
  }
}
```

## Before this moves to Exported status

- Mocking up of breadcrumbs above the unit name
- Initial implementation in the older cascade templates (BS 4)
- More testing with various departments and units that have longer unit names, or multiple addresses and points of contact
- Brand approval of the length limits and allowed platforms above.
- Syncing University footer links and URLs across all variants
