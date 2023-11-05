This page outlines a set of standardized terminology to be used when describing the forum across user stories, the ERD, and any other documentation. Please refer to and align your terminology with this page whenever writing or reviewing any such documentation. Furthermore, every effort should be made to align the forum's codebase with these standards wherever possible.

**NOTE:** _If it is found necessary to add to or revise this information in the future, by all means open an issue and do so. However, be aware that it may then become necessary to update any existing documentation to align with the newly revised standards._

### The Forum
  - The chigame forum as a whole.
### Category
  - A collection of subforums., i.e. the Games or General category.
### Subforum
  - A collection of threads, i.e. the Game X subforum in the Games category or the Technical Help subforum in the General category.
  - Previously referred to as a **Community** in the ERD and a **Forum** or a **Topic** elsewhere, these were also options that were considered. However, **subforum** was determined to be the most unambiguous.
### Thread
  - A collection of posts/comments, i.e. a user creates a thread to discuss the latest update to Game X in the Game X subforum.
  - Previously referred to in some cases as a **discussion** or **discussion thread**.
### Post
  - An individual message within a thread, i.e. another user replies to the original post in a thread with a post of their own.
### Comment/Reply
  - Same as post, but exclusive of the original post at the beginning of the thread.
### Forum Admin
  - An admin of the forum only (may also be chigame admin), this user has all of the permissions of a forum moderator, as well as the ability to add and delete categories and subforums. Preferably a staff member, although not necessarily a developer.
### Forum Moderator
  - A community member tasked with policing the forums. This user has permissions to do things like lock, delete, and pin posts; and ban or suspend users from the forum.

## Some additional terms that may come up when discussing the forum but reside primarily outside of the scope of the forum itself:
### Chigame Admin
  - An admin of the chigame platform broadly, the highest permission level. Should be a staff member / developer.
### Registered User
  - An authenticated user of the chigame platform broadly. Authentication and general account settings are managed outside of the forum but users may additionally have forum specific roles, permissions, statistics, and public profiles.
### Unregistered User
  - An unauthenticated user of the chigame platform broadly. Only has access to view public areas of the forum and cannot create threads or posts.
### Group
  - A group of users on the chigame platform broadly, these are managed outside of the forum but may have access to their own subforums and other forum functionality.
### Group Admin
  - A group owner, able to add or remove users from the group, modify group settings, schedule group events, etc.