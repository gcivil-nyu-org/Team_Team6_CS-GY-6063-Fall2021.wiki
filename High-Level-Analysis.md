![High Level Analysis Diagram](https://raw.githubusercontent.com/gcivil-nyu-org/Team_Team6_CS-GY-6063-Fall2021/develop/images/high_level_analysis_diagram.png)

# User Personas

## Administrators 
Administrators, for our application, are users with the highest level of access to the overall system and database. These are users importing, maintaining and curating the database of locations that can be accessed to create Days from, the Days themselves, and finally other users present within the system. Administrators need to have access to user management privileges and internal control privileges. 

## Explorers and Creators
At the broadest level, for our application, users are individuals seeking to explore NYC through contextually linked locations that have been collected into “Days”. These are people who want to explore new itineraries summarizing Day plans aimed at introducing activities and locations that link together based on user recommendation and curation. All users must be able to register accounts on our platform, log into their accounts and manage their information.

Users can be further subdivided between “Day explorers” and “Day creators”, or users accessing pre-created “Days” to find new spots and experiences in NYC, and users accessing our site to plan out a new Day, and then contribute that itinerary back into our database. We expect overlap between these user groups as explorers discover their own preferred spots in NYC and contribute personal “Days” back into the application. While explorers and creators may preferentially use some features over others depending on what they value more from the service, these accounts will have the same group of privileges and features provided.

### Explorers
Explorers may be the largest subset of our users, and they largely create the community of active users. They are the content consumer. In our vision, they are residents who have lived in NYU for a substantial amount of time. They don't like the massive low-quality content on Google Map and instead seek a high-quality life experience. This is why they use our service. They look forward to many localized experience-centric Days.

### Creators
Day Creators are providers of high-quality content in the community. We imagine that they love life and photography and are very happy to share their excellent experiences to for the benefit of others. While they provide content, they can also get a share of the platform. Our platform generally encourages non-profitable-based experience sharing. But it cannot be ruled out that many people will publish content on our platform for profit.


## Venues
We also recognize another class of users in venue stakeholders who may want to review ‘Days' that feature their location, and potentially sponsor ‘Days’ featuring their business to be preferentially suggested to Day explorers. Since our application focuses on contextually linking locations, venue stakeholders may want to collaborate with other stakeholders who feature heavily in shared Days. These users will require another class of accounts with distinct privileges and features provided, but will still require baseline registration, and account management privileges. 


# Epics

## Administrator - Location Import
Administrator - Location/Days Management
Administrators will need access to an import interface to add new locations/venues to the database - this is specifically referring to entries for locations that can be combined by users to generate their “Days”. Alternatively, if we can rely exclusively on external APIs, administrators will just need some way to maintain and control this central locations database.

* As an administrator, I want access privileges over location entries.
* As an administrator, I want access privileges over Days entries.
* As an administrator, I want to modify new locations as they become relevant to the application.
* As an administrator, I want to remove locations as they become obsolete.
* As an administrator, I want to remove Days if required by our terms of service.


## Administrator - User Management
Users can lock themselves out of accounts, can create bad content, or do any number of things that may require admin intervention.  We need an admin-only page where users (and their posted content) can be overridden or deleted.

* As an administrator, I want to add/delete Days created by non-admin users if our terms of service dictate this is required.
* As an administrator, I want to manage contextual tags on itineraries created by non-admin  users.
* As an administrator, I want to manage contextual tags on locations left by non-admin  users.
* As an administrator, I want to be able to restrict or restore user access according to our terms of service.


## Explorers, Creators, and Venues - Account Creation and Management 
Users can create a new account for themselves, or log in to an existing account.  As a stretch goal, Venue Stakeholders can do the same.  (perhaps regular users can claim a stake in venues?)
* As a user, I want to be able to create a unique Internet Identity with no conflict with other users.
* As a user, My personal information should be encrypted and cannot be accessed by unauthorized users on the public internet.
* As a user, I don't have to switch between Creator and Explorer roles.
* As a user, I want to restore my browsing progress so that I can restore my progress after I log in again.
* As a user, I want to be able to upload pictures for my profile.
* As a new user of the app, I want to be able to use my Google/Facebook/Instagram Account to log in. So I don’t have to create a new account.
* As a user, I want to have a profile page to see all personal information, created Days, and saved public Days.
* As a user, I want to link my account with an email address/phone number as a secured method or verification method of login.



## Creators - “Day” Creation
Users interacting with the application to create “Days” will need a set of features to facilitate this. For example, users need to be able to search for supported locations, and string them together into sequential itineraries. We also need to ensure that these can be saved, tagged, modified etc. Users would benefit from having additional locations suggested to their Day creation process based on tags already present for locations in the Day they are in the process of generating.

* As a Day creator, I want to create an itinerary for a Day by combining locations.
* As a Day creator, I want to access a list of locations available on the site.
* As a Day creator, I want to visualize the Day that I am creating.
* As a Day creator, I want to refine my location searches by context tags.
* As a Day creator, I want locations referred to me based on tags for locations already present in the Day I am making.
* As a Day creator, I want to add contextual tags to the overall Day I create.
* As a Day creator, I want to add contextual tags to locations as I access them for my Days.
* As a Day creator, I want to collaborate with my friends when planning out Days.
* As a Day creator, I want to share Days with my friends after I have created them.

## Explorers - “Day” Exploration
Users that primarily use the application for discovery will access a page where they can search for existing “Days”, clarify searches by contextual tags on the “Days”, and have access to a survey for direct “Day” suggestions. “Days” must be flexible in that they can be saved for later once found, rated or tagged with more context, duplicated and modified etc. 


* As a Day explorer, I want to access existing “Days” created by other users.
* As a Day explorer, I want existing “Days” sorted and displayed to me.
* As a Day explorer, I want to refine my search for existing “Days”.
* As a Day explorer, I want to add new tags to existing “Days” I complete.
* As a Day explorer, I want to record “Days” I’ve already done to track my interactions.
* As a Day explorer, I want to copy existing “Days” in case I want to create my own versions.
* As a Day explorer, I want a suggestion mechanism when I don’t feel like directly exploring the database of Days. 


## Venues - Location/Collaboration Management
Users that primarily use the application to keep track of their locations will access a page where they can search for existing “Days” that feature their venue and identify other venues that are often featured in common with them. 


* As a venue manager, I want to access a summary of “Days” featuring my location.
* As a venue manager, I want to see other locations that are featured in common with me.
* As a venue manager, I want to contact other venue managers for locations that are featured in common with me.
* As a venue manager, I want to boost my location’s suggestion rate during Day creation.
* As a venue manager, I want to boost Days that feature my location during Day discovery.

