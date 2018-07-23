# KnowY
KnowY is a motivational app that gets users to figure out why they're doing what they're doing.
​
## Audience
Anyone who wants their goals and dreams accomplished but hasn't been able to can use this app. Many other apps use external motivation to make people do things, like quotes for motivational quotes or progress trackers, but they never get at why the person is trying to accomplish it, hence limiting their effect. With KnowY, you can figure out the "why" of what you're aiming for, and genuinely motivate yourself from the inside.
​
## Experience
A user opens the app to look back at their motivation for a project or create a "why" for a new project.

For an existing project, a reminder will let them open the app from the lock screen so they can quickly remind themselves, and they can change it if necessary. They set a timer for how long they will work on it, and after the timer is done, the app lets them reflect on how well they worked and save it.

For creating a new one, they will write what the project is and whether they are serious about getting it done, before letting them write a "why" by themselves or picking a preexisting one. The final step is setting up a scheduled reminder for when they want to start working on the project.
​
# Technical
## Models
- `Why` Core Data Model
  - `projectName: String`
  - `projectDetails: String`
  - `reminderTime: Date`
  - `why: String`
  - `records: [Reflection]`
- `Reflection` struct
  - `success: Boolean`
  - `thoughts: String`
  - `date: Date`
​
## Views
- `WhyTableViewCell` subclasses `TableViewCell` to show the preview of a "why"
- `ReflectionTableViewCell` subclasses `TableViewCell` to show a reflection of a "why"
​
## Controllers
- `UINavigationBarController` goes between the list of "whys" and the details of a "why"
- `WhyTableViewController` displays all the existing "whys"
- `DetailedWhyViewController` displays the details of an existing "why"
- `ReflectionTableViewController` displays all the reflections of a "why"
- `DetailedReflectionViewController` displays the details of an existing reflection of a "why"
- `NewWhyViewController` lets a user create a new "why"
- `NewReflectionViewController` lets a user reflect after working on a project
​
## Other
- `CoreDataHelper` manages CoreData to save "whys" to the device
- (?) `FireBaseService` connects with FireBase to save "whys" online
​
# Weekly Milestone
## Week 4 - Usable Build
- Make the notes app as a template
- Configure the + button to the `NewWhyViewController`
- Set up storyboard architecture for reflections
- Figure out how to create alarms and reminders
- Let users set a follow-up alarm
- Let users reflect in the `NewReflectionViewController`
​
## Week 5 - Finish Features
- Store the reflections in `ReflectionTableViewController`
- Configure CoreData to store reflections
- Put in preset "whys"
- Research and learn from competition
- (?) Use Firebase to save data across devices
- Start polishing UI
​
## Week 6 - Polish
- Finalize layout and design for app
- Push to App store
- App Description
- Screenshots
- Name