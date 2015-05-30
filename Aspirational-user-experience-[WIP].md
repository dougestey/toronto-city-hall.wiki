Disclaimer: This is no way reflects the goals of any intervening minimum viable products.

#### Problem summary

Some among us care about our city's politics, but simply don't have the devotion to keep on top of what's going on in city hall in the hopes of finding things relevant to us. That can involve lots of effort, including:

1. tracking meeting schedules,
2. determining when the agendas for upcoming meetings will be released,
3. on release, reading through the dozens of verbose agenda items,
4. reaching out to our representatives before the vote, and then
5. doing due diligence to determine the vote outcome
6. following up with feedback on the vote outcome.

Possible user experience from citizen's POV:

1. **Install** the app.
2. **Collect interest data.**
3. **Notification of upcoming votes.**
4. **Citizen voting.**
5. **Inform elected representative.**
6. **Notification of results.**
7. **Citizen feedback.**
8. **Generate followup report.**

On the server side, the following activities facilitate the above process:

* scraping upcoming agenda items
  * tags for cross-reference with user-interest \*
  * location (eg. ward-specific item in Toronto)
  * summaries of fulltext \*
* scraping final voting records

\* Will likely involve manual effort by administrators. Could be crowd-sourced to passionate users.