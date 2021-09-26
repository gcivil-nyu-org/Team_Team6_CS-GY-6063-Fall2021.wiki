# User Personas

## Administrators 
Administrators, for our application, are users with the highest level of access to the overall system and database. These are users importing, maintaining and curating the database of locations that can be accessed to create days from, the days themselves, and finally other users present within the system. Administrators need to have access to user management privileges and internal control privileges. 

## Explorers and Creators
At the broadest level, for our application, users are individuals seeking to explore NYC through contextually linked locations that have been collected into “days”. These are people who want to explore new itineraries summarizing day plans aimed at introducing activities and locations that link together based on user recommendation and curation. All users must be able to register accounts on our platform, log into their accounts and manage their information.

Users can be further subdivided between “day explorers” and “day creators”, or users accessing pre-created “days” to find new spots and experiences in NYC, and users accessing our site to plan out a new day, and then contribute that itinerary back into our database. We expect overlap between these user groups as explorers discover their own preferred spots in NYC and contribute personal “days” back into the application. While explorers and creators may preferentially use some features over others depending on what they value more from the service, these accounts will have the same group of privileges and features provided.

## Venues
We also recognize another class of users in venue stakeholders who may want to review ‘days' that feature their location, and potentially sponsor ‘days’ featuring their business to be preferentially suggested to day explorers. Since our application focuses on contextually linking locations, venue stakeholders may want to collaborate with other stakeholders who feature heavily in shared days. These users will require another class of accounts with distinct privileges and features provided, but will still require baseline registration, and account management privileges. 


# Epics

## Administrator - Location Import
Administrator - Location/Days Management
Administrators will need access to import features to add new locations/venues to the database - this is specifically referring to entries for locations that can be combined by users to generate their “days”. Alternatively, if we can rely exclusively on external APIs, administrators will just need some way to maintain and control this central locations database.

* As an administrator, I want access privileges over location entries.
* As an administrator, I want access privileges over days entries.
* As an administrator, I want to modify new locations as they become relevant to the application.
* As an administrator, I want to remove locations as they become obsolete.
* As an administrator, I want to modify new days as they become relevant to the application.
* As an administrator, I want to remove days as they become obsolete.


## Administrator - User Management
Users can lock themselves out of accounts, can create bad content, or do any number of things that may require admin intervention.  We need an admin-only page where users (and their posted content) can be overridden or deleted.

* As an administrator, I want to add/delete itineraries created by my users.
* As an administrator, I want to manage contextual tags on itineraries created by my users.
* As an administrator, I want to manage contextual tags on locations left by my users.
* As an administrator, I want to be able to restrict or restore user access.


## Account Creation
Users can create a new account for themselves, or log into an existing account.  As a stretch goal, Venue Stakeholders can do the same.  (perhaps regular users can claim stake in venues?)

## “Day” Creation
Users can search for supported locations, and string them together into sequences we’re calling “Days”.  These can be tagged, saved, published, and (perhaps) rated

## “Day” Discovery
Users can search for existing “Days”, by tag/filter/survey.  A found Day can be saved for later, rated, or duplicated and modified (so discovery turns into creation).

## Contribute Stake (Stretch)
A Location Stakeholder can contribute stake to a location.  This includes any of the many possible ways that a person might sponsor a location.  For instance, making a location appear higher in search results, or offering promotions for checking in a location with a QR code.
