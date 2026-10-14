# ISL301 Week 6 Summary: Designing Inclusive and Accessible Products

Class of Wednesday, October 14, 2026. This recap complements the Week 6 slides and what was said in class. It is not a replacement for either. Use it to check your understanding, to finish Lab 4, and to study for Test 1 on October 21. Test 1 covers weeks 1 to 6, so this week is on it.

## The one question this course keeps asking

**Who does this system work for, and who does it exclude or harm?**

This week was about accessibility: can people actually use what we build, whatever their abilities? We looked at who gets stuck, what the law says, and how to build accessibility in from the start instead of fixing it after someone complains.

## What we covered

1. Usability, accessibility and inclusive design: where they overlap
2. Edge case, or normal? Two ways of thinking about disability
3. Designing for variability: four situations, not one average user
4. Built for one group, used by many: captions, contrast, keyboard navigation, responsive layouts
5. The law in Canada, briefly, and three products that were fixed only after a complaint
6. Building it in: the right HTML element, six habits in the code, and how to test
7. Artificial intelligence: who was the data built around?
8. This week's story: "AI for All", Canada's national artificial intelligence strategy
9. After the break: a review for Test 1, and Lab 4, redesigning a login

## Ground rules

Unchanged from week 1 and in force all term: speak from your own experience, and nobody speaks for a whole group.

## It annoyed you. It stopped someone else.

We started with a question: what website or app annoyed you this week? My example was YouTube, which keeps forgetting where I stopped in a long video, so I end up rewatching minutes of it.

The usual answers, and what each one does to two different people:

| What went wrong | What it cost you | Who it stops completely |
|---|---|---|
| Could not find it | Five minutes of clicking | A screen reader user on a page with no headings to jump between hears every line, top to bottom |
| Tiny text, low contrast | You squinted | A person with low vision cannot read it at all |
| A confusing form | You started over | A person reading in their third language gives up |
| A video with no captions | You turned the sound up | A Deaf viewer gets nothing from it |
| The code expired | You asked for another one | A person typing slowly with one hand never finishes in time |
| A tiny button | You tapped twice | A person with a tremor cannot hit it |

My YouTube example is the same. For me it costs a few minutes of rewatching. For someone with a tremor in their hand, dragging the video back to the exact minute is very hard, and with a screen reader it is slow.

**Most of what annoys you is something that stops someone else. Usability and accessibility overlap.**

## Key definitions

**Usability.** Can people use the product to reach their goal, easily and without frustration? The international standard (ISO 9241-11) defines it as effectiveness, efficiency and satisfaction for specified users, goals and contexts.

**Accessibility.** Can people use it at all, whatever their abilities, and with whatever assistive technology they rely on, such as a screen reader?

**The overlap.** Clear labels, a consistent layout, plain words and useful error messages help both.

**Inclusive design.** A way of designing that stops treating disability as the exception. People's abilities vary all the time, so the variation is designed for from the start.

Usability asks whether it is easy. Accessibility asks whether it is possible. Inclusive design asks who we assumed.

## Edge case, or normal?

| The traditional view | The inclusive design view |
|---|---|
| People with disabilities are "edge cases" who need "special accommodations" | Variation in human ability is the norm, not the exception |
| Accessibility is added at the end, if there is time | Accessibility is part of the design process from the first sketch |
| Disability is a departure from "normal" | Diverse needs are ordinary requirements |
| The goal is the legal minimum | The goal is a product that works, not the minimum |
| A separate "accessible version" for the few, usually out of date | One flexible product that works for everyone |

27 percent of Canadians aged 15 and over have a disability (Statistics Canada, 2022). That is one person in four. Nobody would call a quarter of their customers an edge case.

## Four situations, not one average user

In week 1 the persona spectrum (principle five) had three situations. This week we added a fourth:

1. **Permanent:** blind from birth, born with one arm, Deaf, uses a wheelchair.
2. **Temporary:** a broken wrist in a cast for six weeks, recovering from eye surgery, an ear infection.
3. **Situational:** holding a baby on a loud, crowded train; bright sunlight on the screen. Their abilities are fine; their situation is not.
4. **Progressive:** getting older, as vision, hearing and grip slowly change; arthritis that develops over years.

The disability rate rises with age: 20 percent of people aged 15 to 24, and 40 percent of people aged 65 and over. **Accessibility is not for someone else. At some point it will be about almost everybody, including you.**

## Built for one group, used by many

- **Captions:** built for Deaf and hard-of-hearing viewers. Also used on a noisy bus, in a quiet room, by people learning English, and by people who simply read better than they listen.
- **Colour contrast:** built for people with low vision. Also used by anyone reading a phone in bright sunlight, or on a cheap or dim screen.
- **Keyboard navigation:** built for people who cannot use a mouse. Also used by power users and developers, who move faster without one.
- **Responsive layouts:** built so a page still works when it is zoomed in. Also used by everyone on a phone, a tablet, or any screen that is not the designer's.

This is **solve for one, extend to many** (principle six). You build it for one group, and you end up using it yourself.

## In Canada, it is the law

We covered the two acts in week 2. What matters now is which ones you will build under.

- **Federal: the Accessible Canada Act, 2019.** Covers banks, telecommunications companies, airlines and the federal government. Its goal is a barrier-free Canada by 2040. New rules published in December 2025 cover websites, mobile apps and digital documents: federal bodies must comply from December 5, 2027, and larger federally regulated companies, such as banks, from December 5, 2028. You graduate into these deadlines.
- **Ontario: the Accessibility for Ontarians with Disabilities Act, 2005.** Covers the public sector and organizations with 50 or more employees. Their websites have had to meet the Web Content Accessibility Guidelines 2.0, Level AA, since January 1, 2021. Seneca is covered.
- **Other provinces.** Manitoba (2013), Nova Scotia (2017), British Columbia (2021), Newfoundland and Labrador (2021), Saskatchewan (2023) and New Brunswick (2024) have their own acts, and Quebec has had a disability rights law since 1978. What each one requires of businesses varies.

The requirement is there, so build it in from the start.

## Fixed after the complaint

What happens when accessibility is not built in:

- **Federal websites.** Donna Jodhan, who is blind, could not apply for federal government jobs online. The government argued she could phone, mail a form, or go in person. The Federal Court ruled for her in 2010, and the Federal Court of Appeal upheld it in 2012: a separate route is not equal access. The government had fifteen months to fix its websites.
- **Domino's Pizza.** A blind man could not order a pizza on the website or the app with his screen reader. He sued in 2016. Domino's fought it as far as the United States Supreme Court, which declined to hear the case in 2019, and settled in 2022, six years later.
- **Netflix.** Most of its streaming shows had no captions. The National Association of the Deaf sued in 2011. Under a 2012 court agreement, Netflix captioned its whole streaming library in the United States by 2014, and paid $755,000 in legal fees.

**Each one was fixed by a court, years later. Built in at the start, each fix was a design decision that would have cost very little.**

## Building it in: start with the right element

**Semantic HyperText Markup Language (HTML)** means using the element that says what the thing is: a button is a button element, a heading is a heading element. The browser then gives you keyboard support and a name for screen readers, for free.

Looks fine, does not work:

```html
<div class="btn" onclick="signIn()">Sign in</div>
<input placeholder="Email">
<img src="chart.png">
```

Looks the same, works:

```html
<button type="submit">Sign in</button>
<label for="email">Email address</label>
<input id="email" type="email" autocomplete="email">
<img src="chart.png" alt="Sign-ups doubled from May to June">
```

- **A div is not a button.** A mouse can click it, but the keyboard cannot reach it, and a screen reader does not say it is a button.
- **A placeholder is not a label.** It disappears as soon as you start typing, so the person forgets what the field was for.
- **An image needs its purpose.** With no description, a screen reader may read out the file name, or skip it.

None of the right-hand version is extra work. You just picked the right element.

## Six habits in the code

1. **Headings, in order.** One main heading, then sections under it, in order. Screen reader users jump from heading to heading, the way you skim.
2. **Labels that mean something.** "Email address", not "Field 1". A button says what it does: "Submit application", not "Click here".
3. **Alt text with a purpose.** Say what the image is for on this page, not every detail in it. A decorative image gets an empty description, so it is skipped.
4. **Visible focus.** When you press Tab, you can always see where you are. Never remove the focus outline without a better one.
5. **Logical tab order.** Tab moves in the order you read: top to bottom, left to right. Fix the page, not the tab order.
6. **Special attributes last.** Accessible Rich Internet Applications (ARIA) attributes add information for assistive technology, such as a name or a role, where HTML has no element for the job. If an HTML element already does the job, use the element.

None of these is extra work if you do it while you build. All of them are extra work afterwards.

## Test it the way people use it

Last week we saw that the best automated checker found only 41 percent of the barriers on a test page. Here is how to find the rest:

1. **Keyboard only.** Put the mouse away: Tab, Shift and Tab, Enter, Space, the arrow keys, Escape. Can you finish the task, and can you see where you are?
2. **A screen reader.** Every computer and phone you own already has one: Narrator on Windows (Control, Windows and Enter), VoiceOver on a Mac (Command and F5) and on iPhone, TalkBack on Android, and NonVisual Desktop Access (NVDA), free for Windows. Does every field and button have a name?
3. **Zoom.** 200 percent, then 400 percent. Does the page still fit, or do you have to scroll sideways? Is anything cut off?
4. **People.** People who use these tools every day, tested early, and paid for their time. It is the only test that tells you the product is usable.

**A checker helps. It cannot tell you whether a person can actually finish the task.**

## Artificial intelligence: who was the data built around?

A question from class: a voice assistant works very well for the team that built it. Who might it fail, and why?

- **Speech recognition.** In 2020, Stanford researchers tested the speech recognition from Amazon, Apple, Google, IBM and Microsoft. The average word error rate was 35 percent for Black speakers and 19 percent for white speakers: about one word in three wrong, against one in five. The gap held even when both groups said the same phrases.
- **Speech that sounds different.** Recognizers are trained mostly on people without speech disabilities, so they fail many people with Parkinson's disease, amyotrophic lateral sclerosis (ALS) or cerebral palsy. The good side: the Speech Accessibility Project at the University of Illinois, funded by Amazon, Apple, Google, Meta and Microsoft, collects their voices. A model trained on Parkinson's speech was 30 percent more accurate than one that had never heard it. Artificial intelligence can help accessibility a lot, when the right people are in the data.
- **Faces, hiring, fraud.** You have seen two already: face classifiers that fail darker-skinned women (week 2) and a hiring tool trained on men's resumes (week 3). One more: a bank's fraud system learns what a normal customer looks like from past customers. A newcomer who sends money home to family every month does not look like those customers, so the system can flag them as suspicious and block their card, even though they did nothing wrong.

**If it works for the people who built it and fails everyone else, that is not just an artificial intelligence problem. It is a design failure.**

## This week's story: "AI for All"

Four things have happened in the last year:

1. **December 3, 2025.** Accessibility Standards Canada published the world's first national standard on accessible and equitable artificial intelligence. Most of the committee that wrote it were people with disabilities. Following it is voluntary.
2. **June 4, 2026.** The federal government announced its national artificial intelligence strategy, "AI for All", with commitments on equity and accessibility.
3. **June 8, 2026.** The Canadian Human Rights Commission and the Accessibility Commissioner responded: accessibility "must be built in by design, not added as an afterthought."
4. **September 30, 2026.** A human rights lawyer, writing in Policy Options, argued that before government artificial intelligence reaches the public, departments should show they tested it with people with disabilities.

A question from class: what would you need to see before you believed "AI for All"? The same kind of answer as last week's audit:

- **Before launch:** tested with people with disabilities, and with the other groups it is most likely to fail; results broken down by group, not one average; the vendor says, in writing, who it works less well for; someone outside the team can check it.
- **After launch:** a route that does not use artificial intelligence and works just as well; a way to challenge a decision and reach a person; problems and fixes made public; tested again after every fix.

**A promise is an intention. Evidence is testing with the people it might fail.**

## Key takeaways

1. Usability and accessibility overlap: most of what annoys you is something that stops someone else.
2. Inclusive design treats variation in ability as normal. There is no average user.
3. Four situations: permanent, temporary, situational, progressive. Sooner or later, that includes you.
4. In Canada it is the law, and fixing it after a complaint takes years. Build it in from the start.
5. Semantic HTML first, then test with a keyboard, a screen reader, zoom and real people.
6. If artificial intelligence works only for the people it was built around, that is a design failure.

If you remember one thing: good technologists notice who a design leaves out, and fix it before the user has to fight the product.

## The eight principles

No new principle this week, but two did most of the work: the persona spectrum (principle five) gained a fourth situation, and solve for one, extend to many (principle six) is the reason captions, contrast and keyboard support help everyone. Cite them by name; the number is a shorthand, not a substitute.

1. **Technology is not neutral.** Check the five choice points: problem, data, defaults, testers, who bears the errors.
2. **Intersectionality.** When you find an exclusion, ask who is hit twice.
3. **Structure over intent.** No villain required. Look for the structure, not the person to blame.
4. **The wall.** Every barrier is a requirement, an assumption, or a default.
5. **The persona spectrum.** Permanent, temporary, situational, and now progressive.
6. **Solve for one, extend to many; design with, not for.**
7. **Compliance is the floor, not the goal.**
8. **Equity is differentiated support, built in at every stage.**

## Lab 4: redesign a login, the inclusive way

Due on Blackboard Friday, October 16, at 11:59 PM. Worth 2 percent. The full note is on Blackboard; the short version:

- **The login.** One Canadian login portal, such as Canada Revenue Agency (CRA) My Account, a university student login, or Canada Post. A login is more than two boxes: look at sign in, create an account, forgot password, verify that it is you, the error messages, and the timeout. Screenshot each one.
- **Four lenses.** Plain language; Two-Spirit, lesbian, gay, bisexual, transgender, queer, intersex and asexual users (2SLGBTQIA+); newcomers; people with visual impairments. Cover all four. Security steps are there for a reason, but ask who they block: a security step that keeps out the person who owns the account has also failed.
- **The redesign.** In Figma: at least the sign-in screen, before and after, annotated with what changed and which barrier each change fixes.
- **The explanation.** For each change: what you found, who it stops and what happens to them, what you changed, and why (the user group and the principle, by name). "Made it more inclusive" earns nothing.
- **How to submit.** One Blackboard submission with two PDFs: the evaluation and explanation, and the Figma redesign exported from Figma as a PDF (not an image). Paste the link to your Figma file into the submission.

Lab 4 is Lab 3, one step further. The accessibility guidelines cover people with visual impairments well. They say nothing about a name field that rejects an accented name, or a gender question nobody needed to ask. This lab asks about both.

## Next week (October 21)

- **Test 1**, worth 25 percent. A short lecture first, then the test at about 2:30 PM, 75 minutes, on Blackboard with Respondus LockDown Browser. Weeks 1 to 6. The details are in the announcement on Blackboard; do the setup steps before test day.
- After the test: leveraging diversity for innovation.

## Check yourself

Try these without looking back.

1. What is the difference between usability and accessibility? Give one problem that is both, and say what it costs one person and what it does to another.
2. What does inclusive design change about how a team thinks of disability? Why is "edge case" the wrong word for 27 percent of Canadians aged 15 and over?
3. Captions were built for Deaf viewers. Name three other groups who use them. Do the same for contrast, keyboard navigation and responsive layouts. Which principle is this?
4. Which act covers a bank's mobile app, and from when do the new digital rules apply? Which act covers Seneca's website, and what standard must it meet?
5. Why do headings in order matter to a screen reader user? What should alt text say, and what should a decorative image get?
6. What does "special attributes last" mean? When would you use Accessible Rich Internet Applications (ARIA) attributes, and when would you not?
7. How can artificial intelligence help people with speech disabilities, and what has to be true of the data for it to work?
8. How could a bank's fraud system block a newcomer who did nothing wrong?
9. Name the four events in the "AI for All" story. Does any of them require anything of anyone?

## Sources mentioned in class

- Statistics Canada, "New data on disability in Canada, 2022", December 1, 2023. https://www150.statcan.gc.ca/n1/pub/11-627-m/11-627-m2023063-eng.htm
- International Organization for Standardization, ISO 9241-11:2018, Usability: definitions and concepts. https://www.iso.org/standard/63500.html
- Accessible Canada Act, S.C. 2019, c. 10. https://laws-lois.justice.gc.ca/eng/acts/A-0.6/
- Regulations Amending the Accessible Canada Regulations, Canada Gazette, Part II, December 17, 2025; summary by MLT Aikins. https://www.mltaikins.com/insights/new-amendments-to-the-accessible-canada-regulations
- Ontario Regulation 191/11, Integrated Accessibility Standards, section 14. https://www.ontario.ca/laws/regulation/110191
- Canada (Attorney General) v. Jodhan, 2012 FCA 161. https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/37507/1/document.do
- Robles v. Domino's Pizza. https://en.wikipedia.org/wiki/Robles_v._Domino%27s_Pizza
- Disability Rights Education and Defense Fund, National Association of the Deaf v. Netflix. https://dredf.org/national-association-deaf-v-netflix/
- World Wide Web Consortium, Web Content Accessibility Guidelines 2.2. https://www.w3.org/TR/WCAG22/
- World Wide Web Consortium, "Using ARIA". https://www.w3.org/TR/using-aria/
- Government Digital Service, "What we found when we tested tools on the world's least-accessible webpage", February 24, 2017. https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- Koenecke and others, "Racial disparities in automated speech recognition", Proceedings of the National Academy of Sciences, 2020. https://pmc.ncbi.nlm.nih.gov/articles/PMC7149386
- Speech Accessibility Project, University of Illinois Urbana-Champaign. https://speechaccessibilityproject.beckman.illinois.edu
- Accessibility Standards Canada, "Canada releases world's first standard on accessible and equitable AI", December 3, 2025. https://accessible.canada.ca/news/canada-releases-worlds-first-standard-accessible-and-equitable-ai
- Innovation, Science and Economic Development Canada, "Minister Solomon highlights Canada's National Artificial Intelligence Strategy", June 2026. https://www.canada.ca/en/innovation-science-economic-development/news/2026/06/minister-solomon-highlights-canadas-national-artificial-intelligence.html
- Canadian Human Rights Commission, "Statement: Artificial intelligence should benefit everyone", June 8, 2026. https://www.chrc-ccdp.gc.ca/resources/newsroom/statement-artificial-intelligence-should-benefit-everyone
- Lorin MacDonald, "Disability policy offers Canada a blueprint for governing AI", Policy Options, September 30, 2026. https://policyoptions.irpp.org/2026/09/ai-disability-governance/
