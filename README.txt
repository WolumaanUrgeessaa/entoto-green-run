Entoto Green Run 2027 — Project README
======================================

Student name : Woluman Urgesa Feyisa
Student ID   : wolumaan@gmailcom

1. Design
---------
I wanted a "green hills" feel: deep forest greens for the header, footer
and hero, a soft cream background so long text stays readable, and a bright
lime accent for buttons, badges and the little rules under the headings.
The palette lives in the :root block of css/styles.css (--green-900,
--green-700, --green-500, --lime, --cream, --cream-2, --ink, --white,
--alert).

Typography is a system font stack ("Segoe UI", "Helvetica Neue", Arial,
sans-serif) so the site loads fast and looks native on every device with
no network request. Body text is 1rem (16px) with a 1.65 line height.
Headings are 1.9rem on phones and grow to 2.6rem on desktop.

2. Breakpoints
--------------
Two breakpoints, both min-width, because those are the two points where the
content actually needs to change:

  40em (640px): header switches from stacked brand+nav to one row; cards go
  from one column to two; the "what to bring" list goes from one to three
  columns; the form grid goes from one to two; the cause section becomes
  two columns; the footer becomes a row.

  64em (1024px): cards go to four columns; the race-info page becomes the
  two-column layout (content + sidebar) and the sidebar sticks; the hero
  heading hits its biggest size; the small scroll cue under the hero button
  appears.

Everything is mobile-first: the base rules describe the phone layout and
each media query only adds to it.

3. Header: fixed or sticky?
---------------------------
Sticky (position: sticky). With sticky the header stays in the normal
document flow, so it cannot cover the top of the page content the way a
fixed header can. That saves me from guessing a padding-top for <body>
that would break at some widths. The header has z-index 50 so it always
sits above the cards and images when they overlap it.

4. Sidebar on phones
--------------------
On phones the "Quick facts" sidebar moves below the main content. The
page starts with the h1, the intro and the "On this page" jump list — the
first things a phone user (and a screen reader) should meet. The sidebar
is then a short summary at the bottom, and every fact it shows is repeated
inside the schedule table anyway, so nothing is lost. On desktop (64em and
up) the sidebar sits beside the content on the right and sticks while the
reader scrolls.

5. Why the phone field is not type="number"
-------------------------------------------
Phone numbers are identifiers, not quantities. type="number" would add
spinner arrows, allow the letter "e", accept negative signs and let the
browser strip leading zeros — and a phone number like 0912345678 starts
with a zero. It also makes screen readers announce "spin button". Instead
the field uses type="tel" with inputmode="numeric" so phones still show the
numeric keypad, plus a pattern of [0-9]{10}, a title attribute, and a hint
tied to the field with aria-describedby.

6. Why the server must still validate
-------------------------------------
Browser validation is only a convenience for honest users. Anyone can open
the developer tools and delete the required / minlength / pattern / min /
max / maxlength attributes, or send a POST request to /register with curl.
HTML attributes are checked on the client only, so they protect nothing on
the server. The back-end volunteer should re-check every field: required
fields present, name length, email format, exactly ten digits in the phone
number, date of birth no later than 2021-03-14, a category from the allowed
four (never the sold-out Early-Bird), a T-shirt size from the list,
supporters between 0 and 5, an uploaded file of an acceptable type and
size, a message up to 300 characters, and the agreement checkbox. Anything
invalid should be rejected and the errors reported back to the runner.

7. A specificity problem I met
------------------------------
The schedule table uses tbody tr:nth-child(even) to give every second row
a cream background, and I also added a full-width divider row
<tr class="schedule-divider"> with a green <th> inside. The divider row
kept getting striped because tbody tr:nth-child(even) (specificity 0,1,2)
beat .schedule-divider (0,1,0), and the row background showed through.

I fixed it without !important by putting the background on the cell instead
of the row: .schedule-divider th { background: var(--green-500); }. The
<th> paints its own background on top of the row, so the stripe does not
matter anymore and no specificity war is needed.

8. How I tested accessibility
-----------------------------
- Keyboard: I tabbed through all three pages and through the whole form
  in Chrome and Firefox. The first tab stop is the skip link. Every nav
  link, card, footer link, form control and both buttons can be reached,
  and every focusable element shows a visible focus style (3px outline on
  links and buttons, plus a soft green box-shadow ring on form controls).
- The schedule table scrolls inside its own container, so I gave the
  container tabindex="0" and role="region" with an aria-label so keyboard
  users can scroll it.
- Alt text: meaningful images have descriptive alt text. The logo's alt
  says where the link goes. The hero image is a CSS background so it adds
  no screen-reader noise. Decorative symbols (the arrow in "Back to top",
  the asterisk in the form note) are hidden with aria-hidden="true" and
  have hidden text equivalents.
- Labels: every input, select, textarea and file field has a visible
  <label> bound with for/id. Radio and checkbox groups use role="radiogroup"
  / role="group" with aria-labelledby. The phone and date-of-birth hints
  are tied to their fields with aria-describedby.
- Headings: one h1 per page, then h2 for sections and h3/h4 inside them.
  No level is skipped. Each section is labelled by its heading with
  aria-labelledby.
- Contrast: the green/cream/lime combinations were checked with a contrast
  checker; body text is dark on cream, and hero text sits on a dark gradient
  over the image. I also checked the site still works with animations off
  and with "reduce motion" enabled.

9. Asset credits
----------------
All the SVG artwork in this project was drawn by me (logo.svg, hero.svg,
card-kids.svg, card-fun.svg, card-challenge.svg, card-earlybird.svg,
marta.svg, poster.svg, og.svg). No third-party illustrations are used.

VIDEO — you must add this yourself and credit it here before submitting:
  media/promo.mp4 was downloaded from [SOURCE — e.g. Pexels, paste URL]
  Licence: [e.g. Pexels Licence]

No web fonts, icon libraries, CSS frameworks or JavaScript are used.

10. Requirements I could not complete
-------------------------------------
- Everything in the HTML/CSS brief is implemented. The one thing to note is
  that the og:image tag points at images/og.svg. SVG is fine for local
  checking, but most social networks expect a raster image — before the
  club publishes the site, export a 1200x630 JPG or PNG from og.svg and
  change og:image to its absolute URL (for example
  https://entotogreenrun.example/images/og.jpg).
- The video clip media/promo.mp4 is not included in this submission. The
  <video> element still shows the poster and controls, but the file needs
  to be added before race day. See section 9.