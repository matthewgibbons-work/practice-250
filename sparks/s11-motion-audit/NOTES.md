> Model answer, written by Claude for the instructor's practice repo.

# NOTES — S11 · Motion and an audit

## Intent
The Riverside Volunteers' Saturday Cleanup page is for neighbours deciding whether to come: a parent checking on a phone whether there's a job for their kids, someone with a screen reader looking for when and where, someone who gets dizzy when things move. It has to work for all of them, not just for a laptop with a mouse. The one bit of motion I keep should help people notice the next cleanup date, once, then get out of the way.

Prediction: The tools will catch the image with no alt, the grey text, and the table with no headers. Only my hands will find the bounce, the missing focus ring, the hover-only cards, Sign up being skipped by Tab, the sideways scrolling at 320px, and the cut-off notice. I don't think either tool will mind the "Click here" link or the h2 → h4 jump.

What it used: By hand I found eleven problems and fixed all eleven (the table in `audit.html`). The keyboard found three: no focus ring, hover-only cards, and Sign up skipped because it was an `<a>` with no `href`. 320px found the 860px table, and the notice's fixed height was the 200% zoom problem. Reduced motion found the endless bounce. Reading the headings, the links, and the table's markup found the h2 → h4 jump, "Click here", and the missing caption and `<th>`. The contrast formula found the grey text at 2.38:1. Then the Feedback checks, after my fixes, found two things I'd missed entirely: the validator rejected spaces in the picture's `src`, and axe flagged contrast on the banner, which my own fade-in caused. So I was wrong that the tools would only repeat what I'd found by hand: the validator caught a problem none of my hand checks could see, and axe caught one I'd added.

## AI use
Copilot in VS Code (agent mode). The brief's prompt made the empty `audit.html` table: a caption and four column headers, rows left for me. I ran every check myself and filled in the rows. For each fix I asked what caused it first, then for the smallest change that fixed it. For the motion I gave it my intent and asked for a plan first: what moves, for how long, and what happens with reduced motion on.

## Accepted / changed / rejected
- Accepted: Sign up as a real link, an email with the subject filled in, relabelled "Sign up by email" so nobody expects a form.
- Rejected: `tabindex="0"` on the old `<a>`. It would make Sign up reachable with Tab, but it still wouldn't go anywhere when you pressed Enter.
- Accepted: `alt=""` on the park picture. It's a decorative drawing with nothing to read, so describing it would only add noise.
- Changed: `width: 100%` alone wasn't enough at 320px. The four columns still came to 362px, so I added a `max-width: 30rem` rule with tighter cells and a smaller size. Now the page is exactly 320px wide.
- Changed: the card lift went inside `no-preference` with the banner, even though it's only 4px, and the deeper shadow stayed outside it, so everyone still sees which card they're on.
- The motion I kept: the banner arrives once, in 400ms, sliding down into place. Its reason is the date: it's the one thing every visitor needs, and it moves once, then stays still.
- Changed after the Feedback checks: my first version faded the banner in from `opacity: 0`. axe checks the page the moment it loads, saw faint white text on green, and flagged contrast. A slide without the fade does the same job and is readable from the first frame.

## Dig deeper
[`prefers-reduced-motion` on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion): `no-preference` means the person hasn't asked for anything, so putting motion inside it means nobody who asked for less gets it, even on an old browser that doesn't know the feature. The other way round (motion everywhere, removed inside `reduce`) fails open.

## Open questions
I couldn't tell from the page whether the drawing of the park was meant to show where the pavilion is. If it was, `alt=""` is wrong and it needs a description. How do you decide that without asking whoever made it?
