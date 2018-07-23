# KnowY
KnowY is a motivational app that gets users to figure out why they're doing what they're doing.
​
## Audience
Anyone who wants their goals and dreams accomplished but hasn't been able to can use this app. Many other apps use external motivation to make people do things, like quotes for motivational quotes or progress trackers, but they never get at why the person is trying to accomplish it, hence limiting their effect. With KnowY, you can figure out the "why" of what you're aiming for, and genuinely motivate yourself from the inside.
​
## Experience
A user opens the app to look back at their motivation for a project or create a "why" for a new project. For an existing project, a reminder will let them open the app from the lock screen so they can quickly remind themselves, and they can change it if necessary. For creating a new one, they will write what the project is and whether they are serious about getting it done, before letting them write a "why" by themselves or picking a preexisting one. The final step is setting up a scheduled reminder for when they want to start working on the project.
​
# Technical
## Models
- 'Why' Core Data Model
  - 'projectName: String'
  - 'projectDetails: String'
  - 'reminderTime: Date'
  - 'why: String'
​
## Views
- 'WhyTableViewCell' subclasses 'TableViewCell' to show the preview of a "why"
​
## Controllers
- 'UINavigationBarController' goes between the list of "whys" and the details of a "why"
- 'WhyTableViewController' displays all the existing "whys"
- 'DetailedWhyViewController' displays the details of an existing "why"
- 'NewWhyViewController' lets a user create a new "why"
​
## Other
- 'CoreDataHelper' manages CoreData to save "whys" to the device
​
# Weekly Milestone
## Week 4 - Usable Build
​
## Week 5 - Finish Features
​
## Week 6 - Polish
