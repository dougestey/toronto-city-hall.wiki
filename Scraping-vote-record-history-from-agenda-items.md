This is something we're going to have to do manually to get the proper data for councilmatic (which I would like to link out to as part of the deep-dive on agenda items).

Here is an agenda item page which has been brought up in two sessions and has some votes:

http://app.toronto.ca/tmmis/viewAgendaItemHistory.do?item=2016.LS9.4

Parsing one of the script tags on that page allows us the find the two hidden urls for the versions:

http://app.toronto.ca/tmmis/viewAgendaItemDetails.do?function=getMinutesItemPreview&agendaItemId=62402
http://app.toronto.ca/tmmis/viewAgendaItemDetails.do?function=getCouncilMinutesItemPreview&agendaItemId=62715

This xpath (testable in chrome console), returns a node for each table with vote results:

    $x('//table[@class="renderVoteTable"]')

From there, these are xpaths for interesting fields

| field | example | xpath |
|-------|---------|-------|
| vote descriptions (array) | `2 - Motion to Adopt Item as Amended moved by Councillor Jim Karygiannis (Carried)` (one array item) | `//table[@class="renderVoteTable"]/../i[*]` |
| vote type | `(Amend Item)` | `//table[@class="renderVoteTable"]/tbody/tr[1]/td[1]/font[2]/text()` |
| vote date | `Jan-22-2016` or `Jan-22-2016 3:20 PM` | `//table[@class="renderVoteTable"]/tbody/tr[1]/td[2]//font/text()` |
| result data | `esult: Carried	Majority Required` | `//table[@class="renderVoteTable"]/tbody/tr[2]//table//tr[1]` |
| yes data | `Yes: 4	Glenn De Baeremaeker, Jim Karygiannis, Giorgio Mammoliti, Cesar Palacio (Chair)` | `//table[@class="renderVoteTable"]/tbody/tr[2]//table//tr[2]` |
| no data | `No: 1	Josh Matlow ` | `//table[@class="renderVoteTable"]/tbody/tr[2]//table//tr[3]` |
| absent data | `Absent: 1	Frank Di Giorgio ` | `//table[@class="renderVoteTable"]/tbody/tr[2]//table//tr[4]` |

Actually, a better point of orientation is probably the table containing the "Motions" section, as this is the section in which the vote data lives:

    $x('./tbody/tr[2]/td/font/i', $x('//table[.//font[@face="Arial" and @size=3]/b[contains(text(), "Motions")]]')[0])