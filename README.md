# Lending Library Tracker

**Where it started.** From 2012 to 2022 I founded and ran Green Mountain Babywearers, a Vermont nonprofit that helped families learn to carry their babies. It went by a few earlier names before 2017, including Babywearing International of Greater Burlington. One of our biggest programs was a lending library of baby carriers. At its peak, it held somewhere between 50 and 100 carriers across four types: woven wraps, ring slings, meh dais, and soft structured carriers. Families could borrow a carrier, take it home, and find out what worked before spending money on one.

The heart of it was our monthly meetup on the second Saturday of every month, which I ran for ten years. That's where nearly all the lending happened. Around it we built community: members-only workshops on specialized topics like tandem wearing and big kid wearing, a big fundraiser with a raffle for [International Babywearing Week](https://github.com/armcclary/meetup-operations-tracker#our-biggest-event-international-babywearing-week) every October, a World Breastfeeding Week event in August, and tables at a couple of community events each year.

I built the check-in and check-out system that ran the library, using Google Forms and Sheets, because that's what we had: no budget for software, and volunteers who needed something they could use at a meetup on their phones or on the tablets we kept for checkout. For a long time I also stored and managed the library myself, until I handed it off to another volunteer.

> **About the data:** The original records are long gone. This repo recreates the system with sample data: made-up borrowers, carriers, and checkouts for one year. The patterns mirror what I saw running the library.

![Dashboard preview](dashboard_preview.png)

## How it worked

```mermaid
flowchart LR
  I[Hands-on instruction<br/>at a carrier station] --> A[Volunteer at a meetup or event<br/>Google Form on a phone or tablet]
  A --> B[Response sheet<br/>one row per checkout]
  B --> C[Due date reminders<br/>before the next meetup]
  B --> D[Tracking what moved<br/>most and least]
  D --> E[Decisions<br/>buy, retire, bring]
  M[Private members list<br/>paid or scholarship] -.-> D
```

**The form** captured:

| Field | Why it mattered |
|---|---|
| Borrower name | Who has the carrier |
| Member or not | Told the volunteer what to do next (see below) |
| Carrier | Which item went out |
| Checkout date and due date | Loans were due at the next monthly meetup |
| Meetup or event | Where it happened, so we could see which events drove borrowing |
| Volunteer | Who handled it |

Every guest also signed in at the door, which covered our liability waiver and gave us a count of who came.

**Instruction came first.** Nobody borrowed a carrier without hands-on instruction on how to use it safely. Families learned at a carrier station, then checked out.

**Every carrier was tagged.** I set up a tagging system: each carrier had a small library ring with a paper tag naming the item. The item IDs in the sample data (WW-01, RS-03, and so on) stand in for those tags.

**Holds.** Families could place holds on carriers ahead of time. Instead of setting the carrier aside, we pulled its tag, so other families could still try it on at the meetup. The family who held it took it home at the end.

**The rules.** Every borrower signed a [lending agreement](lending-agreement.md): loans were one month at most, late returns cost $1 a day and had to be paid before borrowing again, and borrowers checked with a leader before washing a carrier.

**Membership drove the checkout flow.** Members borrowed for free, and almost everyone who borrowed was a member. New families could join when they came in. The $10 non-member checkout fee existed, but over ten years it was used only a handful of times.

**Data ethics and governance were built in.** Families trusted us with information about their finances and their kids, and I treated that as a responsibility, not just a record. Each person saw only the data their role needed:

- **Volunteers** saw only whether someone was a member, yes or no. That was all they needed to run a checkout.
- **Scholarship status** lived on a separate members list that only two of us could see. Nobody at the checkout table could tell who was on a scholarship.
- **The private list had one purpose:** checking that scholarship families kept borrowing. If they stopped, that would have told me something was getting in the way of access.

**Mission over inventory.** At a community event where every group had a table, we once let someone try on a ring sling and take it home without getting their information. I knew there was a good chance it wouldn't come back, and it didn't. I let the venue and the organizer know, and I'd make the same call again. I hope it got passed along to someone who needed it. One lost carrier was a fair price for keeping the door open.

**What I automated:** responses landed in a sheet automatically, and families got reminder emails before the next meetup so carriers came back on time.

**What it was used for:**

- **Buying second copies** of carriers that were always checked out.
- **Retiring or selling** carriers that sat on the shelf.
- **Making sure everyone had access,** including scholarship families.
- **Planning volunteers.** As membership grew, the numbers showed how many people each meetup needed: one volunteer at each station and two at sign-in and checkout. That told us when to recruit and train new volunteers, and how many. I also built the volunteer signup process, so we knew ahead of time who was covering each station.

## Tech stack

Everything ran on free or low-cost tools that volunteers already knew how to use.

| Tool | What it did |
|---|---|
| Google Forms | Checkout and check-in at meetups |
| Google Sheets | Response sheet, inventory, and tracking |
| Email reminders | Due date reminders before the next meetup |
| Phones and tablets | Ran the form at the checkout table, including tablets bought for the library |
| PayPal and a card reader | Memberships, late fees, and the occasional checkout fee |
| Library rings with paper tags | Every carrier tagged with its item name, and tags pulled to mark holds |
| Paper lending agreement | Signed by every borrower |

## From instinct to evidence

At the time, a lot of the analysis happened in my head. I watched the response sheet, knew which carriers never made it back to the shelf, and made buying decisions from that. It worked, but it lived with me. This repo shows what that analysis looks like written down, so anyone can see it, check it, and act on it.

*The original records no longer exist. Every name and number here is sample data, built to reflect the patterns I saw running the library.*

## What's in this repo

| Tab | What it does |
|---|---|
| **Dashboard** | Headline numbers, plus four charts: checkouts per carrier by type, the ten most-borrowed carriers, checkouts by month, and the share of paid and scholarship member families who borrowed |
| **Analysis** | Key findings, a table by carrier type, who borrowed, return rates, monthly checkouts, and the top ten. Every number is a formula. |
| **Checkout Log** | One row per checkout, laid out like a Google Forms response sheet, with days out and late returns worked out automatically. The sample data also marks families who joined at checkout. |
| **Inventory** | Every carrier, how often it was borrowed, and how much of the year it was out, flagged "Buy a second copy" or "Retire or sell" |
| **Members** | The private members list: membership type, checkouts, and late or unreturned loans for each family |
| **Read Me** | How the system worked and what the inputs do |

The two flag thresholds (out 90% of the year or more, and borrowed once or less) are inputs on the Analysis tab. Change them and the flags update.

## The analysis

These findings come from the sample data in this repo:

1. **488 checkouts across 86 carriers** in one year, about 6 per carrier.
2. **Soft structured carriers worked hardest:** 8.6 checkouts per carrier, vs. 4.4 for woven wraps. They're what new families reach for first.
3. **Buy a second copy:** 5 carriers were out 90% or more of the year, so families were often waiting on them.
4. **Retire or sell:** 13 carriers were borrowed once or not at all over the year. Selling them could fund the second copies.
5. **Ring slings jumped in summer:** about 15 a month in June to August, vs. about 9 a month the rest of the year.
6. **Big events drove the busiest months.** August (World Breastfeeding Week) had 68 checkouts and October (the International Babywearing Week fundraiser and raffle) had 59, vs. about 37 in a typical month. The events themselves were for outreach and community. The families they drew came to the next meetup to borrow.
7. **The monthly meetup did nearly all the lending:** 96% of all checkouts. Workshops were a members-only benefit for specialized teaching, so we only brought carriers someone had requested ahead of time. Play dates, which we tried in the summer, were about connection, not lending: we brought one carrier of each type to show and teach, and part of our mission was easing postpartum isolation. Turnout was low, so they were dropped.
8. **Almost every borrower was a member:** 99.6% of checkouts. 18 new families joined at checkout, and only one checkout all year paid the $10 non-member fee.
9. **Scholarship members borrowed just like paid members:** 92% of scholarship families borrowed during the year, vs. 85% of paid families, and they averaged 4.2 checkouts each vs. 4.0. The scholarship never became a barrier to using the library.
10. **Late returns were rare:** only 5 all year, a 99% on-time rate, and 3 of them came from the same family. Reminder emails did their job. We had a $1-a-day late fee, but we waived it for that one family, because getting the carrier back mattered more than the fee. The exception called for a conversation with one family, not stricter rules for everyone.
11. **One carrier was lost:** a ring sling lent at a tabling event without contact information never came back. That's one lost carrier in 488 checkouts.
12. **What to bring to meetups:** the 30 most-borrowed carriers covered 57% of all checkouts.

That last one is the one I wish I'd used. I brought the entire library to every meetup, and I carted around so much. Bringing the top 30, plus new arrivals and anything requested ahead of time, would have covered most of what families came for.

## What I learned

- **Use the tools you have.** A free form and a spreadsheet ran a library of nearly 100 carriers, run by volunteers. The hard part was designing the process, not the software.
- **Build the policy into the process.** Putting member status on the form meant every volunteer handled fees and memberships the same way, without needing to ask me.
- **Use data to protect people, not to judge them.** The scholarship check measured whether the program was working for families, not whether families deserved help. The late-returns finding pointed to one conversation, not new rules that would have punished everyone.
- **Good data governance is good business.** Limiting who could see what, and using sensitive data only for a stated purpose, built trust with families. That trust kept them coming back, and it made our records easy to defend if we were ever audited.
- **Analysis in your head doesn't scale.** I knew the library well, but nobody else could see what I saw. Writing it down is what turns one person's knowledge into decisions others can make too.

## Then vs. now

```mermaid
flowchart TB
  subgraph then["Then: Google Forms and analysis in my head"]
    direction LR
    A1[Google Form] --> A2[Response sheet] --> A3[Watching it<br/>in my head] --> A4[Decisions<br/>by memory]
  end
  subgraph now["Now: same tools, written down"]
    direction LR
    B1[Google Form<br/>with item dropdown] --> B2[Response sheet] --> B3[Inventory and<br/>analysis tabs] --> B4[Dashboard<br/>and flags]
  end
  then ~~~ now
```

## What I'd do differently today

- **Make the item a dropdown, not free text.** Typed carrier names create duplicates and typos. A dropdown of item IDs fed by the inventory keeps every checkout countable.
- **Track demand, not just checkouts.** A carrier that's always out can't show how many people wanted it. A simple waitlist would show true demand.
- **Write the analysis down from the start.** The flags and findings in this repo are what I was doing mentally. Built into the sheet, any volunteer could have made the same calls.
- **Plan meetup loads from the data.** Bring the carriers that actually get borrowed, and leave the rest at home.
- **Measure each program by its own goal.** Play dates were meant to build connection and fight postpartum isolation, so checkouts were never the right measure. Attendance was. Tracking sign-ins by event, and choosing locations that are easy to get to, would have shown sooner why families weren't coming.
- **Keep it simple on purpose.** I wouldn't move this to custom software. Forms and Sheets fit a volunteer-run nonprofit, and a little structure would have gone a long way.

## If budget weren't a factor

- **RFID tags on every carrier.** My paper tag system was a manual version of RFID. With RFID tags, checkout and check-in would be a scan instead of a form: no typing, no typos, and an instant record of what's out, what's on hold, and what's overdue.

## The biggest thing I'd change: funding

Everyone who ran this library, me included, was an unpaid volunteer. It wasn't a small operation. It was real work, every month, for ten years.

At the time, I didn't know grant funding existed for groups like ours. Looking back, that's my biggest regret. Today I'd use this exact data to apply for grants: who we served, how often, how many families joined, and how many volunteer hours each meetup took. That's the evidence funders look for, and it could have paid the people doing the work.

## Related

- [Meetup Operations Tracker](https://github.com/armcclary/meetup-operations-tracker): how every meetup ran, from sign-in and staffing to volunteer training.
- [International Babywearing Week](https://github.com/armcclary/meetup-operations-tracker#our-biggest-event-international-babywearing-week): how our biggest event of the year ran, and how it helped pay for new carriers.
- [Matching Dashboard](https://github.com/armcclary/matching-dashboard-2021): a different kind of project, a team performance dashboard I first built in Excel in 2021.
- [Marketing Dashboard](https://github.com/armcclary/marketing-dashboard-2021): connecting web, email, and booking data with fuzzy matching, recreated with sample data.

## Files

- `Lending_Library_Tracker.xlsx`: the workbook. It's all formulas and standard charts, so it opens in desktop Excel, Excel for the web, or Google Sheets.
- `dashboard_preview.png`: a screenshot of the Dashboard tab.
- `lending-agreement.md`: the lending agreement every borrower signed.

## About

Built by **Amanda McClary** ([LinkedIn](https://www.linkedin.com/in/amanda-mcclary/) · [GitHub](https://github.com/armcclary) · [Tableau Public](https://public.tableau.com/app/profile/amanda.mcclary/vizzes)).
