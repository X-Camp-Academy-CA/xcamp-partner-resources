# X-Camp Partner Resources

Winner letters. A partner sends one of these pages to the winners of its contest. The page
congratulates the winner. It also shows the X-Camp courses and the award credit.

Your site is live at
**https://x-camp-academy-ca.github.io/xcamp-partner-resources/**

## Pages

| Contest | UTM source | URL |
|---|---|---|
| CALICO Fall 2026 | `calico` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-calico.html) |
| MACSO 2026 | `macso` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-macso.html) |
| GPL 2026 | `gpl` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-gpl.html) |
| HPI 2026 | `hpi` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-hpi.html) |
| LIT 2026 | none — see below | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-lit.html) |
| TACO 2026 | `taco` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-taco.html) |
| TeamsCode 2026 | `teamscode` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-teamscode.html) |
| October 2026 update | `202610update` | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-2026-202610update.html) |
| Template | — | [open](https://x-camp-academy-ca.github.io/xcamp-partner-resources/xcamp-winner-letter-template.html) |

The text is the same on each page. Only the UTM source is different. The UTM source tells
you which partner sent the click.

The October 2026 update page is the new version of the letter. It replaces the old
`XCamp_Winner_Letter.html` (see open problem 4). It has the Google Analytics tag and the
UTM source `202610update` on all 19 links.

**We're Hiring section (added Nov 29, 2026).** The CALICO, MACSO, TACO, TeamsCode, GPL and
October 2026 update pages have a "We're Hiring" section just before the final call to
action. It invites winners to apply as a TA or teacher on the Join Us page
(`https://x-camp.academy/about-us/join-us?utm_source={partner}`). TA requirement (from HR):
the TA's USACO level is higher than the level of the class they support. The HPI and LIT
pages do not have this section yet.

## How to make a new letter

1. Copy an existing letter. Give the copy the new name.
2. Change the UTM source on all 19 links to the new partner.
3. Check the count. Each page must have 19 links with the same UTM source.
4. Ask Shanshan for the UTM source if the partner is new. Shanshan owns the UTM list.

The link format is:

```
https://x-camp.academy/contact-us?utm_source={partner}
```

The 19 links are 15 `href` links in the page (including the Join Us button) and 4 `link:`
entries in the course-finder script. The QR code text (`text: 'https://x-camp.academy/contact-us'`)
does not have a UTM source. It is not counted in the 19. (HPI and LIT still have 18 links,
because they have no hiring section.)

To check the count, run:

```
grep -o 'utm_source=[a-z0-9-]*' xcamp-winner-letter-2026-{partner}.html | sort | uniq -c
```

The result must be one line: `19 utm_source={partner}`.

Use this pattern for the file name:

```
xcamp-winner-letter-{year}-{partner}.html
```

- Write all characters in lower case. Use a hyphen between words.
- `{partner}` must be the same as the UTM source for that partner.
- Name the page after the **contest**, not after the partner. One partner can hold two
  contests. Example: Harker Programming Club holds both HPI and GPL.

## Open problems

**1. The LIT letter has no UTM source.** Its 18 links do not track. This letter went to the
LIT winners in June 2026, so X-Camp has no click data from it. Add `utm_source=lit` before
you send this page again.

**2. The UTM sources `gpl` and `202610update` are new.** Shanshan's table of September 28
has `hpi`. It does not have `gpl` or `202610update`. Ask Shanshan to add both to the table.
(`calico` is already on her list.)

**3. The template page is empty.** The file holds 2 bytes. Fill the page or delete the file.

**4. One old link is dead.** `XCamp_Winner_Letter.html` went to 114 winners on 24 June 2026.
That file is no longer in this repository. The link returns a 404 error. Use the October
2026 update page for new sends.

## Google Analytics

Each page has the Google Analytics tag `G-L64HE50P6M` in the `<head>` block. The template
page does not have the tag. Copy this block into each new page, directly after `<head>`:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-L64HE50P6M"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-L64HE50P6M');
</script>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
```

This `<meta http-equiv>` line replaces `<meta charset="UTF-8">`. Do not keep both.

Google keeps event data for 14 months (set Nov 2026).
