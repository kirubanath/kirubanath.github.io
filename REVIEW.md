# Redesign review: questions for the owner

This file is on the branch `redesign-review`. The owner writes the answers in this file. Each question has a line that starts with "Your answer:". Write there. Remove this file before the branch goes into `main`.

## Where things stand

- The live site did not change. It comes from `main`. A branch does not publish.
- This branch holds the first redesign. The owner looked at it and said that it looks ugly and that it is not clear.
- The build stopped. No agent runs.
- The next step is not a repair of this version. The next step is two or three quick mockups of the first screen. The owner picks one by eye. Then the page gets its rebuild.

## What I think went wrong

1. The first screen shows three cut pieces of figures. They are the top of a bar chart with no title, the title block of a paper, and two text boxes from a diagram. A reader cannot tell what each piece is.
2. The cause is two rules together: each proof is a real image, and all three fit on one screen. These figures need a large size. At a small size they become noise.
3. The look is cold. The background is blue-grey. The captions sit in grey boxes. The warm feel of the old site is gone.
4. The redesign removed too much character at the same time as it removed the clutter.

## Questions

Reply to each one, or write "all as recommended" here.

Your answer for all:

### 1. Are the first-screen proofs words first?

- A. Yes. Each proof is one strong line of text on the first screen. Each real figure is large in its own section below, where a reader can read it.
- B. No. The first screen keeps three images. Each image is complete and has a label. Each image is then small.
- C. Mock up A and B, and the owner picks by eye.

Recommendation: C. If you do not want a comparison, A.

Your answer:

### 2. Which feel do you want?

- A. A white page, dark text, and the deep green only on the Email me button and the links. It reads as a very good resume.
- B. Warm off-white paper with more green. It is near the warmth of the old site, but calm.
- C. A site that you like. Write its address and the mockups follow its feel.

Recommendation: mock up A and B. A is my first choice for a reader who looks for five seconds.

Your answer:

### 3. Which typeface?

- A. Keep the serif (Newsreader).
- B. A clean sans serif. It is not Inter and not Bricolage Grotesque.
- C. One mockup of each, and the owner picks by eye.

Recommendation: C.

Your answer:

### 4. How much of the Mirian diagram is public?

The diagram from the work sample has five steps. The live site states only the last step. The other steps say that the system scores and groups customers. They say that each group has a playbook. They say that the system can place AI voice calls, and that it reads replies and sorts them.

- A. All five steps. The full diagram is large in the production section.
- B. Only the two last steps (reads replies, decides the next step).
- C. No diagram. Words only, as the live site says today.

Recommendation: A only if Mirian has no objection to these details in public. If you are not sure, C.

Your answer:

### 5. Do the extra dry lines go?

Your rule is dry humour in three places at most. The redesign has three chosen places. They are "Sometimes I am the system.", "The alternative is a séance." and "I asked the agents. They are still running." Four more lines from the old site are still on the page. They are "They are not allowed to click Apply". They are also the answer about the GitHub username, the console message, and the small tomato lines such as "Yes, I checked twice."

- A. Remove the four extra lines.
- B. Keep them.

Recommendation: A, because it is your rule. I do this if the answer is empty.

Your answer:

### 6. Was too much cut?

The text below the first screen went from about 1,600 words to about 475. The redesign cut 70 items. Examples are the five field notes, the PiEvolve method and award, and the PiML method. More examples are the Mirian stack, the details of the two stories, and three questions. The full list is in `docs_site_redesign/cut-list.md` on your computer.

- A. Keep the short version.
- B. Bring some items back. Name them below.

Recommendation: A for now. Pick the look first. Then read the text in the new look.

Your answer:

### 7. What was the worst thing? (optional)

Write a few words on what looked most wrong to you. Write the name of a site that you like, if you have one.

Your answer:

## Faults that I know about in this version

- The PiEvolve image on the first screen is the top of a bar chart. It does not show a rank.
- A large tomato icon sits alone at the right edge next to the Research heading.
- On a phone, the edges of the Mirian boxes are cut and the PiML author line is about 9 px.
- The report and the stamp in `index.html` state a wrong count of kept links (10 of 26, and 11 of 26 is right).
- The independent check of the last phase gave FAIL three times. This version did not pass.

## Things to know about this branch

- This branch is one commit on top of `main`. The local branch `redesign-hallmark` has the same files in three commits. It stays on your computer.
- I did not push the three commits, because one of them holds the full Mirian diagram. This repository is public. Question 4 decides if that diagram is public.
- The image `img/mirian-first-screen.png` on this branch shows the two last steps of the diagram. It is public from the moment of the push. Tell me if it must go, and I remove the branch.
- The Hallmark result of this version: Floor failures went from 88 to 0. That result says nothing about the look.
