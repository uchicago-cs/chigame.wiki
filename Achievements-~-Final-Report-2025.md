# Final Report
## Design and Implementation

An achievement is a trophy awarded to the player for their dedication and skills in a game. The achievements feature, which is a completely new feature to Chigame, allows users to earn achievements from games when certain conditions are met. These conditions are set by the game developers. It also allows users to display their achievements on their profiles. Our implementation of achievements features consists of the front-end design (the way achievements are displayed on users’ profiles) and back-end logic (models and views).

## Frontend design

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

## Backend Logic

The backend handles user data and achievement tracking through Django views.

### **Models**

## **Achievement Models Overview**

As part of our contributions to ChiGame, we implemented two primary models to support the achievement system: `Achievement` and `UserAchievement`. These models enable the tracking, customization, and display of player progress across different games.

- **Achievement Model**:  
  Represents an individual achievement that can be earned within a game. Each achievement is associated with a specific game and contains fields such as a name, description, rarity level (e.g., Common, Rare), spoiler flag, and an optional progress threshold. This model supports dynamic achievements and allows for flexible definitions of player milestones.

- **UserAchievement Model**:  
  Tracks a specific user's progress on a given achievement. This includes whether the achievement is pinned, the date it was earned, the last time it was updated, and current progress. It establishes a many-to-one relationship between users and achievements, allowing personalized tracking.

These models rely on existing `User` and `Game` models provided by the user and game teams, respectively, allowing seamless integration with the broader ChiGame ecosystem. Our implementation supports features like filtering achievements by rarity, tracking earned status, and displaying per-user progress.

### `Achievement` Model

```python
class Achievement(models.Model):

    class Rarity(models.IntegerChoices):
        COMMON = 1, 'Common'
        UNCOMMON = 2, 'Uncommon'
        RARE = 3, 'Rare'
        PRECIOUS = 4, 'Precious'

    name = models.TextField()
    description = models.TextField(null=True, blank=True)
    spoiler = models.BooleanField()
    rarity = models.IntegerField(choices=Rarity.choices)
    game = models.ForeignKey(Game, on_delete=models.CASCADE)
    threshold = models.FloatField(null=True, blank=True, default=1)
```

In the `Achievement` model, the `game` attribute relies on the `Game` model.

### `Game` Model (from `games/models.py`)

```python
class Game(models.Model):
    name = models.TextField()
    description = models.TextField()
    year_published = models.IntegerField(null=True, blank=True)
    users = models.ManyToManyField(User, related_name="games", blank=True)
    # etc.
```

### `UserAchievement` Model

```python
class UserAchievement(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    achievement = models.ForeignKey(Achievement, on_delete=models.CASCADE)
    pinned = models.BooleanField()
    date_earned = models.DateTimeField()
    last_updated = models.DateTimeField(null=True, blank=True)
    progress = models.FloatField(null=True, blank=True, default=1)

    class Meta:
        unique_together = (("user", "achievement"),)
```

The `UserAchievement` attribute `user` relies on the `User` model.

### `User` Model (from `users/models.py`)

```python
class User(AbstractUser):
    name = models.CharField(_("Name of User"), blank=True, max_length=255)
    first_name = None  # type: ignore
    last_name = None   # type: ignore
    email = models.EmailField(_("email address"), unique=True)
    # etc.
```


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
