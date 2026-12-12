---
name: unslop-ui
description: Build and review interfaces that don't look AI-generated. Use whenever you design, build or change a screen, component, dialog, email, landing page or piece of UI copy, and whenever someone says a UI looks "AI-made", "generic", "templated" or "sloppy". Covers the visual and writing tells, how to get hierarchy, spacing, type, colour, depth and motion that feel designed, the states every screen needs, and a checklist to run on screenshots before shipping.
---

# Unslop UI

People who've seen a lot of generated interfaces can spot one in about a second. Purple gradient, centred hero, three cards with an icon in a circle, a little uppercase label above a big headline, "Seamlessly supercharge your workflow." Once they've spotted it they trust the product a bit less, and that's hard to win back.

None of those choices is wrong on its own. The trouble is that they're all defaults, and a screen made entirely of defaults looks like nobody decided anything. This skill is about deciding.

## The one idea to hold on to

Generated UI drifts toward the most common answer. Ban the most common answer and you get the second most common one. Tell a model not to use Inter and it picks Space Grotesk. Take away the purple gradient and a teal one shows up. A ban list can't win that game by itself.

So start from the product, not from the list. Every choice should trace back to something real: the brand's own colours and type, its logo, the words its customers use, the patterns its website already has, and the one job this screen exists to do. The list of tells is for afterwards, to catch whatever slipped through.

There's a simple test for any screen. Show it to someone who's seen a lot of AI output. If their first thought is "AI made this", find the default you took and replace it with a decision.

## How to work

1. Look before you build. Read the design tokens, the shared components, the marketing site and the copy that already exists. Find the product's voice and the patterns it already uses. If the website has a monthly/yearly toggle, the app's billing page uses that same toggle instead of inventing a new one.
2. Start with the feature, not the shell. Decide what the screen is for and what its one primary action is before you think about layout.
3. Get hierarchy and spacing right in greyscale. Colour comes last, and only where it means something.
4. Write the real copy while you build. Placeholder text hides problems, and it tends to turn into "Unlock your potential" at the last minute.
5. Design every state, not just the happy one. The full list is further down.
6. For anything big, show a mockup before writing the code.
7. Screenshot every state and go through the checklist at the end. Check the shared components your screen uses, not just the parts you wrote. A warning box with a stripe down one side is still on your screen even if someone else built it, and that's exactly the kind of thing that slips past.
8. Pin the rules in tests where you can. A unit test that fails when a string contains an em dash, an exclamation mark or "seamless" takes five minutes to write and stops the slow drift back.

## The tells

Each of these marks a UI as generated. What to do instead comes right after.

### Surfaces and borders

- A coloured stripe down one side of a rounded box: the left-border alert, the "accent" card. This is the worst one, and the one people get angriest about, partly because the stripe bends around the corner radius and looks glued on. Tint the whole box in its tone instead. If it needs an edge, give it a full 1px border in the same tone at low opacity. A short accent only works as a square-edged marker of state, like the current item in a navigation list.
- Shadow, border and tinted background all on one card. Pick one.
- Cards inside cards, every element in its own box, everything at the same radius. Use a card to group things that belong together, and separate everything else with spacing, a change of background or a single hairline.
- One corner radius everywhere. Scale it by role: pills for badges, a small radius for inputs and buttons, more for cards, more again for dialogs. When one rounded thing sits inside another, the inner radius is the outer radius minus the padding between them. Otherwise the corners look off.
- Glows, neon on dark, frosted glass on several panels. Leave them out. Depth comes from light surfaces on a slightly darker background, and from small soft shadows on things that actually float.
- Heavy drop shadows on cards that sit flat on the page. The colour difference is enough.
- Hover lift on things that can't be clicked. Only clickable things react to the mouse, and the reaction suits the thing: a row tints, a button darkens.

### Colour

- Purple or indigo-to-blue gradients on buttons, headings and backgrounds, and gradient text. Use the brand's own colours, flat.
- Brand colour on everything at once: navigation, borders, badges, focus rings, buttons. Keep the accent for the logo, focus and the one thing that should be noticed.
- Colour as decoration. Colour should mean something, like success, information, warning or error. A badge shows up when something needs attention ("Past due", "Expired"), never to repeat what the card already says. A trial with a countdown doesn't also need a "Trial" badge.
- Grey or pastel text that fails contrast. Body text meets 4.5:1. On a tinted background grey text looks dead, so use a darker shade of the background's own hue.
- Pure black and pure white backgrounds. A slightly tinted near-white and near-black look considered. Greys can lean warm or cool to match the brand.

### Type

- Inter, Roboto or the system font because nobody chose anything else. Pick faces on purpose and keep the set small: one for the interface, maybe one for display moments, maybe a mono for machine values.
- A tiny uppercase label (an "eyebrow") above a big centred headline, especially mono over serif. That pairing is the signature of generated landing pages. If a heading needs context, put the context in the heading or in the line under it.
- Serif on every headline, or mono everywhere for a "technical" feel. A display serif is for the title of a moment: sign-in, an empty state, a welcome. It never goes in tables, buttons or form labels. Mono is for values a machine produced (IDs, timestamps, error codes), and it goes in secondary text.
- Title Case On Buttons And Headings. Use sentence case everywhere. Product and plan names keep their capitals.
- Everything at the same middling weight, or bold body text. Body stays regular, and weight does the work of hierarchy.
- All-caps paragraphs or widely tracked body text. If uppercase shows up at all, it's one or two words.
- The stock type scale (12, 14, 16, 18, 24, 30, 36, 48 and up) applied top to bottom. Choose sizes for the screen in front of you.

### Layout

- Everything centred. Left-align text. Centre only a single short line that stands on its own.
- A grid of identical cards with identical padding. Vary size and spacing by importance. Two plans side by side are fine because they're equal choices. Four feature cards with an icon each are filler.
- A grid of labels and values ("Plan: Pro", "Price: $29", "Renews: Monthly"). Fold them into sentences: "Pro, $29 a month", "3 of 10 sites connected".
- The same gap everywhere. Keep spacing tight inside a group and generous between groups, so the spacing alone shows what belongs together.
- Everything visible at once. Show detail when it's needed, and hide controls that don't apply right now.

### Components

- Several buttons that all look primary. One primary action per screen or dialog. Everything else is secondary, or a quiet text button.
- An icon in a coloured circle above every heading or card. Use an icon where it carries meaning, and drop the circle. A list of what's included gets a plain check.
- Emoji, sparkles, rockets, party poppers. Never. One icon set, one stroke weight.
- "Get started →" on every link. Use a verb that names the thing: "Connect your first site".
- A dialog for everything. Dialogs are for confirming something, and for a moment that deserves the whole screen. Everything else happens inline.
- A heading followed by a sentence that says the same thing. Cut one of them.
- Stock spinners, toasts and modals that nobody touched. Style the few primitives that appear everywhere. Loading states are skeletons shaped like whatever is coming.
- Edit and delete buttons that only appear on hover. Keep them visible, or put them in a labelled menu.
- Focus outlines removed. Every control gets a visible focus ring in the brand's accent.

### Motion

- Decorative motion: confetti, twinkling stars, sparkle bursts, pulsing glows. Motion happens when the state changes (something arrived, saved or got confirmed) and at no other time.
- Every element fading up on scroll, staggered row by row. Content that isn't changing stays still. A list appears as one piece.
- Loops. A loop is allowed only while the app is really waiting on something, and it stops the moment the wait ends.
- Slow, bouncy or linear easing on everyday actions. Routine changes take 100 to 150ms and bigger ones 200 to 300ms. A one-off moment, like a payment going through, can take up to about 700ms. Ease out.
- `transition-all`, and animating width or height. Animate transform and opacity.
- Ignoring reduced motion. With `prefers-reduced-motion` on, every animation should land on its final frame straight away. A near-zero duration plus `animation-fill-mode: both` does it.

### Words

- Greetings: "Welcome aboard!", "Welcome to the platform", "Welcome back!". Say what changed: "You're on Pro."
- Buzzwords: seamless, robust, unlock, empower, leverage, supercharge, elevate, effortless, powerful, next-level, game-changing. Use a concrete verb or a number.
- Vague promises like "Boost your workflow". Name the outcome: "Every form on your site goes straight to your CRM."
- "Something went wrong." Say what failed and what to do now. When money or data is involved, say what's safe: "If you just paid, you don't need to pay again. This can take a minute."
- Hedging ("may help you"). Say it plainly or cut it.
- Round invented numbers ("10,000+ teams") and placeholder names (John Doe, Acme). Real figures, or nothing.
- Em dashes all over, and middle dots used as separators. Use a comma, a full stop or brackets.
- Exclamation marks. None.
- Chat-model writing habits: lists of three for rhythm, "not just X, it's Y", sentences that trail off into an "-ing" clause to sound deep ("…, ensuring your data stays safe"), "Let's dive in", "At its core", and the vocabulary (delve, crucial, pivotal, landscape, testament, showcase, foster, enhance). Write the plain sentence.
- Internal names where people's words belong: database keys, enum values, field IDs, patterns like `interest_*`. Lead with the labels people actually see. If the internal name matters, it goes small and muted underneath.

## How good UI gets built

Avoiding the tells keeps a screen from looking generated. It doesn't make it good. This part does.

### Hierarchy

- Not everything on a screen matters equally. Before styling anything, decide what's primary, what's secondary and what's barely there.
- Size isn't the only lever. Weight and colour do a lot, and a medium-weight name above smaller, lighter text often beats a big heading.
- Make something stand out by quietening what's around it, rather than making it louder.
- Labels are a last resort. "3 of 10 sites connected" needs no "Sites:" in front. When a label really is needed, make it quieter than the value.
- Visual hierarchy isn't document hierarchy. A section title can be an `h2` in the markup and still be small on screen, because the content under it is what people came for.
- Balance weight against contrast. A heavy icon next to text gets a softer colour, or it shouts.
- A destructive action isn't automatically a big red button. On the page it's secondary, and it turns red in the confirmation.

### Spacing and layout

- Start with too much white space and take some away. Starting tight and adding space never quite works.
- Use a spacing scale with steps at least 25% apart and pick from it. No one-off values.
- You don't have to fill the screen. A settings form in a readable column beats one stretched edge to edge.
- Grids are overrated. Give sidebars and fixed components a fixed width and let the main content flex.
- Don't scale everything by the same ratio across breakpoints. Big headings should shrink faster than body text on small screens.
- Avoid ambiguous spacing. A label sits closer to its own input than to the one above it, and a heading sits closer to its section than to the one before.

### Type

- Hand-pick a type scale. A handful of sizes is plenty.
- Keep lines of text between 45 and 75 characters.
- When sizes mix on one line, like a big price next to "a month", align them on the baseline, not the centre.
- Line height goes with size: generous for small or long text, close to 1 for big headings.
- Not every link needs a colour. Inside a paragraph a link can just be a little heavier.
- Left-align text and right-align numbers in tables. Never centre more than two lines.
- Tighten letter spacing on big headings. Loosen it slightly on the rare uppercase word.

### Colour

- Think in hue, saturation and lightness rather than hex. It makes building shades much easier.
- You need more colours than you think: eight to ten greys, five to ten shades of the main colour, and a range for each status colour.
- Define the shades up front and only pick from them.
- Very light and very dark shades lose their colour, so push the saturation up at both ends.
- Greys can carry a little of the brand's warmth or coolness.
- If white text on a colour fails contrast, flip it: dark text in that colour on a light tint of it.
- Never rely on colour alone. Every status also gets a word or an icon.

### Depth

- Light comes from above, so the top edge is slightly lighter and the shadow falls underneath.
- Shadows show elevation. A button barely lifts, and a dialog floats well above the page.
- Good shadows have two layers, a tight darker one and a wide soft one.
- Flat designs can have depth too, because lighter reads as closer.
- Overlapping elements creates layers without any extra decoration.

### Images

- Use good photos or none.
- Text over an image needs steady contrast, from an overlay, a darker or flatter image, or a colour wash.
- Everything has a size it was drawn for. Don't blow up a small icon; redraw it.
- Plan for whatever people upload: fixed frames, cropping to cover, and a faint inner edge so pale images don't melt into the page.

### Finishing touches, carefully

The old tricks for adding a dash of flair were good advice once: an accent stripe along an alert, a colour bar across the top of a card, gradients and patterns in the background, icons in circles. Generated UIs use them everywhere now, and that turned them into tells. These still hold up:

- Custom checkboxes and radio buttons in the brand colour, and a plain check instead of a bullet in a feature list.
- A different background colour to set a panel apart, as long as it's flat.
- Empty states designed with care. They're often a new user's first screen, so say what the screen is for and the one thing to do next, and hide filters and tabs that have nothing to act on.
- Fewer borders. Try spacing, a background change or a shadow first.
- Breaking the usual component shape. A select can become a segmented control, a radio group can become selectable cards, and a table cell can hold two lines.

## Behaviour people trust

These come from watching real people use real screens.

- Never move, hide or re-sort something because the user acted on it. If someone resolves an item and it jumps to a different list, they lose it and feel lost. Change its status where it is, keep the order stable, confirm the change visibly and offer undo.
- Carry context through every jump. Someone opens a failed record, fixes the setting that broke it and retries, and they should end up back on that same record.
- Don't ask people to type something the app could look up. Prefill it.
- After anything happens, say what happened and give one next step. Pick the step from where the user is: "Connect your first site" for someone with none, "See your leads" for someone who's already set up.
- Design every state: empty, loading, slow, error, trouble (a failed payment, an expired account), success, read-only for people without permission, phone width, keyboard only and reduced motion. The slow state is the one everyone forgets. Something that usually takes a few seconds will sometimes take a minute, and the screen should say so instead of spinning forever.
- When money is involved, over-communicate what's safe. Tell people when they don't need to pay again, how they can cancel, and what happens if a charge fails.
- Copy the product's own patterns. If the pricing page lists features, the in-app plan card uses the same words. If the site has its own toggle, the app uses it too.

## Build from the brand

Before reaching for anything generic, write down the product's own vocabulary and use it:

- Its colours, including the neutrals and whether they lean warm or cool.
- Its type, and which face is for what.
- Its logo, and whether its shapes can carry motion. A mark made of three dots can show "waiting" by letting the dots bob in a row, then show "done" by settling them into the logo. Only this product could have that motion, and it beats confetti every time.
- Its corner radii and how they scale.
- Its focus ring.
- Its voice, meaning how the people who run it write to customers in emails and on the site.

## Worked example: the moment after payment

Here's what the generated version tends to look like. A centred dialog. A small uppercase "PAYMENT CONFIRMED" pill, with a serif "Welcome aboard!" under it. A dark band with twinkling stars, a gold glow and a burst of sparkles. Every line fading in one after another. A grid saying "Plan: Pro / Price: $29 / Billing: Monthly", a "Pro" badge, and two equally loud buttons, "Manage Billing" and "Get Started →".

The rewrite starts before the payment is confirmed. While it confirms, the logo's shapes wait in a row and move gently, next to a line that says "Confirming your payment. This usually takes a few seconds." If it takes longer, the line changes to say so, and to say there's no need to pay again. When the payment goes through, the shapes settle into the logo once, and the dialog reads, left-aligned:

> You're on Pro.
>
> Thanks for subscribing. Your receipt is on its way by email.
>
> $29 a month, renewing automatically. You can cancel any time from Manage billing.
>
> What Pro includes (then the plan's features with a plain check each, in the same words as the pricing page)
>
Below that sit two buttons, a quiet "Close" and a primary "Connect your first site". That's the only primary button, and it's chosen from where the account stands. Once the dialog is closed it never comes back on reload. With reduced motion on, the logo simply appears whole.

## Quick searches for mechanical tells

Run these over the frontend and read every hit. Not every hit is wrong (a spinner while something loads is fine), but each one deserves a look.

```sh
# Stripes down one side of a box
rg -n "border-l-[0-9]|border-l-\[|border-s-[0-9]|border-left:|border-inline-start"
# Gradients, glows and glass
rg -n "gradient|backdrop-blur|shadow-\[0_0_|drop-shadow-\[0_0"
# Loops and blanket transitions
rg -n "animate-(pulse|ping|bounce|spin)|infinite|transition-all"
# Uppercase tracked labels (eyebrows)
rg -n "uppercase" | rg "tracking"
# Em dashes and middle dots in copy
rg -n "—| · "
# Buzzwords and greetings
rg -niw "seamless(ly)?|unlock|empower|leverage|supercharge|elevate|effortless|robust|delve|aboard"
# Exclamation marks at the end of strings
rg -n "[\"'\`][^\"'\`]*![\"'\`]"
```

Title Case buttons and centred paragraphs don't show up in a search. Look for those on the screenshots.

## Before you ship

Go through screenshots of every state and ask:

- Is there exactly one primary action, with everything else stepping back?
- Is any centred text longer than one line?
- Is there a stripe down the side of a box, a glow, a gradient, an eyebrow label, an icon in a circle or an emoji anywhere, shared components included?
- Does every badge report a problem?
- Does anything move when nothing changed, or keep looping after the wait is over?
- Is every button and heading in sentence case?
- Read every string out loud. Would a person say it to a customer? Is there an em dash, a middle dot, an exclamation mark, a greeting or a buzzword?
- Is an internal key, ID or pattern the main label on anything a non-developer reads?
- Does it hold up at phone width, with only a keyboard, and with reduced motion on?
- Would someone who's seen a lot of AI output think "AI made this"? If you're not sure, they probably would.
