The project is mainly composed of the following modules:

##### app
Contains most of the app code, especially the UI but also some unrefactored logic.
Inside the app we have the presentation package which contains all the refactored code and mostly activities, fragments and their presenters.

##### data
This represents the data layer in the clean architecture: logic to retrieve data from the internet, database, filesystem....

##### domain
Domain layer in the clean architecture
Defines interfaces implemented in data
layer between ui and data

##### database
actual logic to actually access the database classes, used by data (or sometimes by ui directly for non refactored classes)

Additionally there are some feature modules which contain all the 3 layers: data/domain/presentation for that feature component:

##### offlinemaps
Contains logic for using the maps in the app for viewing datapoints and creating and viewing geoshapes. Should be called `flowmaps` or something like that, as this is for offline an online maps. This module uses mapbox library to display maps.

##### walkthrough
Contains the classes which display the walkthrough or the UI displayed when the app is first started, the first time the user sees it. This module can be removed and/or may often change since we add to walkthrough information about new features in the app.

##### uicomponents
Contains common classes and resources that could be used by several modules: strings, styles, utility classes