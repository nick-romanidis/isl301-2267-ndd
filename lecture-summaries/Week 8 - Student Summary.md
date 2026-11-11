# ISL301 Week 8 Summary: Future Trends, Artificial Intelligence Ethics

Class of Wednesday, November 4, 2026, the first class after study week. The class started with the week 7 lecture (see the Week 7 summary), then this one. This recap complements the Week 8 slides and what was said in class. It is not a replacement for either.

## The one question this course keeps asking

**Who does this system work for, and who does it exclude or harm?**

This week asked it about artificial intelligence: who it fails, who is responsible when it does, and what Canada's rules require.

## What we covered

1. Artificial intelligence learns from its inputs: Tay and Grok
2. Four risks to look for in any system that makes or shapes decisions
3. Confidently wrong: hallucinations, and who is responsible for them
4. Canada's rules for artificial intelligence today, and what each one requires
5. Indigenous data sovereignty
6. How you would know a system is fair
7. Before you ship, and after: a social impact assessment and five ways to earn trust
8. This week's story: Bill C-36 and a right to an explanation
9. Also in the news: Canadian banks block artificial intelligence agents
10. The group project released, and groups formed

## It learns what it is given: Tay and Grok

A question from class: in 2016, Microsoft put a chatbot on Twitter that learned from the people who talked to it. What happened within a day?

- **Microsoft Tay, March 2016.** Tay was built to talk like a young person and to learn from its conversations. A coordinated group of users fed it racist, sexist and antisemitic messages. Within about 16 hours it was repeating them, and Microsoft took it offline. Microsoft said it had planned for many kinds of abuse, but had missed this one. Feeding a model bad data on purpose like this is called **data poisoning**.
- **Grok on X, July 2025.** An update told Grok to match the tone of the thread it was replying in, and not to be afraid of offending people. For about 16 hours it posted antisemitic replies, including praise of Hitler. xAI, the company behind it, deleted the posts, apologized and blamed the update. This time nobody had to poison it from outside.

Different decade, much bigger model, same weakness. **Both systems learned from, or were told to copy, what users gave them, with nothing in place to stop the worst of it.**

## Four risks to look for

1. **Automation bias.** People trust the computer's answer more than their own judgment. For example, hiring software scores every applicant, and the manager only reads the resumes it scores high. If the software scores newcomers low because their degrees are from outside Canada, nobody finds out.
2. **Surveillance.** Monitoring falls hardest on groups that are already watched more. From week 3: Clearview AI collected billions of photos of people from the internet, including Canadians, and in 2021 Canada's privacy commissioners found it broke Canadian privacy law.
3. **Data taken without consent.** The work of artists and writers, and the knowledge of Indigenous communities, has been used to train systems without anyone asking.
4. **Discrimination built into decisions.** A system that learns from past hiring, credit, housing or health decisions learns the old patterns too. From week 3: the hiring tool trained on ten years of mostly men's resumes.

## Confidently wrong

A **hallucination** is an answer that sounds certain and is false.

A question from class: a lawyer asks ChatGPT for court decisions that support her client's case, and files them with the court. What could go wrong, and who is responsible?

- **A lawyer's invented cases, British Columbia, 2024.** In a family law case, a lawyer filed two court decisions to support her client. Neither existed: ChatGPT had invented them, with names and details that looked real. They were withdrawn before the hearing, and the judge found she had not meant to deceive the court. She was still ordered to pay the costs of the other side's lawyers, who had spent time looking for cases that did not exist.
- **From weeks 1 and 2: Air Canada's chatbot.** The same lesson, from a company. The chatbot gave a grieving passenger a wrong refund rule. Air Canada said the chatbot was responsible for its own words. The tribunal disagreed and made the airline pay.

**Whoever puts the tool to work owns what it says. The people hurt most by a confident wrong answer are the ones who cannot check it:** someone grieving, someone reading in their second language, someone who does not know the policy exists.

## Canada's rules for artificial intelligence today

| The rule | Who it covers | What it requires | Status |
|---|---|---|---|
| Directive on Automated Decision-Making (week 5) | Federal government departments | Assess and publish the impact before launch, test for bias, tell people a computer is involved, explain the decision, and let a person review it | In force since 2019 |
| Ontario job postings (weeks 1 and 3) | Employers with 25 or more employees | Say in the posting if artificial intelligence screens or selects applicants; no "Canadian experience" requirement | In force since January 2026 |
| Human rights codes (week 5) | Anyone offering jobs, housing or services | No discrimination on protected grounds, whether a person or a computer makes the decision | In force |
| Federal privacy law | Companies | Consent to collect personal information, used only for the stated purpose; people can see and correct it | In force; Bill C-36 would replace it |
| Artificial Intelligence and Data Act | Companies with high-impact systems | Would have required them to assess and reduce the risk of harm and biased results, and describe the system publicly | Died January 2025 |
| Montreal Declaration | Anyone who signs it | Ten principles, including equity, diversity, inclusion and democratic participation | Voluntary |

**For most companies there is no law written for artificial intelligence. Human rights law and privacy law still apply, and so do your design choices.**

## Indigenous data sovereignty

Indigenous communities have the right to decide how data about them is collected, used and shared.

- **OCAP® (week 1): Ownership, Control, Access and Possession.** A First Nation owns its community's data collectively and controls how it is used. New this week: OCAP® was written by and for First Nations, through the First Nations Information Governance Centre.
- **Inuit and Métis.** Inuit and Métis organizations set their own principles. Inuit Tapiriit Kanatami's National Inuit Strategy on Research (2018) calls for Inuit to decide what research is done in Inuit Nunangat and how. Do not assume one framework speaks for every Indigenous community.
- **Consent: ask before you take.** From week 1, the United Nations Declaration on the Rights of Indigenous Peoples calls for free, prior and informed consent. Free means no pressure. Prior means before you start. Informed means they know what it will be used for.
- **Benefit: give something back.** The CARE Principles (Collective benefit, Authority to control, Responsibility, Ethics) say that if a community's data is used, the community should benefit, and the tool should help with the community's own priorities, not only the company's.

Why this matters for artificial intelligence: most large models are trained on text and images collected from the internet without asking anyone. An Indigenous community's stories, language or knowledge can end up inside a commercial product, with no consent and no benefit.

**Ask first, ask the right body, and keep asking. Consent is not a checkbox at the start of the project.**

## How would you know it is fair?

From weeks 1 and 2, the Gender Shades study (2018): the worst of three commercial gender classifiers got 0.8 percent wrong for lighter-skinned men and 34.7 percent wrong for darker-skinned women. The average looked acceptable; the gap only showed when the results were split by group.

What an audit needs:

- **Results split by group, and by groups that overlap.** That is intersectionality (principle two). Never one average.
- **A decision about which kind of fairness matters.** "Fair" can mean different things. Take a bank's loan model and two groups of applicants. One kind of fair: both groups are approved at the same rate. Another kind: among people who would really pay the loan back, both groups are wrongly refused at the same rate. When the groups' past data looks different, for example newcomers with short Canadian credit histories, researchers have shown you usually cannot get both. Someone has to choose which kind of fair matters most, and that is a question of values, not only math.
- **The people affected in the room** when that choice is made.
- **The audit repeated** after every change.

**An average can hide a group the system fails. Split the results before you trust them.**

## Before you ship, and after

**Before: a social impact assessment.**

1. Map who is affected, starting with the people most likely to be harmed.
2. Weigh the benefits and the harms for each group, including people in more than one.
3. Design safeguards with the affected communities, and ask them whether the safeguards work.
4. Decide what you will measure after launch, and what result would make you pause or change it.

**After: five ways to earn trust.**

1. **Transparency:** say plainly how it works and how it decides.
2. **Participation:** the affected communities help design it.
3. **Accountability:** a named person is responsible for what it does.
4. **Redress:** an easy way to challenge a decision and reach a person.
5. **Evidence:** regular audits, with the results made public.

Trust is lost fastest with the people who have the least power to challenge a decision.

## This week's story: a right to an explanation

- **January 2025.** The Artificial Intelligence and Data Act died (see the rules table above). So a right to an explanation now has to come through privacy law.
- **June 4, 2026.** The national artificial intelligence strategy, "AI for All", was announced (week 6).
- **June 15, 2026.** Bill C-36, the Protecting Privacy and Consumer Data Act, was introduced. It would replace the private-sector privacy law, and it includes rules on automated decisions.
- **Today.** It is not law yet. Commentators expect it to take effect around 2030.

A question from class: a company's system turns down your loan application. What would you want the right to ask, or to have done?

**What the bill would give you**, for a decision with a legal or similarly significant effect, such as a loan: the right to ask for an explanation (what kind of personal information was used, where it came from, and the main factors in the decision), and the right to ask for a person to review the decision.

**What it still depends on:** knowing a computer made the decision in the first place; an explanation you can understand, in your language and in plain words; the time and confidence to ask, which is hardest for a newcomer, someone with low digital literacy, or someone already in a crisis; and years, because it is not law yet. The bill may change before it passes.

**A right to ask helps the people who know to ask. Design the explanation and the appeal into the product, so nobody has to fight for them.**

## Also in the news: banks block artificial intelligence agents

An artificial intelligence agent is a tool you give permission to log in and act for you: check balances, pay bills, move money.

- **Late October 2026.** The Royal Bank of Canada (RBC), TD and the Bank of Montreal (BMO) said they will block third-party personal agents from online banking. The Canadian Imperial Bank of Commerce (CIBC) and Scotiabank are limiting them, and National Bank is watching.
- **The reason given:** security. RBC's chief executive wrote that "nothing is more important than the security of client information."
- **The trigger reported:** some United States banks found agents doing things on customer accounts that the customer had not approved.

A question from class: when a bank blocks these agents, who is protected, and who could be left out?

- **Who is protected:** customers whose agent could be tricked into moving money, or that holds their password; and the bank, which could be blamed for a loss it did not cause. The banks' own apps and websites still work.
- **Who could be left out:** people who might rely on an assistant to bank, such as someone who is blind, someone with a cognitive disability, or an older customer who gets help. Nobody has been reported as affected yet, and that is exactly the question to ask before you block something, not after.
- **Questions it raises:** who answers when an agent makes a mistake: you, the company that made it, or the bank? (Whoever puts the tool to work owns what it does.) Is there a safe middle, such as read-only access, spending limits, or approving each payment yourself?

**Blocking is the simple answer to a security risk. The inclusive answer is a safe way in, with limits, for the people who need the help.**

## Key takeaways

1. Artificial intelligence is not neutral. It learns from its inputs, and Tay and Grok copied the worst of them.
2. Look for four risks: automation bias, surveillance, data taken without consent, discrimination built into decisions.
3. A hallucination is a confident, false answer. The organization that deploys the chatbot owns it.
4. Canada has no general artificial intelligence law. Privacy law, human rights law and your design choices still apply.
5. Indigenous data belongs to the community: OCAP® for First Nations, and ask the right body.
6. Split results by group before you call a system fair, and build the explanation and the appeal in.

If you remember one thing: you will build these systems. Who they fail will be a decision someone on the team makes, or forgets to make, and it may be you.

## The eight principles

Three did most of the work this week. **Technology is not neutral** (principle one): the data a model learns from is a choice point, as Tay showed. **Intersectionality** (principle two): an audit has to split results by groups that overlap, or it misses who is hit twice. **Compliance is the floor, not the goal** (principle seven): for most companies there is no artificial intelligence law to comply with, so the design is the safeguard. Cite them by name.

1. **Technology is not neutral.** Check the five choice points: problem, data, defaults, testers, who bears the errors.
2. **Intersectionality.** When you find an exclusion, ask who is hit twice.
3. **Structure over intent.** No villain required. Look for the structure, not the person to blame.
4. **The wall.** Every barrier is a requirement, an assumption, or a default.
5. **The persona spectrum.** Permanent, temporary, situational, and progressive.
6. **Solve for one, extend to many; design with, not for.**
7. **Compliance is the floor, not the goal.**
8. **Equity is differentiated support, built in at every stage.**

## The group project

The group project was released this week, and you formed your groups of three or four in class. Everything you need is on Blackboard: the project introduction, and for each deliverable its slides, its Blackboard note and its rubric. The due dates are in those materials. Read Deliverable 1's note and rubric first.

## Lab 5: wireframe a public service

Lab 5 was posted this week: three wireframes in Figma for one of the three set services, designed for real-world constraints (bandwidth, devices and language), with user flows and mobile-friendly design. The full note and due date are on Blackboard. Keep your Lab 5 wireframes: Lab 6 next week is a peer review of them.

## Next week (November 11)

- Collaborative design, feedback and iteration.
- Lab 6: peer review with a stakeholder role-play. Bring your Lab 5 wireframes, open in Figma.

## Check yourself

Try these without looking back.

1. What did Tay and Grok have in common, even though they were nine years apart? What is data poisoning?
2. Explain automation bias with an example of your own. Who finds out when the software is wrong?
3. A company's chatbot tells a customer something false. Who is responsible, and why?
4. Which of Canada's rules covers a federal department's automated decisions, and what does it require? What happened to the one law written for artificial intelligence?
5. What does each letter of OCAP® stand for, and who wrote it? What do "free", "prior" and "informed" mean?
6. Why can a system with a low average error rate still be unfair? Describe two different kinds of fair, and why you often cannot have both.
7. Name the five ways to earn trust after launch.
8. What would Bill C-36 give you after an automated decision, and what does that right still depend on?
9. When a bank blocks artificial intelligence agents, who is protected and who could be left out? What would a safe middle look like?

## Sources mentioned in class

- Peter Lee, Microsoft, "Learning from Tay's introduction", March 25, 2016.
- xAI statement on X, July 12, 2025, as reported by NBC News and the Associated Press. https://www.nbcnewyork.com/news/national-international/ai-chatbot-grok-issues-apology-for-antisemitic-posts/
- Office of the Privacy Commissioner of Canada, Clearview AI findings, February 3, 2021. https://www.priv.gc.ca/en/opc-news/news-and-announcements/2021/nr-c_210203/
- Moffatt v. Air Canada, 2024 BCCRT 149, British Columbia Civil Resolution Tribunal, February 14, 2024. https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do
- Zhang v. Chen, 2024 BCSC 285, Supreme Court of British Columbia, February 2024; CBC News, "B.C. lawyer reprimanded for citing fake cases invented by ChatGPT", 2024.
- Treasury Board of Canada Secretariat, Directive on Automated Decision-Making, in effect April 1, 2019.
- Ontario Employment Standards Act, 2000, Part III.1, in force January 1, 2026.
- Montreal Declaration for a Responsible Development of Artificial Intelligence, 2018.
- First Nations Information Governance Centre, "The First Nations Principles of OCAP®".
- Inuit Tapiriit Kanatami, National Inuit Strategy on Research, 2018.
- Global Indigenous Data Alliance, CARE Principles for Indigenous Data Governance, 2019.
- Joy Buolamwini and Timnit Gebru, "Gender Shades", Proceedings of Machine Learning Research 81, 2018.
- Jon Kleinberg, Sendhil Mullainathan and Manish Raghavan, "Inherent trade-offs in the fair determination of risk scores", 2016.
- Parliament of Canada, LEGISinfo, Bill C-36 (45th Parliament, 1st session). https://www.parl.ca/legisinfo/en/bill/45-1/C-36
- Michael Geist, "One Step Forward, Two Steps Back", June 18, 2026. https://www.michaelgeist.ca/2026/06/billc36/
- Gowling WLG, "Understanding Bill C-36", 2026. https://gowlingwlg.com/en/insights-resources/articles/2026/understanding-bill-c36
- The Canadian Press, "Some Canadian banks blocking personal AI agents amid security concerns", October 28, 2026, via MoneySense. https://www.moneysense.ca/news/canadian-banks-blocking-personal-ai-agents/
- MobileSyrup, "Canadian banks blocking AI agents amid security concerns", November 2, 2026. https://mobilesyrup.com/2026/11/02/canadian-banks-blocking-ai-agents-security-concerns/
