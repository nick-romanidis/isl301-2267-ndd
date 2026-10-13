# ISL301 Week 5 Summary: Evaluating Products for Inclusion

Class of Wednesday, October 7, 2026. This recap complements the Week 5 slides and what was said in class. It is not a replacement for either. Use it to check your understanding, to finish Lab 3, and to study for Test 1 on October 21.

## The one question this course keeps asking

**Who does this system work for, and who does it exclude or harm?**

For four weeks we asked how to build a product so nobody is left out. This week was about checking: how do you know it worked? The short answer is that you do not take anyone's word for it, including your own. You audit.

## What we covered

1. From building to checking: what an inclusion audit is, and the three questions every audit asks
2. Evaluation as a cycle, not a checkpoint before launch
3. In Canada, who can hold you to it: the Charter, human rights codes, and transparency
4. What auditors already know: three habits from security audits, and what every good audit has
5. What automated checkers miss
6. Case study: the Town of Innisfil and Uber
7. Six things to check in any city service
8. This week's story: Ontario votes on October 26, and in most towns the ballot is a website
9. Building evaluation into your own work
10. After the break: Lab 3, an accessibility audit of a government web page

## Ground rules

Unchanged from week 1 and in force all term: speak from your own experience, and nobody speaks for a whole group.

## Key definitions

**Inclusion audit.** A structured check of a product against diversity, equity, inclusion and accessibility. Ordinary testing asks "does it work?" An inclusion audit goes looking for the people it does not work for. It checks four things:
- **Bias:** patterns in the algorithm, the data, the screens or the behaviour that put one group at a disadvantage.
- **Exclusion:** which communities cannot reach it, cannot use it, or get no benefit from it, because of a design choice.
- **Accessibility gaps:** where it fails the Web Content Accessibility Guidelines, and what barrier that puts in front of a person with a disability.
- **Unintended consequences:** harm nobody planned for at design time, most often to the people with the least room to absorb it.

You have seen all four already. The credit score story was bias. ArriveCAN was exclusion. The Stream Deck was an accessibility gap. The ArriveCAN quarantine glitch was an unintended consequence.

**The three audit questions.** Who does this serve well? (The answer usually shows you the default user the team had in mind.) Who does this exclude? (Check disability, language, literacy, access to technology, culture and income.) And the new one: **whose data and experience are missing?** Look at the training data, the research interviews and the test group. If a group was never in any of them, the product was never checked for that group. You cannot find a problem for people who were never in the data, the research or the test. My own example: we tested syndii at the cottage show, so everyone we tested with was someone who could get to the show. Anyone who could not was never in our data.

**Evaluation is a cycle.** Four places to check: the design (the plan, the personas and the wireframes; the cheapest fixes), the build (with tools and with real users), after launch (who finishes the task, who gives up, who complains), and after every fix (checked again with the people it was for). Products change, users change, and new harm appears at scale. ArriveCAN shipped 177 releases. One audit at launch would have covered one of them.

**Who can hold you to it, in Canada.**
- **The Charter.** Section 15 of the Canadian Charter of Rights and Freedoms guarantees equal benefit of the law without discrimination based on race, national or ethnic origin, colour, religion, sex, age, or mental or physical disability. It binds governments, so it covers every digital service a government runs.
- **Human rights codes.** The federal act and each province's code cover businesses too. A service provider has to accommodate people, up to the point of undue hardship. An app or a website is a service.
- **Transparency.** Public bodies are expected to show their work. Since April 2019, a federal department that automates a decision must complete an Algorithmic Impact Assessment and publish the result.

If a government runs it, the Charter applies. If a business runs it, a human rights code does.

**SOC 2 (System and Organization Controls 2).** The audit a software company goes through to prove it protects customer data: security, availability, processing integrity, confidentiality and privacy. If you sell software to a bank, the bank asks for the report before it signs. It has nothing to do with inclusion, but it has three habits worth copying:
- **Write it down.** If it is not documented, the auditor treats it as not done. For us: the criteria, the findings and the plan to fix them, in writing.
- **Someone else checks.** You do not mark your own homework. For us: people outside the team, and above all the people affected.
- **Keep checking.** The report expires and is renewed every year. For us: audit again as the product changes.

Nobody accepts "trust us, it is secure." Do not accept "trust us, it is inclusive."

**What every good audit has.** Evidence (results from testing with users, accessibility scans, measures of bias, community feedback; good intentions are not evidence). Risk, in order (rank each finding by how severe the harm is and how likely it is; fix first whatever shuts people out completely). Remediation and follow-up (every finding gets an owner and a date, then you check the fix with the people it was meant for; an audit that changes nothing is a report). "We followed the principles" is an intention. An audit asks for the evidence.

## What the tools miss

A question from class: an automated checker scans your page and reports zero errors. Is the page accessible? Not necessarily.

In 2017 the United Kingdom's Government Digital Service built a web page with 143 accessibility barriers on purpose, then ran ten automated checkers on it. The best tool found 41 percent of the barriers. The weakest found 17 percent. 42 of the 143 barriers, 29 percent, were missed by all ten tools.

A tool can tell that a picture has a description. It cannot tell whether the description is any good; a picture of a bus schedule described as "image" passes. It cannot tell whether the page makes sense read aloud, top to bottom, or whether you can finish the task with a keyboard alone. **A tool gives you evidence, not a verdict. Zero errors means the tool found nothing, not that nothing is there.** This is why Lab 3 asks you to check three things by hand.

## Case study: the Town of Innisfil and Uber

Innisfil is a town of about 37,000 on Lake Simcoe, about an hour north of Toronto, spread over a large area with no local bus service. In 2017 council compared the options: one fixed bus route would cost about $270,000 a year and reach very few people. Instead it chose to subsidize Uber rides, $100,000 to start. Innisfil Transit launched in May 2017, the first partnership of its kind in Canada: $3 to $5 to a town hub, or $5 off any other ride in town, paid by credit card in the app.

It was popular. Every ride cost the town money, so the subsidy grew from about $150,000 in 2017 to about $640,000 in 2018. In April 2019, with about $900,000 budgeted, fares went up by $1 and each rider was capped at 30 trips a month. Think about a real bus pass: nobody tells you that you have used the bus too many times this month. Today the rider pays the first $3.25, the town covers up to the next $10, for up to 50 trips a month, with the discounts claimed as vouchers in the app.

**Who it served well.** Residents with a smartphone and a credit card: door to door, at any hour, across the whole town. Shift workers, and anyone far from where a bus route would have run.

**Who was left out.** People with no smartphone, or not comfortable with apps. People with no credit card. Wheelchair users, because most Uber cars cannot take a wheelchair. And after April 2019, anyone who relied on it for more than 30 trips a month: two trips a day, five days a week, is 40.

**Two corrections to the case study page.** It said Innisfil replaced its transit routes. There were no routes; Uber was the first transit the town had. And it said people without smartphones were shut out. The town did think about them: it put tablets in the town hall, the library, the high school and a retirement home, and it arranged wheelchair-accessible rides by local taxi. But the tablets still asked for a credit card, so the person with no credit card got a second route that also did not work for them. **The town added second routes. Nobody checked them against the person who needed them most.** That is what an audit is for.

## Six things to check in any city service

Innisfil is one town. The same problems show up in every city that moves a service online:
- **Language access:** a transit app in English and French only leaves out newcomers and speakers of Indigenous languages.
- **The digital divide:** an online-only permit form assumes internet access and comfort with forms. Low-income and older residents pay for that assumption.
- **Data gaps:** sensors placed mostly in wealthy neighbourhoods produce data that improves service there and nowhere else. That is the third audit question: the city never sees the problems in the neighbourhoods with no sensors, so it never fixes them.
- **Algorithmic bias:** a system that ranks complaints using past data repeats the past; the areas served last stay last.
- **Accessibility barriers:** a city website that fails the accessibility guidelines keeps residents with disabilities from information, complaints and public meetings.
- **Privacy:** cameras with facial recognition weigh most on racialised communities with a history of being over-policed.

You cannot switch to another city the way you switch apps. **In a city service, every design choice is a policy choice.** It decides who reaches their government and who is left behind.

## This week's story: Ontario votes on October 26

Every city and town in Ontario elects a mayor, a council and school board trustees on Monday, October 26. In most of Ontario, the ballot is now a website:
- **272 municipalities, 66 percent, offer internet voting** this month. In 2022 it was 217.
- **174 of them, 43 percent of all municipalities, vote by internet and telephone.** Innisfil, the town from our case study, is on that list; no paper ballot is listed for it.
- **87 municipalities, 21 percent, use paper ballots only.** Mississauga, Brampton and Hamilton are three of them.
- Toronto does not offer online voting: paper, or mail. Markham, Vaughan and Richmond Hill give you the choice of internet or paper.

**Who it serves well.** A blind voter, at home, with their own screen reader, voting without help. A voter who cannot easily get to a polling place. Shift workers: Woodstock added online voting this year after 27 percent turnout in 2022, and its mayor pointed to workers on shifts at the Toyota plant. Students and anyone away from home on election day.

**Who it excludes.** Anyone with no internet at home, or no device. Anyone not comfortable online, where the only other route is a telephone menu. Anyone whose voter letter with the login code went to an old address. Anyone who does not trust it; Burlington's mayor says online voting has not raised turnout there, it serves people who already vote. **The same feature is the accessible route for one voter and the barrier for another. That is why you need more than one route.**

**Was it audited?** Use the three habits:
- **Someone else checked.** Researchers at Western, Carleton and Brock universities studied the 2022 elections from the outside. They found a flaw in one voting website used by up to one million voters, reported it, and the vendor fixed it while voting was under way. The vendor's own testing had not found it.
- **The evidence.** 219 municipalities offered online voting in 2022, and 158 of them had no paper ballot at all. In 70 percent of them the researchers rated the risk of fraud high or extreme, mainly because voter letters with login codes were being thrown out where anyone could pick them up.
- **The follow-up.** Canada has had a national standard for online municipal voting since December 2024. It covers security, auditing and accessibility. It is voluntary. Ontario has no required standard, so each town clerk chooses a vendor and decides how much to check.

Independent verification found what the vendors' own testing did not. The follow-up is optional. This is not a verdict on whether to vote online. It is a list of what to ask.

## Building evaluation into your work

**Before launch.** Audit accessibility with an automated tool and by hand, using a keyboard and a screen reader. Test the algorithm and the data with cases from different groups. Recruit testers from the communities most likely to be excluded, and pay them for their expertise. Write down the findings and the plan to fix them.

**After launch.** Break the numbers down by group, so a problem for one group is not hidden inside the average. Give people an accessible way to report a problem. Audit again as the product changes. Share what you learned with the people affected.

The one to remember: say 95 percent of users finish the form. That sounds good. If almost none of the screen reader users finish it, the 95 percent hides them completely. **An average hides the people at the edges. Break the numbers down by group, or you will never see them.**

## Key takeaways

1. An inclusion audit is a structured check for bias, exclusion, accessibility gaps and unintended harm.
2. Evaluation is a cycle through the whole life of a product, not a checkpoint before launch.
3. In Canada, public products answer to the Charter, human rights codes and expectations of transparency.
4. Three questions: who is served, who is excluded, and whose data and experience are missing.
5. Borrow from auditors: write it down, have someone else check, rank the risks, follow up.
6. In a city service, a design choice is a policy choice about who reaches their government.

If you remember one thing: do not accept "it is inclusive" without evidence.

## The eight principles

No new principle this week. Compliance is the floor, not the goal; an audit tells you whether you have even reached the floor. Cite them by name; the number is a shorthand, not a substitute.

1. **Technology is not neutral.** Check the five choice points: problem, data, defaults, testers, who bears the errors.
2. **Intersectionality.** When you find an exclusion, ask who is hit twice.
3. **Structure over intent.** No villain required. Look for the structure, not the person to blame.
4. **The wall.** Every barrier is a requirement, an assumption, or a default.
5. **The persona spectrum.** Permanent, temporary, situational.
6. **Solve for one, extend to many; design with, not for.**
7. **Compliance is the floor, not the goal.**
8. **Equity is differentiated support, built in at every stage.**

## Lab 3: accessibility audit of a government website

Due on Blackboard Friday, October 9, at 11:59 PM. Worth 2 percent. The full note is on Blackboard; the short version:

- **The page.** One page on gov.on.ca or a federal department site, where a person has a task to do: a form, an application, a search. Not the home page.
- **The tool.** WAVE (the Web Accessibility Evaluation tool from WebAIM, a browser extension) or Google Lighthouse (built into Chrome). Screenshot the results. Read the errors and contrast errors first; alerts are for you to judge. Then check three things by hand: tab through with the keyboard only, zoom to 200 percent, read the image descriptions.
- **Three violations**, each in four parts: what the tool reported, the rule it breaks (the Web Content Accessibility Guidelines success criterion, by number and name), who it stops and what happens to them, and the fix. "Bad for people with disabilities" earns nothing. Name the person, the task, and what goes wrong.
- **The redesign.** One screen rebuilt in Figma with the violations fixed: before and after, annotated.
- **How to submit.** One Blackboard submission with two PDFs: the write-up, and the Figma redesign exported from Figma as a PDF (not an image). Paste the link to your Figma file into the submission.

The rule in Ontario: public websites must meet the Web Content Accessibility Guidelines 2.0, Level AA, under the Accessibility for Ontarians with Disabilities Act. Federal pages follow the federal Standard on Web Accessibility, which points to the same guidelines. Lab 3 is Lab 1 with a tool: in Lab 1 you found the barrier by eye; now you find it with evidence and point to the rule.

## Next week (October 14)

- Designing inclusive and accessible products: usability, accessibility and where they overlap.
- Lab 4 starts in class. Bring your laptop.
- Test 1 is on Wednesday, October 21.

## Check yourself

Try these without looking back.

1. What is the difference between ordinary testing and an inclusion audit? Name the four things an audit looks for, with one example of each from this course.
2. What are the three audit questions? Which one is new this week, and why can an audit not find a problem for a group that was never in the data?
3. Why is evaluation a cycle rather than a checkpoint? Use ArriveCAN's 177 releases in your answer.
4. Which law applies to a digital service run by a government? Which one applies to one run by a business?
5. Name the three habits borrowed from SOC 2 audits, and what each one means for an inclusion audit.
6. An automated checker reports zero errors. What did the Government Digital Service test show, and what are three things a tool cannot judge?
7. Who did Innisfil Transit serve well, and who was left out? Why did the tablets at the town hall not fix the problem?
8. What two corrections did we make to the Innisfil case study page?
9. Name the six things to check in any city service. Why does a design choice in a city service matter more than one in a company's app?
10. For online voting, name two people it serves well and two it excludes. What does that tell you about second routes?
11. What did the researchers find about Ontario's 2022 online elections, and what is the status of the national standard?
12. Why should you break your numbers down by group after launch? Give the 95 percent example.
13. In Lab 3, what are the four parts of a finding, and what are the three checks you do by hand?

## Sources mentioned in class

- Office of the Auditor General of Canada, "Report 1: ArriveCAN", February 12, 2024. https://www.oag-bvg.gc.ca/internet/English/parl_oag_202402_01_e_44417.html
- Canadian Charter of Rights and Freedoms, sections 15 and 32. https://laws-lois.justice.gc.ca/eng/const/page-12.html
- Ontario Human Rights Code. https://www.ontario.ca/laws/statute/90h19
- Treasury Board of Canada Secretariat, Directive on Automated Decision-Making. https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592
- American Institute of Certified Public Accountants, SOC 2 and the Trust Services Criteria. https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2
- Government Digital Service, "What we found when we tested tools on the world's least-accessible webpage", February 24, 2017. https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- HuffPost Canada, Innisfil and Uber partnership, April 5, 2017. https://www.huffpost.com/archive/ca/entry/2017/04/05/innisfil-uber_n_15834684.html
- Uber Canada, "Introducing Innisfil Transit, the first ride-sharing transit partnership in Canada", May 15, 2017. https://www.uber.com/en-CA/newsroom/innisfil-transit-partnership
- Bloomberg CityLab, "When a Town Takes Uber Instead of Public Transit", April 29, 2019. https://www.bloomberg.com/news/articles/2019-04-29/when-a-town-takes-uber-instead-of-public-transit
- Uber, Innisfil Transit rider page. https://www.uber.com/ca/en/u/innisfil/
- Association of Municipalities of Ontario, "Context for the 2026 Ontario Municipal Election", September 9, 2026. https://www.amo.on.ca/2026-municipal-election-analysis
- Association of Municipalities of Ontario, "2026 Vote Methods by Municipality". https://www.amo.on.ca/2026-vote-methods-municipality
- Global News, "Online voting 'more inclusive' for residents, Woodstock mayor says", January 7, 2026. https://globalnews.ca/news/11602897/ontario-online-voting-woodstock-municipal-election
- Klassen, Brunet, Goodman and Essex, "Credential Attacks in Ontario's Online Elections", E-Vote-ID 2025. https://whisperlab.org/ontario-online-credential-attacks.pdf
- Digital Governance Standards Institute, CAN/DGSI 111-1:2024, Online Voting, Part 1: Implementation of Online Voting in Canadian Municipal Elections. https://dgc-cgn.org/product/can-dgsi-111-1/
- Brock University, "How public input on Canada's online voting standard can impact future elections", February 26, 2026. https://brocku.ca/media-room/2026/02/26/how-public-input-on-canadas-online-voting-standard-can-impact-future-elections/
- Ontario Regulation 191/11, Integrated Accessibility Standards, section 14. https://www.ontario.ca/laws/regulation/110191
- Treasury Board of Canada Secretariat, Standard on Web Accessibility. https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=23601
- WebAIM, WAVE browser extensions. https://wave.webaim.org/extension/
