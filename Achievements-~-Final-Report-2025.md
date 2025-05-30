# Final Report
## Design and Implementation

### Frontend design

The frontend implementation includes HTML, javascript and css.
**User Profile Display**
- Displays first letter fallback of user's name
- Includes user stats and join date
- Shows overall achievement progress bar

**Achievement Organization**
- Groups achievements by game in cards
- Uses colored trophy icons for rarity levels
- Shows completion percentage for each achievement
- Displays status: not started, in progress, completed

**Navigation Structure**
- Tab system for "All Games" and "Pinned Achievements"
- Recent achievements section shows latest unlocks

**Interactive Elements**
- Search box filters games and achievements in real-time
- Pin buttons let users bookmark favorite achievements
- Expand buttons reveal full descriptions for long text
- Progress bars show animated completion percentages

### Backend Logic

The backend handles user data and achievement tracking through Django views.

**User Profile and Achievement Processing**
- Generates complete user profile pages with all achievement data
- Processes raw achievement data and adds display-ready information
- Calculates progress percentages and completion statistics for games
- Handles viewing your own profile or other users' profiles
- Manages avatar display, join dates, and overall user statistics

**Pin System Management**  
- Handles AJAX requests to toggle achievement pins on and off
- Creates or updates database records when users pin achievements
- Returns JSON responses to update the frontend display
- Achievements can be pinned from the pinned window or from general achievements collected window

**Recent Achievement Tracking**
- Gets the most recent achievements for any user
- Limits results to show only the latest unlocks
- Fetches data with proper date ordering
- Displays achievement names and how recently the user obtained said achievement (e.g. “2 weeks ago” instead of the actual date)


## Next Steps
Future Features
Achievement view button to redirect to the achievements page
Real push notifications
Be able to see friends' achievement pages 
Display user profile images instead of initials
