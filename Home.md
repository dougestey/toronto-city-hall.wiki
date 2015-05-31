## Aspirational user experience [WIP]

Disclaimer: This is no way reflects the goals of any intervening minimum viable products.

#### Problem summary

Some among us care about our city's politics, but simply don't have the devotion to keep on top of what's going on in city hall in the hopes of finding things relevant to us. That can involve lots of effort, including:

1. tracking meeting schedules,
2. determining when the agendas for upcoming meetings will be released,
3. on release, reading through the dozens of verbose agenda items,
4. reaching out to our representatives before the vote, and then
5. doing due diligence to determine the vote outcome
6. following up with feedback on the vote outcome.

#### User flow

Possible user experience from citizen's POV:

1. **Install** the app.
2. **Collect interest data.**
3. **Notification of upcoming votes.** When upcoming agendas are published, use the user's data to inform them of items that might be of interest. (eg. _"You have 3 new city hall votes!"_)
4. **Citizen voting.** Use a Tinder-like interface to vote YES or NO on summarized agenda items.
5. **Inform elected representative.** (eg. _"85% of your voters say YES. Click here for demographic breakdown."_)
6. **Notification of results.** Let citizens know how their representatives voted on the items that they themselves took the time to provide input on.
7. **Citizen feedback.** Optional. Allow citizens the opportunity to express their feelings about the final vote results. (eg. _"How disappointed/satisfied are you with the vote on this item? 1 2 3 4 5"_)
8. **Generate followup report.** Results available publicly. This particularly helps representatives understand how strongly voters feel on specific issues, in regards to their being listened to or ignored.

On the server side, the following activities facilitate the above process:

* scraping upcoming agenda items
  * tags for cross-reference with user-interest \*
  * location (eg. ward-specific item in Toronto)
  * summaries of fulltext \*
* scraping final voting records

#### Tentative Goals

* The target users are engaged citizens. Many open government tools have found a niche targeting communicators and aggregators (journalists, bloggers, policy wonks, etc.), but we are explicitly targeting "normal" people.
* We are attempting engagement, not simply notification. Actions should feel tangible. You provide input, and it's later framed as either "they listened to you" or "you were ignored", thereby making it feel participatory. The end goal is not a "sign up for notifications" system, but a "provide feedback and understand if you've heard" system.

#### Ideas

* Unique URLs for reports emailed to councillors, so that we essentially get a "read receipt" and can tell citizens whether their representatives are even reading their input. From the representatives POV, it creates a bit of a "damned if you do, damned if you don't" situation around accessing the reports :)

\* Will likely involve manual effort by administrators. Could be crowd-sourced to passionate users.