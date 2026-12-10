# Website redesign: review and plan

Reviewed on 10 December 2026 by Claude in the project thread, from the code on this branch and from screenshots of the page at laptop size (1280 by 800) and phone size (390 by 844).

## The short version

The redesign failed because it shows pictures nobody can read and says nothing about who you are. The fix is a first screen made of words: your name, what you do, one sentence, three results, one button. Three versions of that first screen are below. **The only thing needed from you now is to pick one.** Everything else in this file already has an answer, which you can overrule.

The live site is unchanged. Nothing on this branch reaches the live site until you say so.

## What went wrong

1. **The first screen shows three cut pieces of figures.** The top of a bar chart with no rank on it, the title block of a paper, and two blue boxes of small text. A visitor cannot tell what any of them is in five seconds. The captions sit in grey bars under each piece, in small type, so they do not rescue it.
2. **The first screen never says who you are.** "AI engineer, Hyderabad" is gone. IIT Roorkee, Fractal and Mirian AI are not named until a visitor scrolls. The old site said this in its first line.
3. **The page feels like a form.** Cold blue-grey background, thin boxes around everything, square corners, grey bars. Nothing on it is warm and nothing on it is yours.
4. **Too much of the good content was cut.** The text went from about 1,750 words to about 475. The five lessons from the work, your route, your education and the detail in the two stories all went. Those were the parts that showed how you think.
5. **Below the first screen the layout is weak.** Small text in two columns with large empty gaps, then one very large architecture figure, then flat sections.
6. **The method was wrong, and part of that is on the brief.** The brief for this build asked for three real images on the first screen, a light page with one typeface, and a cut to about 450 words. It also chose a full rebuild when the audit itself recommended a polish. Then the page was built from a written brief with no picture approved first. Hallmark counts known giveaways of machine-made pages. It does not judge whether a page looks good or is clear. Its count went from 88 to 0 and the page got worse. The build's own final check failed three times and the build went on.

## What the research says

- **Visitors decide in about ten seconds.** Most leave a page within 10 to 20 seconds, and the page has to make its worth plain in that time. Source: [Nielsen Norman Group](https://www.nngroup.com/articles/how-long-do-users-stay-on-web-pages/).
- **A portfolio is a small bonus, and a bad one hurts.** In a survey of more than 60 hiring managers, most would look at a portfolio site, few weigh it heavily, and a site that looks poor or breaks on a phone counts against the candidate. Source: [survey on dev.to](https://dev.to/profydev/this-survey-among-60-hiring-managers-reveals-don-t-waste-your-time-on-a-react-portfolio-website-17ge).
- **What makes a page look machine-made.** Generic copy, three equal cards, stock drawings, no concrete detail, no visible person. What fixes it: one specific claim, real work, a colour scheme and typeface chosen on purpose, and one place where the layout breaks its own symmetry. Source: [21st.dev](https://21st.dev/blog/website-not-look-ai-generated).
- **Why machine-made pages look alike.** A model gives the most common answer. A page stands out through its own judgment and visible care. Source: [Creative Bloq](https://www.creativebloq.com/ai/everything-looks-the-same-now-what).

What this means for the site: the first screen has to be readable at a glance, it has to work on a phone, and it has to look chosen. A cropped chart fails the first test. Plain words pass it.

## Pick a first screen

All three use the same words. Only the look differs. Each was rendered and checked at laptop and phone size. On the phone all three show the headline, the button and all three results without scrolling.

### 1. White and sharp

![Mockup 1 at laptop size](mockups/shots/first-screen-1-desktop.png)

White page, one heavy typeface (Schibsted Grotesk), green only on the button. The cleanest of the three and the fastest to read. Its weakness: it is close to a common template look.

### 2. Warm, with a green panel

![Mockup 2 at laptop size](mockups/shots/first-screen-2-desktop.png)

Warm off-white on the left, a solid deep green panel on the right that holds the three results. Headline in a serif typeface (Newsreader), everything else in a plain one (IBM Plex Sans). The tomato from Pommy sits in the corner with the time in Hyderabad. Its weakness: off-white with a serif headline is a common look on its own. The green panel is what makes it yours, so the panel has to stay bold.

### 3. The old night look, cleaned

![Mockup 3 at laptop size](mockups/shots/first-screen-3-desktop.png)

The colours and headline typeface of the live site (dark brown, cream text, mint button, Bricolage Grotesque), without its labels, number tiles and drawing. Its weakness: this is the colour scheme you said looks machine-made, and the three results in three equal columns add to that.

### All three on a phone

![The three mockups at phone size](mockups/shots/phones-side-by-side.png)

**Recommendation: number 2.** It is the only one with a shape of its own, it is warm where the failed build was cold, and the three results get a block that the eye goes to first.

To open them yourself, pull this branch and open `mockups/first-screen-1.html`, `mockups/first-screen-2.html` and `mockups/first-screen-3.html` in a browser.

Your pick:

## Answers to the seven questions

Each answer below stands unless you write a different one under it.

### 1. Should the three proofs on the first screen be words or images?

**Words.** A result written as a sentence is read in one second. A cropped figure is not read at all. Images move to their own sections further down, shown whole and large enough to read.

Your answer:

### 2. What should the page feel like?

**Decided by the first screen you pick above.** Whichever you pick, the cold blue-grey page and the thin boxes go.

Your answer:

### 3. Which typeface?

**Decided by the first screen you pick above.** Neither Inter nor a monospace typeface for labels comes back.

Your answer:

### 4. Does a picture of the Mirian system appear?

**No picture.** The image of the last two steps shows two boxes of small text and proves nothing to a visitor. The Mirian entry is told in words: what the system does, that you were the only engineer on it, and that it went live with its first client within eight weeks. Nothing about how it works inside goes on the site. The full diagram stays off every public branch.

Your answer:

### 5. Do the four extra dry lines go?

**Yes, they go.** Your rule is dry humour in three places at most, and the three chosen lines stay. The page gets its character back from the lessons, the stories and the tomato, not from more jokes.

Your answer:

### 6. Was too much cut?

**Yes.** The rebuild starts from the text of the live site, not from the cut version. These come back:

- The line that says who you are: AI engineer, Hyderabad.
- Your route in one short block: IIT Roorkee, Plaksha, Fractal, Mirian AI, with years.
- The five lessons from the work ("What the work taught me"). This is the best writing on the old site.
- What was yours on PiEvolve and what was joint, and the award, in two or three sentences.
- The two stories at their fuller length.
- One short paragraph each for the other work at Fractal and for weekends.

These stay out: the number tiles, the run log, the Mirian technology list and permission switches, and the extra questions beyond the three kept.

The target is about 900 to 1,000 words. The live site has about 1,750 and the failed build has about 475.

Your answer:

### 7. What is the worst thing about the current build?

This one is yours. If you write nothing, the plan goes ahead on the six points under "What went wrong".

Your answer:

## The plan

Each step ends with you looking at screenshots and saying yes or no. Nothing moves to the next step without a yes.

1. **You pick a first screen.** One decision, above.
2. **The first screen is built for real, and only the first screen.** On this branch, as the top of `index.html`, with the real links. You get one laptop screenshot and one phone screenshot.
3. **The sections are built one at a time, in this order:** research (PiEvolve and PiML), what the work taught me, production (Mirian AI), stories, side projects, route and weekends, contact. Each section starts from the text of the live site. You get the two screenshots after each one.
4. **Checks before anything goes live.** Every link opened and seen working. The page at 390 wide with no sideways scroll and body text of at least 16 px. The MLE-Bench wording rechecked against the public leaderboard. Hallmark run once at the end as a spelling-check for giveaways, not as the designer.
5. **The live site changes only when you say so.** Until then `main` is not touched.

## Rules for the build

These replace the earlier brief where they differ.

- No image on the first screen.
- An image appears only if a visitor can read it at the size shown. Figures are shown whole, never cropped, each with one line that says what to look at.
- The first screen names you, your field, your city and where you have worked.
- No middle dots, no spaced capital labels, no pill labels, no number tiles, no boxes around text.
- A look is approved from a picture before it is built. A passing lint score is not approval.
- PiEvolve is "ranked first when we submitted it". The page never says or implies it is first today, and never says you led it.
- Nothing from Mirian beyond the company name, what the system is for, your role and the eight weeks.

## Open checks

- **Email address.** The page uses `sankarkirubananth@gmail.com`. Confirm this is the address you want on the site.
- **Pommy link.** The page links to `github.com/kirubanath/Pommy-public`. This link has not been seen working from here. Open it once and confirm it is public.
- **Result wording.** "Three years of AI research at Fractal", "Co-author" on PiML and "in January 2026" for the PiEvolve submission are on the mockups. Correct any that are not exact.
- **The local branch `redesign-hallmark`** on your computer holds the full Mirian diagram in one commit. It stays unpushed.

## What is on this branch

- `index.html` is still the failed build. It stays until step 2 replaces its first screen.
- `mockups/` holds the three first screens, their screenshots and their fonts. It is deleted before anything goes to `main`.
- `img/mirian-first-screen.png` shows only the last two steps of the system. It is removed with the rebuild, since no Mirian picture is used.
