# Objective
RapidCast is podcast browser app that is perfect for people that want to be productive and engaged while on-the-go. It utilizes a quick and easy to use User Interface and provides the user podcasts personalized to their specific interests.

##IMPORTANT NOTE
I may decide to go with ONE specific category of podcasts and focus on that instead of attempting to appeal to all categories and their audiences.

# Audience
RapidCast is great for anyone that loves listening to podcasts on their smartphone, so the targeted age range would most likely young adults and up. Since podcasts cover a massive range of topics, (technology, politics, etc) there is definitely something out there for everyone. People can spend as little or as much time as they want to keep themselves busy, but RapidCast shines when the user is on the go. They won't need any disposable income at all since pretty much all podcast content is free. They can use the app wherever they have access to WiFi/Data, and can also download podcasts ahead of time for situations where they don't have online access.

# Experience 
In order to truly highlight the beauty behind RapidCast, it would be best to put oneself in the shoes of Jerry, a guy in a rush who is getting ready for his morning commute. Jerry doesn't like using the radio because of various reasons. (commercials, not his taste in music, discussions he's not interested in, etc) To solve this issue of boredom, he opens RapidCast, and with the tap of the "RapidCast" button, one of his favorite podcasts (i.e. a weekly podcast that discusses the newest technology) begins to play. What would have been a boring commute turned into an interesting one. RapidCast allowed him to be productive and interested with the tap of a button.

Why choose RapidCast: Keep yourself engaged while on-the-go with podcasts that talk about topics you love.
What you do on RapidCast: 
- If in a hurry, click the "RapidCast" button to get going (requires little user interaction, easy to use, etc) --> 
- (NOTE: POSSIBLY PAST SCOPE OF SUMMER ACADEMY) If you have time, you can stroll through the nice UI similar to other podcast browsing apps that allows you to discover/browse podcasts and channels, access saved podcasts, download podcasts for later when you may not have online access, and other features.

## Similar Apps:
- Overcast
- Podcasts (native iOS app)
- DownCast
- Pocket Casts
- InstaCast (recently discontinued)

# Technical
## External Services
In order to actually access the iTunes podcast content, I would need to utilize the iTunes Search API. Hopefully the Search API allows for categorization functionality, so that the user can easily access podcasts based on their interests (which is one of the main features of the RapidCast)
## Screens
- Login Screen (Self explanatory)
   - If first time user, allow user to choose categories of interest --> create smart playlists
   - Login Help Screens (Sign Up, Forgot username/password)
   - Quick Access Page (?): Ability to either "RapidCast" (for on the go, quick podcast), //PAST SCOPE: or actual browse, like most podcast browser apps
      - Podcast play screen (ability to pause, play, rewind, fast forward, move through playlist)
      - Podcast Playlist Sreen
      - //PAST SCOPE: Home Screen (maybe utilizes tab bars: browse, featured, search, saved; EACH BEING AN INDIVIDUAL SCREEN)

## View/View Controllers/Classes
### Views
- Login View
- Home View (With Rapid Cast button)
- Podcast Playing View
- Podcast Playlist Table View
- Settings View (Master Detail) --> Breaks down into more detailed Views 

### View Controllers
- Navigation View Controller 
- Home Screen View Controller (for RapidCast button)
- Playlist View Controller
- Podcast Playing View Controller

### Classes
- View Controllers mentioned above
- Parse helper classes (for queries)
- Podcast
- Podcast Table View Cell

## Data Models
- User
- Podcast
- Station
- Playlist

# MVP Milestones (Needs MUCH improvement)
## Week 4 
- ADD: Be more comprehensive
- Work on layout and design
- Set up Parse Backend 
- Login Screen
- Figure out how to use iTunes Search API

## Week 5 
- Create podcast listening view/view controller (pausing, playing, etc)
- Get some user testing done with this ^
- Utilize iTunes Search API to create [almost a database] of podcasts 
- Work on making sure the categorization is organized and accurate

## Week 6
- Utilize iTunes Search API to create [almost a database] of podcasts (continuation)
- Work on making sure the categorization is organized and accurate (continuation)
- Work on creating the "RapidCast" button functionality
- Work on the playlist creation, and table view of podcasts in this playlist
- Conduct user testing 

## Week 7
- Conduct more user testing
- Work on making the playlist creation accurate
- Improve the UI: easy and simple to use appeal
- More user testing and improvements

## Week 8
- MORE user testing
- Polishing: UI, functionality, backend
