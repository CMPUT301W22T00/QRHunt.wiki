# Welcome to the QRHunt wiki!

[Problem Specs](https://eclass.srv.ualberta.ca/mod/page/view.php?id=5825439) [eclass]

## Team Members
- [Kezziah Ayuno](https://github.com/kezzayuno)
- [Matt Marcus](https://github.com/Mattwmaster58)
- [Alinn Martinez](https://github.com/QueenBeta)
- [Anya Hanatuke](https://github.com/ahanatuke)
- [Omar Niazie](https://github.com/niazieo)
- [Allan Ma](https://github.com/Holy-Hero)

## Project 1 Deliverables
- [Team](https://github.com/CMPUT301W22T00/QRHunt/blob/main/doc/team.txt)

## Project 2 Deliverables
- [Product BackLog](https://github.com/CMPUT301W22T00/QRHunt/projects/1)
- [Storyboard Sequences](https://github.com/CMPUT301W22T00/QRHunt/wiki/Storyboard-Sequences)
- [User Interface Mockups](https://github.com/CMPUT301W22T00/QRHunt/wiki/User-Interface-Mockups)
- [Object-Oriented Analysis](https://github.com/CMPUT301W22T00/QRHunt/wiki/Object-Oriented-Analysis)
- [User Stories](https://github.com/CMPUT301W22T00/QRHunt/wiki/User-Stories)

## Project 3 Deliverables
- [UML](https://github.com/CMPUT301W22T00/QRHunt/wiki/UML)

## Project 4 Deliverables

#### [Presentation link](https://www.canva.com/design/DAE722J89nU/25JfaLgHAB0Wd-1wys88aQ/edit?utm_content=DAE722J89nU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

#### [Full Demo Video](https://www.youtube.com/watch?v=hIklH-_8Q9I)

## Unresolved Issues & Notes

#### Loading Delays
- Map loads slowly for some users. Sometimes recentre button needs to be click to load map or user has to zoom out really far.
- Score takes a while to update on the app UI and so does the QR library if a new QR is added. Switching between the activities forces the update to appear.
- Comments take a moment to load.
- Leaderboard takes a moment to load and the rankings and values take a while to update.

#### JavaDocs
- They don't generate; this seems like it's a bug in one of the recent patches for Android Studio. So it's not an error in our code.

#### Bottom Navigation
- Doesn't carry to all activates; wouldn't function in other activities.

#### Top Navigation
- Search icon and functionality wasn't continued to map fragment due to functionality issues.

#### Leaderboard
- Admin actions are not available through the leaderboard. Couldn't pass the entire player object to check if admin.

#### Map
- QR pin callout doesn't close when you tap on a different pin or tap outside the pin.

#### Search 
- Is currently case sensitive.

#### Player
 - In theory, QrLibrary is _perfectly_ serializable. The android runtime disagrees. We're leaving it this way for now because confusingly, everything seems to work.

#### playableQrCode
- The class is transient → will not be serialized.

#### qrCodeProcessor
- Hacky way to get location not to be null. Apparently just requesting it is not enough to get the location manager working even if we never care about the result, will be messed up if it breaks in the future. We may need to implement more of LocationCallback but it's working now.        https://stackoverflow.com/questions/29441384/fusedlocationapi-getlastlocation-always-null/29854418#29854418
