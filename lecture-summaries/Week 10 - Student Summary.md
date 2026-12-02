# ISL301 Week 10 Summary: Testing, Stakeholders and Ethics

Class of Wednesday, November 18, 2026. This recap complements the Week 10 slides and what was said in class. It is not a replacement for either. Use it to check your understanding and to study for the final test.

## The one question this course keeps asking

**Who does this system work for, and who does it exclude or harm?**

This week asked it about the last step before a product ships: who tested it, who agreed to it, and who could it harm?

## What we covered

1. Testing beyond "it works": three kinds of testing
2. Case study: a self-driving car that was never tested for one kind of person
3. Stakeholders: who wants what, and where they conflict
4. Ethical framing: five questions, and Facebook's mood experiment
5. Designing apps in Canada: what is legal, and what is ethical
6. This week's story: the federal government checks its own services
7. Case study: Grounded, a holiday travel crisis as a tabletop exercise
8. Labs 7 and 8

## Test beyond "it works"

A question from class: your prototype works, and every button goes where it should. What has not been tested yet?

Working for the team is not the same as working for the people it is for. Three kinds of testing before a product ships:

1. **Accessibility audit.** An automated checker (WAVE or Lighthouse, from Lab 3). Keyboard only, from start to finish. A screen reader on the main task. Zoom to 200 percent, and a phone-sized screen. All of it checked against the guidelines the law points to.
2. **Cultural review.** Names, titles and identity fields. Images: who appears, and who does not. Words and idioms that do not translate. Assumptions about family, money, religion and holidays. It is done by people from the communities the product serves, not guessed by the team.
3. **Testing with diverse users.** The people it is for, not your friends. In their conditions: an older phone, a slow connection, a noisy place, their language. Including the people it is most likely to fail. Watch what they do, and do not help.

**A product is tested when the people it is most likely to fail have tried it, not when the team has.**

## Case study: tested for the world the designers expected

Tempe, Arizona, March 18, 2018.

- A self-driving Uber test car hit and killed Elaine Herzberg, who was walking a bicycle across a road at night, away from a crosswalk.
- The car's sensors detected her about 5.6 seconds before impact.
- The software kept changing its mind about what she was: a vehicle, a bicycle, "other". So it could not predict where she was going.
- The car's own emergency braking had been switched off while the computer drove. The person behind the wheel, who was there to take over if the software failed, was watching a television show on her phone.

What the investigators found: the National Transportation Safety Board said that "the system design did not include a consideration for jaywalking pedestrians". The system had been built, and tested, for people who cross at crosswalks. A person who crossed somewhere else was not in the world it expected. The board also found that Uber's test program had no safety plan and no dedicated safety staff.

**Every system is tested against someone's idea of normal. Ask whose, and who is outside it.**

## Stakeholders: who wants what

A stakeholder is anyone who affects a service or is affected by it. Stakeholders want different things.

In week 5, Innisfil replaced bus routes with subsidized rides booked through an app. Here are the stakeholders in a service like it. (These are general examples, not findings about Innisfil's service.)

| Stakeholder | Wants | Where it conflicts |
|---|---|---|
| Riders with the app | A quick ride, booked in seconds | Faster for them can mean app-only for everyone |
| Riders without a smartphone or credit card | A way to book by phone, and pay in cash | Costs more to run, and is easy to leave out |
| The town council | Lower cost than running buses | Cheaper per ride can still exclude the riders who need it most |
| The technology company | Growth, and data on trips | What it collects about riders, and who it shares it with |
| Disability advocates and the law | Accessible vehicles and an accessible app | Meeting the minimum standard versus actually working for riders |

**Alignment is not everyone agreeing. It is deciding the trade-offs openly, with the affected people in the room.**

## Ethical framing: legal is the minimum

A question from class: a social network changed what 689,003 people saw in their news feeds for a week, to see if it changed their mood. Users had agreed to the terms of service. Was it legal? Was it ethical? What would you need to know to decide?

**What happened.**

- In January 2012, Facebook showed some users fewer positive posts and others fewer negative posts, for one week.
- People shown fewer positive posts wrote slightly fewer positive posts themselves.
- Nobody was told they were in a study, or offered a way out. The authors said that agreeing to the data use policy was consent. The journal later published an "expression of concern".
- Was it legal? Disputed. "Research" was added to the data use policy four months after the study. A privacy group complained to the United States Federal Trade Commission, and regulators in the United Kingdom and Ireland looked into it.

**Ethical framing: five questions to ask about any design.**

1. **Privacy:** what does it collect, and did people really agree?
2. **Fairness:** who gets a worse result, and why?
3. **Accessibility:** who cannot use it at all?
4. **Environment:** what does it cost in energy and devices?
5. **Long-term effects:** what does it do to people and communities over years, not weeks?

**Agreeing to the terms of service is not the same as understanding what will happen to you.**

## Designing apps in Canada: what is legal, and what is ethical

**Legal: what the law requires.**

- **Accessibility for Ontarians with Disabilities Act:** the Ontario government and organizations with 50 or more employees must meet the Web Content Accessibility Guidelines 2.0, Level AA.
- **Accessible Canada Act:** banks, telecommunications, airlines and the federal government.
- **Privacy:** the Personal Information Protection and Electronic Documents Act, for companies. Bill C-36 would replace it (week 8).
- **Official Languages Act:** federal institutions serve the public in English and French.
- **Human rights codes** in every province: no discrimination in services.

**Ethical: what is right, even without a law.**

- Reconciliation with Indigenous peoples: consent and benefit (week 8).
- Newcomers and refugees: no Canadian credit history, address or phone number yet.
- The rural and urban divide: slow or expensive internet, long distances.
- Climate: energy and devices are not free.
- Languages: English, French, Indigenous languages, and the languages people speak at home.

Deliverable 2 asked you to cite these standards in your design rationale: name the one each decision answers to.

## This week's story: the federal government checks its own services

Under the Accessible Canada Act, every federal department publishes an accessibility plan every three years, and reports on it. Two plans for 2026 to 2028:

- **The Canada Border Services Agency (CBSA).** "Many CBSA digital tools and applications are not fully accessible." "Some CBSA systems do not work well with adaptive technologies such as screen readers." Its kiosks are inaccessible for wheelchair users and blind travellers. Its targets: start testing new or upgraded applications before launch by December 2026, and by 2028 have at least 75 percent of new or modernized applications tested for accessibility before release.
- **Transport Canada.** "Some application software hasn't been tested for accessibility." Its goal: all active applications certified within three years, newest and most popular first.

A question from class: testing 75 percent of new apps before release by 2028. Is that enough? What would you ask for?

**What the plans get right:**

- They name the barriers in public, in plain words.
- They set a date and a number you can check.
- They test the newest and most used tools first.
- They ask people with disabilities, including staff, what is wrong.

**What you could ask for:**

- Every public-facing app tested before release, not three in four.
- Tested with people who use screen readers and other assistive technology, not only with a checker.
- A working alternative while a tool is inaccessible: a person, a phone line, a staffed kiosk.
- Results published every year, by tool.

**One app in four is not tested. That is where someone gets stuck.** ArriveCAN, from week 4, was a border app from the same agency.

## Case study: Grounded, a holiday travel crisis

**What happened: Sunwing, December 2022.** This part is real.

- **Mid-December.** Sunwing, a Canadian holiday airline, started cancelling and delaying flights to and from sun destinations over the holidays.
- **The reasons it gave.** A pilot shortage, after the federal government refused its application to hire 63 foreign pilots, and a winter storm in Vancouver.
- **Late December.** Hundreds of passengers were stranded for days in Mexico and Cuba. Some paid for their own flights home. Sunwing suspended its flights from Saskatchewan until February.
- **January 12, 2023.** At a House of Commons committee, Sunwing said it had cancelled 67 flights between December 15 and 31, and had received 7,000 complaints.

**The exercise.** Your group was the airline's crisis team, each of you in a role: executive leadership, information technology, communications, customer support. Your job was to get four travellers home safely, over three rounds. The rounds were made up, but built from what passengers described: a cancelled flight with 180 passengers at the airport, a six-hour call centre wait with an app that still showed the cancelled flight, and a video of a passenger who uses a wheelchair, left in the terminal for 30 hours. After every decision, the check was the same: does it work for all four travellers? If not, who is left out?

**What an inclusive crisis response looks like:**

1. **Reach everyone.** Text messages and phone calls, not only the app and email. Staff at the airport, in person, with printed information. Plain language, and more than English and French. Contact details for the passenger, not only the travel agent.
2. **Help by need, not by queue.** Medication, babies and young children, disability, and older travellers first. Hotels, food and medicine arranged, not left to the passenger. Accessibility help that follows the passenger to the new flight. A person who can approve things on the spot.
3. **Fix the system after.** Plan for the failure: spare crew, a backup schedule. Test the crisis process with the people it is most likely to fail. Store how each passenger can be reached, and what help they need. Report what went wrong, publicly.

**Crisis design is inclusive design under pressure. When systems fail, the people with the fewest options are hurt first.**

**Back to your project.** When your service fails, what happens to your persona? The connection drops halfway through. The server is down. The answer is wrong. What does the person see, and how do they get help? Design the failure screens too: an error message, an offline mode, a way to reach a person.

## Key takeaways

1. Test beyond "it works": an accessibility audit, a cultural review, and testing with diverse users.
2. Every system is tested against someone's idea of normal. Ask whose.
3. Stakeholders conflict. Decide the trade-offs openly, with the affected people there.
4. Legal is the minimum. Ethical framing asks about privacy, fairness, accessibility, environment and long-term effects.
5. In Canada: accessibility law, privacy law, official languages, human rights codes.
6. Testing three apps in four still leaves someone stuck.

If you remember one thing: before it ships, ask who tested it, who agreed to it, and who it could harm.

## The eight principles

Two did most of the work this week. **Compliance is the floor, not the goal** (principle seven): legal is the minimum, and a plan to test three apps in four can meet its own target and still leave someone stuck. **Equity is differentiated support, built in at every stage** (principle eight): in a crisis, help goes by need, not by place in the queue. Cite them by name.

1. **Technology is not neutral.** Check the five choice points: problem, data, defaults, testers, who bears the errors.
2. **Intersectionality.** When you find an exclusion, ask who is hit twice.
3. **Structure over intent.** No villain required. Look for the structure, not the person to blame.
4. **The wall.** Every barrier is a requirement, an assumption, or a default.
5. **The persona spectrum.** Permanent, temporary, situational, and progressive.
6. **Solve for one, extend to many; design with, not for.**
7. **Compliance is the floor, not the goal.**
8. **Equity is differentiated support, built in at every stage.**

## Labs 7 and 8

Both labs are now closed. For the record:

- **Lab 7: expert consultation and revision.** You and a partner took turns playing a government funder. The funder asked about the community, access, risk and trust, and impact, and ended with two specific recommendations. You then made at least two substantial changes to your own screens, each tied to something from the consultation.
- **Lab 8: a three-slide pitch for a Canadian funder.** The problem and the community, your inclusive design solution, and measurable social impact. Each group pitched in class on November 25.

## Week 11 (November 25)

There was no lecture in Week 11, so there is no Week 11 summary. The class was the Lab 8 pitches and the peer testing of your group's prototype for Deliverable 2.

## Check yourself

Try these without looking back.

1. In the Uber crash, what kind of person had the system not been designed for? What does it mean to say a system is "tested against someone's idea of normal"?
2. Pick two stakeholders from the transit app table. What does each one want, and where do they conflict? What does alignment mean, if it does not mean everyone agreeing?
3. In Facebook's mood experiment, users had agreed to the terms of service. Why was that not enough?
4. Choose an app you use every day. Ask two of the five ethical framing questions about it, and answer them.
5. Name two things the federal accessibility plans get right.
6. Think of your own project. The server is down while your persona is halfway through the main task. What should they see, and how do they get help?

## Sources mentioned in class

- National Transportation Safety Board, investigation HWY18MH010: documents released November 5, 2019, and board meeting of November 19, 2019. https://www.ntsb.gov/investigations/Pages/hwy18mh010.aspx
- Adam Kramer, Jamie Guillory and Jeffrey Hancock, "Experimental evidence of massive-scale emotional contagion through social networks", Proceedings of the National Academy of Sciences, June 2014. https://pmc.ncbi.nlm.nih.gov/articles/PMC4115552
- Proceedings of the National Academy of Sciences, Editorial Expression of Concern, July 3, 2014.
- Kashmir Hill, Forbes, June 30, 2014, on when "research" was added to Facebook's data use policy.
- Electronic Privacy Information Center, complaint to the United States Federal Trade Commission, July 3, 2014.
- Canada Border Services Agency, Accessibility Plan 2026 to 2028. https://www.cbsa-asfc.gc.ca/accessibility-accessibilite/accessibility-plan-accessibilite-eng.html
- Transport Canada, Accessibility Plan 2026 to 2028. https://tc.canada.ca/en/corporate-services/transparency/accessibility/accessibility-plan-2026-2028
- Global News, Sean Boynton, December 30, 2022, on the Sunwing cancellations. https://globalnews.ca/news/9379637/sunwing-cancellations-blame-staffing-weather
- House of Commons Standing Committee on Transport, Infrastructure and Communities, meeting 46, January 12, 2023. https://openparliament.ca/committees/transport/44-1/46/
