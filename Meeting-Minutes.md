# **Meet 0**

Date: 2022-01-14

Total Time: 1hr 15minutes 

Start Call: 2PM MST

Attendance: 
- Matt Marcus
- Alinn Martinez
- Kezziah Ayuno 
- Anya Hanatuke 
- Omar Niazie
- Allan Ma

Agenda: 
- Division of tasks 
- Creating product backlog 
- Interface mockups planning 
- Storyboard mockups planning 
- UML diagrams
- Object-Oriented Analysis 

Meeting Notes:

NA

Overview: 
- Discussed division of tasks
- Discussed deliverables

Division of Tasks: 
 - Split by Project # assignments 

Interface Mockups (aim is to create one draft to work off of) 
  - Ideas
    - Starting screen w/ logo 
    - Bottom-sheet format 
    - Opens to camera to immediately scan a QR code 
    - Navigation -- swipeable feature 
    - Theme: black and white with blue accent
    - Style: Modern
  - Layout 
    -  Camera UI 
    -  Player Profile UI 
      - Username
      - Contacts  
      - QR Library UI 
      - Profile Picture 
      - Rank: Total sum of QR code values 
      - Rank: Most valuable QR code 
      - QR generator for game status  
  - Log-in UI 
    - Prompt for new account or old account 
    - QR code identification 
  - QR Code's information UI 
    - Photo of QR (both in QR code when it is first scanned and also in the QR code library)
    - Comments (show where it is empty versus when it is not empty) (Note: this is QR code once it is saved)
    - Value (both in QR code when it is first scanned and also in the QR code library)
    - Geolocation (show where it is shown versus when it isn't shown) (Note: this is QR code once it is saved) 
    - See who else has scanned it 
  - Search UI
    - Show two choices: Search username (search for a player) or Search for QR code via geolocation 
  -  Ranking Board UI
    - Two types of ranking boards: 
      - Top scores (summed QR code values)
      - Most valuable QR code  
    - Format: Rank Name
  - Settings UI
    - Turn off or on shared contacts 
    - Light and Dark mode (optional) 
    - Change username
    - Generate QR code for profile authentication on a new device 
    - Forget device option 
 - Logo
  - QR code w/ magnifying glass 
  - QR + map  

Additional Notes:
 - QR codes are the "passwords" 

Next Meeting Discussion:
 - Storyboard mockups 
 - Example run-through (partial story form) 
 - UML diagrams 
 - Object-Oriented Analysis  

To do (for next two weeks): 
 - Product Backlog created *.md -- Kezziah 
   - Formatting as *.cvs file(?) -- Matt will confirm 
 - Interface Draft -- Alinn (approximately 7 *.png images)
 - App logo -- Omar, Matt
 - Activity diagrams for a better outline of the project (optional)

# **Meet 1**

Date: 2022-01-28

Total Time: 1hr 44minutes 22seconds 

Start Call: 2PM MST

Attendance: 
- Matt Marcus
- Alinn Martinez
- Kezziah Ayuno
- Anya Hanatuke
- Omar Niazie
- Allan Ma

Agenda: 
- See mockups 
  - Feedback, updates  
  - UI
  - App logo
- See Object-Oriented Analysis (CRC -- https://miro.com/app/board/uXjVOT3X780=/?invite_link_id=60481038617)

Meeting Notes:
- Picking LOGO -- between V9 and V10 (for now V10 is chosen) 
  - LOGO effects put on pause (may not need a loading screen) 
  - App Icon -- LOGO outside (V1, V3)
- Username and password then QR code (Log-In screen) 
- Profile icon -- Default choices (make default icons) 
- Bottom sheet application 
  - Consists of Map icon (Swipe left for map), Camera icon, leaderboard icon, search icon (top of the screen)
- Swiping: 
  - Swipe right profile page 
   - Click Profile Icon (right) to get to Settings on top-right 
   - Profile Icon has the generate QR code (a button in Profile Page) 
    - Every user has a unique QR generate though 
   - Friend’s list implementation 
  - Swipe left for the map 
- Search in setting (TBD) 
- QR codes to generate: User log-in QR code and Connect-With-Friends QR code (unique QRHunt flag to differentiate the QR codes generated)
- Search -- click username of player -- fullscreen of their profile page to see 
  - Search bar, right under search bar is Username and Location choice for type of search
- Viewing Player Profile 
  - Scroll down to see the QR library 
- QR code tiers -- shiny QR code
- QR Library 
  - Photo location/object required? Will email
- Ranking Board 
  - Infinite scroll 
  - Highlight player (YOU) 
  - Search icon to search for players in the ranking board 
- Map
  - Press the QR on map to see its Geolocation and tier icon 
  - Recentering button 
  - How far away it is from our present location 
- Background is opaque 

Overview: 
- Discussing UI mockups 

Additional Notes:

NA

Next Meeting Discussion:
- Default profile icons 
- QR tier icons 
- Updated UI mockups / StoryBoard Mockups 
- Crosscheck deliverables 
- Partial Story Form (run-through) 

To do (for next two weeks): 
- Feb 7, 2022 -- Updated Mockups and StoryBoard finished and reviewed (Alinn)
- Feb 8, 2022 (or earlier) -- CRC first draft finished (Matt)
  - Follow-up review from Anya and Allan 
  - UML diagram(s) created based on CRC diagram (KC)
   - Will need to be reviewed (Omar)
- Feb 10, 2022 -- Check over Product Backlog for any updates 
- Feb 11, 2022 -- Look over deliverables then send off (if no revisions are made) 

# **Meet 2**

Date: 2022-02-11 

Total Time: 2hrs 2mins

Start Call: 6PM MST

Attendance: 
- Matt Marcus
- Alinn Martinez
- Kezziah Ayuno
- Anya Hanatuke
- Omar Niazie
- Allan Ma

Agenda: 
- Discussing StoryBoarding / UI Mockups (Finalization) 
- Cross-referencing User Stories to CRC Cards
- Cross-referencing User Stories to Issues
- Discussion of Tool Use

Meeting Notes:
- Finalized CRC Cards by cross-referencing it to the User Stories 
- Finalized cross-referencing for User Stories to Issues 
- Asked about how to define “unique QR code” (KC)

Overview: 

Additional Notes:
- Continuous update of backlog when needed 
- Continuous Update of mockups and storyboards when needed 

Next Meeting Discussion:
- TA feedback 
- UML Diagram(s)
- Code Base Prototype Planning
- Planning Test Cases
- Sprint Planning Reviews 

To do (for next two weeks): 
- Allan -- Uploads CRC (*.png) cards to Wiki
- Anya -- Cross-reference User Stories  to First Final Draft (Mockup / Sequences)
- Allan -- Cross-reference User Stories to second/third Final Draft (Mockup / Sequences)
- Omar -- Cross-reference User Stories to second/third Final Draft (Mockup / Sequences)
- Kezziah -- UML Diagrams 
- Addressing Feedback from TA (once it arrives)
- Code Base Prototype Planning (should have half of the requirements, tangible to the user, source code in repo)
- Planning Test Cases
- Sprint Planning and Reviews -- maintaining record of what user stories are planned for each weekly sprint at its start (who is working on them)

# **Meet 3**

Date: 2022-03-18 

Total Time: 4hrs

Start Call: 3PM MST

Attendance: 
- Matt Marcus
- Alinn Martinez
- Kezziah Ayuno
- Anya Hanatuke
- Omar Niazie
- Allan Ma

Agenda: 
- Round updates 
- Review of database
- Review UML
- UI & Storyboard review/walkthrough
- Plan for the next two weeks 

Meeting Notes:
NA

Overview: 

Additional Notes:
NA

Next Meeting Discussion:
NA

To do (for next two weeks): 
NA

# **Meet 3**

Date: 2022-03-25

Total Time: 1hrs

Start Call: 3PM MST

Attendance: 
- Matt Marcus
- Alinn Martinez
- Kezziah Ayuno
- Anya Hanatuke
- Omar Niazie
- Allan Ma

Agenda: 
- Round updates 
- Reviewed TA feedback
- Plan for the next two weeks 

Meeting Notes:
- Database is pretty much finalized
- Updates every four minutes for the leaderboard
- Small graphical issues (need to get search to work either by enter or some other method) 
- Fix settings UI
- Update UI, Storyboard, Mockups
- Do intent tests, junit, .XML update
- Presentation (get that finished)
- UML update 
- Set up unique username
- Map has distance but still needs call out 
- Scanner needs indicator for scan

Overview: 

Additional Notes:
- Last meeting for the semester!

Next Meeting Discussion:
NA

To do: 
- Search functionality and UI 
- Unique Username in settings
- Leaderboard UI and functionality
- Practice presentation
- Small bugs / Small functionality 
- Clean up code / add documentation 
