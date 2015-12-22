(Almost) everything you need to know about campaign finance data in California.

## Types of Committees

* **Candidate's official committee** - Each candidate has one bank account where money can be spent for a campaign. Even money from the candidates themselves must be contributed into this bank account before being spent.

* **Political Action Committee** - Independent organizations, either in support of or opposed to particular candidates, can accept contributions to spend on a campaign. These organizations can be short-lived and specific to particular campaigns, but must declare a candidate affiliation (and whether supporting or opposing).

* **Independent contributions** - Third-party organizations can also spend money in support or opposition to candidates.


## Reporting Contributions and Expenditures

***All contributions must be reported publicly.*** However, the timing of what is reported when, and whether data is reported once or multiple times, depends on the specific campaign laws.

Information here was gleaned from the [California Fair Political Practices Commission](http://www.fppc.ca.gov/) [manual for campaign Finance](http://www.fppc.ca.gov/content/dam/fppc/NS-Documents/TAD/Campaign%20Manuals/Final%20Manual%202%20March%202015.pdf) (published in March, 2015) and the [San Diego Ethic Commission](http://www.sandiego.gov/ethics/) [manual for campaigns](http://www.sandiego.gov/ethics/pdf/manuals/candidatemanual_150302.pdf).

Form | Purpose | Polling Frequency | Contribution Level
-----|---------|-------------------|-------------------
460 Schedule A | Monetary contributions to committee | Every 3-6 months | > $100
460 Schedule C | Non-monetary (services/goods) contributions to committee | Every 3-6 months | > $100
497 | Contributions to committee | Within 24 hours | > $1000
496 & Schedule D | Expenditures by any committee outside of their declared campaign | Every 3-6 months | > $100

## Complexities

### Some data overlap in time

Forms 497 and 460 A&C overlap; this requires 497 data to be removed when overlapping 460 data arrives:
  * Items reported via 497 are reported within 24 hours, but are highly incomplete.
  * Items reported via 460 A&C are reported ~every 3 months during a campaign (6 months outside a campaign), but are complete.

### Some data should not be included.

Some items function as "transfers" and should be removed:
  * Items in 496 & 460 Schedule D can go between known entities for/against a campaign.


### Local Laws may complexify reporting.

To add complexity to things, local municipalities can add their own reporting requirements.

For example, during elections, San Diego requires an additional form 497 report, after the final form 460 report in the few days before the election (presumably to account for any last-minute money that may come in, and avoid undisclosed last-minute floods to campaigns). Like other 497 reports, that money will be accounted for in a later form 460 report, but it needs to be published immediately for timely disclosure (and then purged later).


## An example timeline

[to be added by @andrell81]


## Ideas for data tables & data management

Some data can be scraped from [[Netfile/CalAccess data feeds|Campaign Data Formats]], while others must be entered manually.

Data Type | How is Data Entered? | Foreign Keys/Additional Fields
------|----------------------|-------------
Candidates / Ballot measures | Manually | None
Committees | ID & name(s) is found automatically from data feeds; candidate affiliation probably needs to be entered manually. | Candidate_ID
Contributions For | Automatically, from Forms 460 A&C, 497, 496/460D when in support of candidate. | Committee_ID, ReportingPeriod_ID, FormType
Contributions Against | Automatically, from Forms 496/460D when in opposition of candidate. | Committee_ID, Candidate_ID, ReportingPeriod_ID, FormType, support/opposition
Reporting Period | Manually at first (to be able to classify latest 497 data as campaign or not-campaign), then matched by Form 460 data (which specifies start/end period) | None


This could be handled by five tables:
* **Candidates**: ID (arbitrary), Name, Description
* **Committees**: ID (taken from form reports) canonical name (most frequently cited name), and with foreign key to Candidates/ID
* **Committee Aliases**, with Committee_ID, Alias (text), and # times the alias is referenced in the forms.
* **Contributions**, with ID, Committee_ID, Candidate_ID, Support/Opposition, Form, Date Entered, Reporting Period, Amount, Notes
* **ReportingPeriod** (corresponds to non-overlapping form 460 periods): StartDate, EndDate, Purpose (Election vs. Non-Election)

Note that additional fields must be entered, to indicate municipality information. They are excluded here for simplicity's sake.


## Open questions

* Do we want to deal with loans?
* Will there be overlap between NetFile & CalAccess data feeds?
