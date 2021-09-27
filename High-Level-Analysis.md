![High Level Analysis Diagram](https://raw.githubusercontent.com/gcivil-nyu-org/Team_Team6_CS-GY-6063-Fall2021/develop/images/high_level_analysis_diagram.png)

# User Personas

## Administrators 
Administrators, for our application, are users with the highest level of access to the overall system and database. These are users importing, maintaining and curating the database of locations that can be accessed to create days from, the days themselves, and finally other users present within the system. Administrators need to have access to user management privileges and internal control privileges. 

### Explorers and Creators
At the broadest level, for our application, users are individuals seeking to explore NYC through contextually linked locations that have been collected into “days”. These are people who want to explore new itineraries summarizing day plans aimed at introducing activities and locations that link together based on user recommendation and curation. All users must be able to register accounts on our platform, log into their accounts and manage their information.

Users can be further subdivided between “day explorers” and “day creators”, or users accessing pre-created “days” to find new spots and experiences in NYC, and users accessing our site to plan out a new day, and then contribute that itinerary back into our database. We expect overlap between these user groups as explorers discover their own preferred spots in NYC and contribute personal “days” back into the application. While explorers and creators may preferentially use some features over others depending on what they value more from the service, these accounts will have the same group of privileges and features provided.

### Day Explorers
They are the main group of Application services, and their existence makes the existence of this community meaningful. They are the content consumer. In our vision, they are residents who live in NYU for a long time. They don't like the massive low-quality content on Google Map and instead seek a high-quality life experience. This is why they use our service. At the same time, they look forward to many localized experience-centric “Plans”.
### Day Creators
Day Creators are providers of high-quality content in the community. They love life and photography and are very happy to share their excellent experiences to help others. While they provide content, they can also get a share of the platform. Our platform generally encourages non-profitable-based experience sharing. But it cannot be ruled out that many people will publish content on our platform for profit.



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


## User Account Creation and Management 
Users can create a new account for themselves, or log in to an existing account.  As a stretch goal, Venue Stakeholders can do the same.  (perhaps regular users can claim a stake in venues?)
* As a user, I want to be able to create a unique Internet Identity with no conflict with other users.
* As a user, My personal information should be encrypted and cannot be accessed by unauthorized users on the public internet.
* As a user, I don't have to switch between Creator and viewer roles.
* As a user, I want to restore my browsing progress so that I can restore my progress after I log in again.
* As a user, I want to be able to upload pictures for my profile.
* As a new user of the app, I want to be able to use my Google/Facebook/Instagram Account to log in. So I don’t have to create a new account.
* As a user, I want to have a profile page to see all personal information, created day plans, and saved public day plans.
* As a user, I want to link my account with an email address/phone number as a secured method or verification method of login.





## Users - “Day” Creation
Users interacting with the application to create “days” will need a set of features to facilitate this. For example, users need to be able to search for supported locations, and string them together into sequential itineraries”. We also need to ensure that these can be saved, tagged, modified etc. Users would benefit from having additional locations suggested to their day creation process based on tags already present for locations in the day they are in the process of generating.

* As a day creator, I want to create an itinerary for a day by combining locations.
* As a day creator, I want to access a list of locations available on the site.
* As a day creator, I want to visualize the day that I am creating.
* As a day creator, I want to refine my location searches by context tags.
* As a day creator, I want locations referred to me based on tags for locations already present in the day I am making.
* As a day creator, I want to add contextual tags to the overall day I create.
* As a day creator, I want to add contextual tags to locations as I access them for my days.
* As a day creator, I want to collaborate with my friends when planning out days.
* As a day creator, I want to share days with my friends after I have created them.

## Users - “Day” Exploration
Users that primarily use the application for discovery will access a page where they can search for existing “days”, clarify searches by contextual tags on the “days”, and have access to a survey for direct “day” suggestions. “Days” must be flexible in that they can be saved for later once found, rated or tagged with more context, duplicated and modified etc. 


* As a day explorer, I want to access existing “days” created by other users.
* As a day explorer, I want existing “days” sorted and displayed to me.
* As a day explorer, I want to refine my search for existing “days”.
* As a day explorer, I want to add new tags to existing “days” I complete.
* As a day explorer, I want to record “days” I’ve already done to track my interactions.
* As a day explorer, I want to copy existing “days” in case I want to create my own versions.
* As a day explorer, I want a suggestion mechanism when I don’t feel like directly exploring the database of days. 


## Venues - Location/Collaboration Management
Users that primarily use the application to keep track of their locations will access a page where they can search for existing “days” that feature their venue and identify other venues that are often featured in common with them. 


* As a venue manager, I want to access a summary of “days” featuring my location.
* As a venue manager, I want to see other locations that are featured in common with me.
* As a venue manager, I want to contact other venue managers for locations that are featured in common with me.
* As a venue manager, I want to boost my location’s suggestion rate during day creation.
* As a venue manager, I want to boost days that feature my location during day discovery.

