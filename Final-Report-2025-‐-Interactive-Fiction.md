Design and Implementation
Overview

Our team was the first to implement the Interactive Fiction (IF) functionality within the ChiGame platform, aimed at supporting creators who use tools like Twine to publish their story-driven, single-player games. The goal was to create a full pipeline—from upload to public play—for showcasing interactive fiction on the platform in a way that preserves the unique traits of IF while staying consistent with the general ChiGame UX/UI principles.

Traditional game submission on ChiGame includes elements like player limits and match mechanics, which are irrelevant for IF titles. Interactive fiction is, by nature, self-paced and single-player, and the design of our components reflects this core distinction. To accommodate this, we built a separate game creation interface specifically for IF games, while integrating the rest of the user experience with shared platform components like genre selection, label tagging, and media upload.
Frontend Implementation
Dedicated IF Game Creation Interface

We created a dedicated view (InteractiveFictionView) and route for IF game creation, supported by a custom Django form and a new HTML template (IF_create_game.html). This form is entirely distinct from the multiplayer or general game submission form and includes only the fields relevant to an interactive fiction experience.

Major sections of the form include:

    Game metadata: Name, Author, Description, Genre, Year Published, Rules
    Media: Cover image upload via a styled drag-and-drop zone
    Game file upload: A .html file exported from Twine
    Optional fields: Content Warnings, Custom Labels, and Rules
    Community features: Toggles for allowing comments and enabling ratings

File Upload System

To simplify the user experience, we implemented two custom file upload zones using drag-and-drop styling:

    Game File Zone: For uploading a Twine-generated .html file (the actual interactive fiction game)
    Cover Image Zone: For uploading a cover image with live preview for user verification

File Validation & Preview:

    JavaScript validates file types before submission
    Image zone accepts only image/* files
    Game upload zone enforces .html extension
    Files are previewed inline: uploaded images as thumbnails, HTML file names with deselect/replace options
    Preview Game button powered by the JavaScript FileReader API allows creators to open a local preview of their Twine file in a new tab before submission

Dynamic Label System

We built a dynamic label input section using the Choices.js library that lets creators:

    Select from predefined labels across six categories:
        Tone
        Accessibility
        Language
        Difficulty
        Length
        Release Status
    Add custom labels via input field and "Add Label" button

    Note: The backend does not yet persist these labels as structured data, but the groundwork has been laid for a future Label model. Integration with the platform-wide label system (maintained by the Game Management team) is a clear next step.

Submission Confirmation Modal

We implemented a submission confirmation modal to improve data hygiene and user experience:

    Displays all user inputs in a clean, readable format
    Prevents final submission if required fields are missing (Name, Author, Description, Game File)

Accessibility & UX Features

    Tooltips: Custom help icons next to file upload sections with step-by-step guides for exporting Twine stories as HTML, including links to official Twine documentation
    Character counters: Real-time updates for all text fields with limits, turning red as users approach maximum to reduce frustration and prevent server-side errors

Game Detail Page

Once an IF game is created, it links to an Interactive Fiction Game Detail Page that mirrors the general game detail page with tailored adjustments:

    Replaces "Play Match" and "Join Match" buttons with a "Play Game" button that directly loads the uploaded .html game in a new view
    Displays only relevant IF metadata, omitting multiplayer features (team sizes, match types)
    Maintains consistent ChiGame look and feel while preserving clarity between standard games and IF experiences

Backend Implementation
Model Extension

To support Interactive Fiction on ChiGame, we extended the existing Game model rather than building an entirely new structure:

New fields added:

    twine_file - stores the uploaded Twine HTML game
    genre - game genre classification
    content_sensitivity - content sensitivity flags
    content_warning - content warning text

This approach allows IF games to integrate seamlessly with ChiGame's core features including reviews, favorites, and homepage listings. While we created a subclass called InteractiveFictionGame for future extensibility, we currently use the base Game model to keep the system consistent.
Custom Views

New views specific to IF games:

    IFGameCreateView: Renders custom form for uploading and editing IF game metadata, includes drag-and-drop file uploads and Twine game previewing via FileReader API
    InteractiveFictionDetailView: Dynamically displays correct game detail page based on presence of Twine file, filters out multiplayer elements and highlights IF-specific fields
    UploadFileView: Handles game file uploads independently of form submission for smoother UX

These views are backed by templates that preserve the ChiGame visual identity while removing unnecessary multiplayer elements.
Design Philosophy

Our design choices prioritized consistency and reuse by integrating IF support into existing models and interfaces, while allowing flexibility for future divergence. By building on top of ChiGame's existing architecture, IF games appear alongside traditional games in listings, search, and user dashboards without requiring special routing or filtering logic.
Next Steps
Issues to be Addressed in Backlog

This quarter, we implemented basic functionality for users to upload interactive fiction games. Here are possible next steps to improve user experience and increase functionality:
1. Genre Choice Functionality

Issue: [#1460](https://github.com/orgs/uchicago-cs/projects/2/views/1?filterQuery=interactive&pane=issue&itemId=112152233&issue=uchicago-cs%7Cchigame%7C1460)

The genre dropdown in IF_create_game.html is currently nonfunctional. This requires:

    Creating and populating genre choices
    Integrating as a new model in ChiGame with ManyToMany relationships
    Implementing dropdown functionality for users to assign genres to their games

2. Description Input Bug Fix

Issue: [#1422](https://github.com/orgs/uchicago-cs/projects/2/views/1?filterQuery=interactive&pane=issue&itemId=112138717&issue=uchicago-cs%7Cchigame%7C1422)

Currently, when filling the Create Form, data input is not correctly implemented into the created Game instance. While name and description input is solved in [PR #1581](https://github.com/uchicago-cs/chigame/pull/1581) (not yet pushed), all data points (rules, warnings, etc.) need to be correctly populated when creating a game instance. This edit will be in the UploadFile view.
3. User Stories Update

Issue: [#1497](https://github.com/orgs/uchicago-cs/projects/2/views/1?filterQuery=interactive&pane=issue&itemId=112171985&issue=uchicago-cs%7Cchigame%7C1497)

Current user stories on the ChiGame wiki are outdated and don't reflect current IF functionality. Updated stories could include:

    Current IF creator capabilities
    Potential modifications for SugarCube games
    Possibility for creators to make IF games directly on ChiGame rather than requiring Twine

4. Database Storage Implementation

Issue: [#1197](https://github.com/orgs/uchicago-cs/projects/2/views/1?filterQuery=interactive&pane=issue&itemId=111446767&issue=uchicago-cs%7Cchigame%7C1197)

This involves implementing proper database storage for created games to make them visible to all users by:

    Storing uploaded games in binary format
    Adding uploaded games to fixture files

    Note: This issue was dropped due to unsolvable merge conflicts this quarter. Future implementers should explore avoiding merge conflicts and migration issues.

Future Recommendations

Next steps mainly involve improving user experience with uploading interactive fiction games. More ambitious implementations could include:

    Expanded file format support: Allow users to upload file types other than Twine
    On-site creation tools: Create templates in ChiGame for users to create interactive fiction without external tools
    Enhanced documentation: Provide comprehensive guides for the IF upload process and requirements

    We strongly recommend that future teams explore how to increase the ways that users can upload and create their games.