---
name: wingify-variation-code
description: Write the JavaScript and CSS that a Wingify campaign runs on a web page. Use whenever you are about to pass code to the Wingify connector - variation_codes in create_ab_campaign, changes in update_campaign_config, or code for a personalization experience - or when a variation or experience "does not show", flickers, applies twice, or breaks on a React, Next.js, Vue or other single-page site.
---

# Code for Wingify variations and experiences

Wingify changes a page by running your code in the visitor's browser when the
campaign applies. The same rules hold for A/B test variations and
personalization experiences.

## Format

- Send one `<script>` block and/or one `<style>` block per variation:
  `<style>...</style><script>...</script>`.
- Only the first `<script>` and the first `<style>` are used. Put all
  JavaScript in one block and all CSS in one block.
- Send no code for the control. It is the unchanged page.

## Open the page first if you have a browser

If you can drive a real browser (a browser tool, or a coding agent that can run
a headless browser), open the page under test before you write anything. A
plain fetch of the HTML is not enough on most modern sites, because the content
and styles are built by scripts after load. Look at the page at desktop and at
a phone width, and collect:

- **The design system.** Read the computed styles of the main call-to-action
  button, links, headings and body text: font family, sizes and weights,
  colours, border radius, spacing and shadows. New or changed elements must use
  these values, so the variation looks like part of the site, not like a test.
- **Components to reuse.** When you add a button, badge or banner, copy the
  classes of an existing one on the page instead of inventing styles.
- **The real elements.** Find the element the user means and choose its
  selector by the rules below. Check that it matches exactly one element, or
  every element you intend, and that it exists on the other pages in the
  campaign.
- **How the page behaves.** Whether content arrives late, whether it is a
  single-page app, and what changes at the phone width.

Only look. Do not log in, submit forms, add to cart or buy anything, and do not
change anything on the site. If the page needs a login or shows a consent
banner you would have to accept, ask the user instead of getting around it.

After the campaign exists, open each variation's preview link from
`get_campaign_preview_urls_tool` in the same browser, check the change at both
widths, and fix the code before you hand it over. Still give the user the
preview links to check themselves.

Without a browser, use what you can read (a fetch tool, or HTML or screenshots
the user shares), and say which design values are your assumption.

## Know the page before you write

A selector you have not seen on the page is a guess. If you can read the page
(a browsing or fetch tool, or HTML the user pasted), find the element and pick
a selector by what the element is, not how it looks. In order of preference:

1. `#id`;
2. `data-*`, `aria-*`, `role`, `name` or `type` attributes;
3. class names that describe the component (`add-to-cart`, `product-form`);
4. a stable landmark (the page's `h1`, a `form`) and `closest()` or a scoped
   `querySelector` from it.

Do not use utility or styling classes (spacing, colour, grid or breakpoint
classes from a CSS framework), generated class names such as `css-1x2y3z`,
`:nth-child` and other positional selectors, or long `div > div` chains. They
change between pages and releases. Never target Wingify's own `.vwo_*`
classes, and do not put `vwo` in names you create.

If you cannot see the page, ask in plain words which element the user means
(for example "the green button under the price"); do not ask a non-technical
user for a CSS selector. Otherwise say clearly that the selector is your
assumption and must be checked in the preview.

## Write for every page the campaign runs on

The code runs on every page the campaign targets, not only the one you looked
at. A wildcard such as `https://example.com/products/*` covers many pages built
from one template whose content differs: some products have options and
others none, sections appear or are missing. Keep selectors general enough for
all of them. Treat elements that only some pages have as optional: use them
when present and skip that part of the change when absent, instead of stopping
the whole change.

Do not check `location` (path, host or query) in the code to decide whether to
run. The campaign's pages (`urls_to_include`) decide that; a hard-coded check
silently skips pages it did not expect. To change where the code runs, change
the campaign's pages.

## Prefer CSS

For anything that is only appearance (colour, size, spacing, hiding, order),
use a `<style>` rule. It applies before the element exists, keeps applying
when the framework redraws the element, and cannot run twice.

```html
<style>
[data-testid="add-to-cart"] { background: #111 !important; color: #fff !important; }
.promo-strip { display: none !important; }
</style>
```

## JavaScript that survives late loading and redraws

The code runs once, when the campaign applies. An element that appears later
(a React button, a lazy section) is not there yet, and a framework may replace
an element you already changed. So write code that:

1. marks each element it has changed and skips marked ones,
2. runs once immediately,
3. runs again whenever the page changes.

```html
<script>
(function () {
  var SEL = '[data-testid="add-to-cart"]';
  var DONE = 'data-wg-cta';            // marker: already changed

  function apply() {
    vwo_$(SEL).each(function (i, el) {
      if (el.hasAttribute(DONE)) return;
      el.setAttribute(DONE, '1');
      vwo_$(el).html('Add to bag');
    });
  }

  // The code can run again on a single-page app. Keep one observer only.
  if (window.__wgCtaObserver) window.__wgCtaObserver.disconnect();
  apply();
  window.__wgCtaObserver = new Wingify._.WandzMutationObserver(apply);
  window.__wgCtaObserver.observe(document.body, { childList: true, subtree: true });
})();
</script>
```

Why each part matters:

- **Marker on the element, not on `document.body`.** A redrawn element comes
  back without the marker and gets changed again. A flag on the body would
  block that.
- **`Wingify._.WandzMutationObserver`** is the browser's `MutationObserver` on
  the live site and does nothing inside Wingify's visual editor, so the code
  stays quiet when the user opens the campaign there.
- **One observer on `window`, disconnected first.** On a single-page app the
  code can run again after a URL change; without this, observers pile up.
- **`vwo_$(el).html(...)`** rather than `innerHTML`. `vwo_$` (also
  `Wingify.el`) is Wingify's own jQuery-like helper, present on every page
  with the SmartCode. Its `.html()` works with React-rendered elements.
  `.css()`, `.attr()`, `.addClass()` and `.each()` are available too.
- Give the marker and the `window` name a name unique to this change, so two
  campaigns on one page do not collide.
- Observe a narrower container than `document.body` when one stays in place
  across redraws.

## Single-page apps

A single-page app can swap the page content without a reload, and the code
stays loaded. Decide from the page's elements, not the URL: when the target
elements appear, apply the change; when they disappear, remove what the code
added. Never leave duplicate elements, listeners or timers behind.

## Rules for the code

- JavaScript finds, creates and moves elements; CSS paints them. Do not set
  `element.style.*`; add a class and style it in the `<style>` block.
- Never set `innerHTML`. Change text or markup with `vwo_$(selector).html(...)`.
- Use the observer above, not a plain `MutationObserver`.
- Scope new classes and rules to the changed component. Prefer adding a
  self-contained element over rewriting the page's layout.
- Copy: use the user's exact words when they give them. For open-ended copy
  ("make it more convincing"), offer two or three options and let the user
  pick before writing code.
- Device-specific change inside one variation ("smaller on mobile"): wrap the
  CSS in a `@media` rule at the site's own breakpoint and gate any JavaScript
  with the same `matchMedia` query. When the whole test is for one device,
  restrict the campaign's audience instead (`device_types`).
- Keep links, forms, keyboard access and visible focus working unless changing
  them is the task.
- No tracking calls (`VWO.event`, `dataLayer.push` and the like) in variation
  code: the control never runs it, so the numbers cannot be compared. See the
  wingify-metrics skill.

## Inserting new content

When adding an element (a banner, a badge), give it an `id` and check for that
`id` before inserting, so it is never added twice. Put its styling in the
`<style>` block. Set `color` and `background` on the new element itself; the
page's own rules can otherwise leak into it.

## Replacing an image

To swap the picture of an existing `<img>`, use one call so the old image does
not flash while the new one loads:

```js
vwo_$('#hero img').vwoAttr({
  src: NEW_IMAGE_URL, // the absolute URL of the new picture
  loader: true,
  loaderConfig: { pc: '#eeeff1', sc: '#d6d8e2', as: '3s', id: 'hero-img-swap' }
});
```

Use an absolute URL that is already hosted; the connector cannot upload
images. Add `width` and `height` only when the slot has a fixed size, and
`srcSet` when the element has a `srcset`. The `id` must be unique, made of
letters, digits and hyphens, without `vwo`. Do not set `.src` directly.

## When the SmartCode is missing

`vwo_$` and the observer come from the Wingify SmartCode. If
`get_account_details_tool` or a preview tool says the SmartCode is not on the
site, the campaign cannot show there at all. Say so plainly; the site owner
has to install it first.

## Editing existing code

Sending code replaces all of that variation's or experience's code, including
changes the user made in the visual editor. Before you edit:

1. Read the current code with `get_campaign_variation_code_tool`.
2. Start from that code and change only what is asked.
3. The read-out can miss CSS that the user typed in the editor's CSS field.
   If the page relied on such CSS, ask the user for it or tell them to check
   the editor after your update.

## Check it

After saving, get a preview link (`get_variation_preview_url` for one
variation, `get_campaign_preview_urls_tool` for all) and ask the user to open
it in a browser. If the tool says the SmartCode is not installed on the page,
the change cannot show; pass that message on. You cannot see the preview
yourself unless you have a real browser tool.
