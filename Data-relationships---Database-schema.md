A proposed database / Django app design / API endpoint schema

## Overview

### Goals

The goal is to make a modular data architecture such that meaningful, self-contained apps containing subsets of data can be defined, and the interactions across the apps can be simple, minimal, and meaningful.

Each app should expose data feeds limited to that app's scope. For higher-level feeds, such as disclosure information, information across multiple apps is combined. Such an app need not store any data of it's own.

### Schema / apps

Below, there are five apps:
* [`locality`](#locality-app) - different ways to reference localities (cities, states, jurisdictions)
* [`ballot`](#ballot-app) - generic balloting definition for Y/N and multiple-choice ballots (including elections); uses `locality` app
* [`candidate`](#candidate-app) - metadata about ballot measures that are *elections*, ballot measure choices that are *candidates*; uses `locality` and `ballot` apps
* [`contributions`](#contributions-app) - raw data for political contributions from committees. This is where most of the back-end work is; uses `locality` and `ballot` apps
* [`disclosure`](#disclosure-app) - feeds for querying contribution data by locality, candidate, ballot, etc. This is what the front-end folks will care most about, but will be easy for the back-end folks; uses `locality`, `ballot`, `candidate`, and `contributions` apps

Some key ideas:
* `disclosure` contains no data; it just `JOIN`s data from other apps and exposes the most important feeds for our app.
* `ballot` is generic for any multiple-choice ballot measure, including elections for offices. This makes connecting money to candidates and any other ballot measure simple.
* There are many ways to query data based on `locality`. `locality:Jurisdiction` contains `fips_id`, and so is the core linkage system there. Anything else (zip codes, cities, counties, "combined statistical areas" will need to resolve to `fips_id`s

Looking forward:
* This modular structure may work well with abstracting out components, like:
   * An app (or set of apps) to implement a Django back-end for the [Voting Information Project Specification](https://vip-specification.readthedocs.org/en/vip5/csv/index.html) or [OpenCivicData / Popolo Project](https://github.com/opencivicdata/python-opencivicdata-django) and [Google Civic Information](https://developers.google.com/civic-information/) - having to do with ballots and elections.
   * An app (or set of apps) that could be shared with the [OpenFEC](https://api.open.fec.gov/developers/) API and [existing tools](https://github.com/18F/openFEC)

Additional apps (for completion, not listed below):
* `netfile_raw` - would be great to pull this out (like `calaccess_raw`) as a separate project later; if we can make it a clean, independent Django app now, it would be easy to do so in the future!
* `zipcode_metro` - again, this could be it's own separate project if we like--perhaps abstract out parts of `locality` above to make a reusable component for CSA/PSA.


## Proposed Apps and their feeds/models


### `locality` app

Different ways to reference localities (precinct, city, county, state, as well as jurisdiction, etc)

Dependencies: None

#### Feeds
* [`/location/<type>/:locality_id`](http://admin.caciviclab.org/docs/#!/locations/get) - get detailed information about a locality
* `/locations/inside/<type>/:locality_id` - get all locations (zip, city, etc) found *within* a given locality
* [`/search/<type>/?q=?`](http://admin.caciviclab.org/docs/#!/search/get) ([Mockup 7](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure.jpeg)) - return all localities of the given type (default: fips)

#### Data tables

*Locality* - Generic table capable to hold every type of "thing", and give it a unique ID
* ID
* LocalityType - type (City, State, etc)
* LocalityID - foreign key (based on type)

*Precinct* - smallest unit, corresponds to voting area (where do we get these? are they in the data?)
* Name
* Number
* City:ID
* County:ID
* State:ID
* FIPS_ID?
* Locality:ID

*ZipCode* - 41,865 of 'em
* ZipCode
* City:ID
* County:ID
* Locality:ID

*City*
* ID
* Name
* County:ID
* State:ID
* FIPS_ID
* Locality:ID

*County*
* ID
* Name
* State:ID
* FIPS_ID
* Locality:ID

*State*
* ID (FIPS ID)
* Name
* Locality:ID

*Jurisdiction* - Represents a jurisdiction under the state level, could be county, city, maybe other things (township, borough, region, etc.)
* ID
* Name
* Type
* TypeID - City:ID, County:ID, etc. (based on Type)
* Locality:ID

*PSA* - [Primary Statistical Area](https://en.wikipedia.org/wiki/United_States_primary_statistical_area#/media/File:Combined_statistical_areas_of_the_United_States_and_Puerto_Rico_2013.gif) - 572 of 'em, nice way to aggregate data.
* ID
* Name
* ZipCode
* Locality:ID

***

### `ballot` app

Generic balloting definition for Y/N and multiple-choice ballots, including elections

Dependencies: `localities`

#### Feeds

* `/ballot/:ballot_id` - raw ballot info, plus all ballot measures (and choices?)
* `/ballot/measure/:ballot_measure_id` ([Mockup 3](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%205.jpeg)) - ballot measure info & choices

#### Data tables

*Ballot/Vote/Contest* - A voter's ballot, containing all the BallotItems that the voter will vote on in the voting booth on an election day.
* Locality:ID
* Date

*[BallotMeasure](https://en.wikipedia.org/wiki/Initiatives_and_referendums_in_the_United_States#Types_of_initiatives_and_referendums)* also called contest, initiative, referendum, proposition; a single item on the ballot.
+ ID
+ Ballot:ID
+ Text

*BallotMeasureChoice* (if ballot measure is binary, you'll have two. You should never have more than one)
+ ID
+ BallotMeasure:ID
+ Text
+ Pro_statement
+ Con_statement

***

### `candidate` app

Metadata about ballot measures representing elections

Dependencies: `locality`, `ballot`

#### Feeds
* `/candidates/ballot/:ballot_id` - all candidate info for a specific ballot
* `/candidates/measure/:ballot_measure_id` - all candidate info for a specific office
* `/candidate/:candidate_id` - detailed information on candidate (party, location, history of running for office)
* `/election/:ballot_id` - all info related to a specific election
* [`/elections/<type>/:locality_id/`](http://admin.caciviclab.org/docs/#!/elections/list) - find all elections in a specific locality (jurisdiction, city, state, PSA, etc.)

#### Data tables

*Person*
* ID
* Name
* PartyAffiliation:ID
* Locality:ID
* Contact info

*Candidate*
* ID
* Person:ID
* Office:ID
* BallotMeasureChoice:ID (gives jurisdiction)

*Office*
* ID
* Locality:ID
* Other data

*[Election](https://en.wikipedia.org/wiki/Election)* - 
* ID
* Office:ID
* BallotMeasureChoice:ID


***

### `contributions` app

Raw data for political contributions. This is where most of the back-end work is.

Dependencies: `locality`, `ballot`

#### Feeds

* `/contributions/measure/:ballot_measure_id` - all contributions (support&oppose) for all choices in a given ballot measure
* `/contributions/choice/:ballot_measure_choice_id` - all contributions (support&oppose) for a single choice in a given ballot measure
* `/contributions/committee/:committee_id` - all contributions ever made by a specific committee.
* `/committee/:committee_id` - metadata (name, etc) about committee

#### Data tables

*Forms*
* ID
* Type (city/county/state)

*Committee*
* ID
* Name
* Jurisdiction:ID (can be null)
* Contact Info

*Contributor*
* ID
* Name
* Type (can be individual, committee, company, etc)
* ForeignKey (for entities)

*Contribution*
* Form:ID (needed for purging procedure)
* PeriodStart (start date of contribution period during which this was received)
* PeriodEnd
* Amount
* Committee:ID
* BallotMeasure:ID (refers to jurisdiction)
* BallotMeasureChoice:ID (can be null for binary)
* Support/Oppose
* Contributor:ID

*ReportingPeriod*
* Ballot:ID (refers to jurisdiction)
* PeriodStart
* PeriodEnd

***

### `disclosure` app

Feeds for querying contribution data by locality, candidate, ballot, etc. This is what the front-end folks will care most about, but will be easy for the back-end folks.

Dependencies: `locality`, `ballot`, `candidate`, `contributions`, `calaccess_raw`, `netfile_raw`

#### Feeds

* `/city/:city_id` ([Mockup 5](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%204.jpeg)) - returns city name, high-level totals of money within the city's election.
* `/city/:city_id/ballot` ([Front-end issue #25](https://github.com/caciviclab/disclosure-backend/issues/25)) - returns the combined contests of all jurisdictions within the city
* `/ballot/:ballot_measure_id` ([Mockup 2](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%206.jpeg), [Mockup 3](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%205.jpeg); [Front-end issue #27](https://github.com/caciviclab/disclosure-backend/issues/27)) - contribution totals and contributors, per referendum
* `/committee/:committee_id` ([Mockup 1](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%207.jpeg)) - Metadata & high-level contribution information (ballot measures, localities, etc)
* `/committee/disclosure/:committee_id` ([Mockup 8](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%208.jpeg)) - Showing contributions to a committee 

#### Additional feeds

Seems this is best handled by another app, combining ballot & locality and independent of funding. Keeping here for the moment, to avoid adding a new app just for this.

* `/nearby-elections/<type>/:locality_id` - ([Mockup 6](https://github.com/caciviclab/disclosure-backend/blob/master/mockups/odca-mobile-09-ballot_measure%202.jpeg); see [Front-end Issue #26](https://github.com/caciviclab/disclosure-backend/issues/26)) - nearby elections (do we need this now?)


#### Data tables

No models.