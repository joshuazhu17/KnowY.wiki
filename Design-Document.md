# KnowY
KnowY is a motivational app that gets users to figure out why they want to do what they want to do.
​
## Audience
Anyone who wants their goals and dreams accomplished but hasn't been able to can use this app. Many other apps use external motivation to make people do things, like motivational quotes or progress trackers, but they never get at why the person is trying to accomplish it, hence limiting their effect. With KnowY, you can figure out the "why" of what you're aiming for, and genuinely motivate yourself from the inside.
​
## Experience
A user opens the app to look back at their motivation for a goal or create a "why" for a new goal.

For an existing goal, a reminder will let them open the app from the lock screen directly to the "why" of their goal. From there, they set a timer for how long they will work on it. After the timer is done, the app lets them reflect on how well they worked, and save that reflection for future reference.

For creating a new goal, they will first be asked whether they are serious about achieving that goal. If they are committed to the goal, they will write a "why" for it or picking a preexisting one, and set a scheduled reminder for when they want to work on it.
​
# Technical
## Models
- `Goal` Core Data Model
  - `goalName: String`
  - `goalDetails: String`
  - `reminderTime: Date`
  - `why: String`
  - `records: [Reflection]`
- `Reflection` struct
  - `success: Boolean`
  - `thoughts: String`
  - `date: Date`
​
## Views
- `GoalTableViewCell` subclasses `TableViewCell` to show the preview of a goal
- `ReflectionTableViewCell` subclasses `TableViewCell` to show a reflection of a goal
![](https://github.com/joshuazhu17/KnowY/blob/master/PaperPrototype1.jpeg)
![](https://github.com/joshuazhu17/KnowY/blob/master/PaperPrototype2.jpeg)​
![](https://github.com/joshuazhu17/KnowY/blob/master/PaperPrototype3.jpeg)
![](https://github.com/joshuazhu17/KnowY/blob/master/PaperPrototype4.jpeg)

## Controllers
- `UINavigationBarController` goes between views
- `GoalTableViewController` displays all the existing goals
- `DetailedGoalViewController` displays the details of an existing goal
- `ReflectionTableViewController` displays all the reflections of a goal
- `DetailedReflectionViewController` displays the details of an existing reflection of a goal
- `ConfirmationViewController` confirms that a user wants to create a new goal
- `EditGoalViewController` lets a user create a new goal or edit an existing one depending on where it is called from
- `EditReflectionViewController` lets a user reflect after working towards a goal or edit an existing reflection depending on where it is called from
- `NewTimerViewController` lets a user create a timer for how long they will work towards a goal
- `CountdownViewController` shows how much time is left in the timer
​
## Other
- `CoreDataHelper` manages CoreData to save goals to the device
- `NotificationsHelper` contains all the code that deals with user notifications
​
# Weekly Milestone
## Week 4 - Usable Build
- Set up storyboard architecture
- Let users create new goals with `NewGoalViewController` and store them
- Figure out how to create alarms and reminders
- Let users set alarms with the `NewTimerViewController` and `CountdownViewController`
​
## Week 5 - Finish Features
- Incorporate feedback from user testing, squash bugs
- Let users write reflections in `EditReflectionViewController` and save them in `ReflectionTableViewController`
- Make reminder schedules and notification features more detailed
- Research and learn from competition
- (?) Add tutorial pages for first-time users
- (?) Use swipe gestures to make UI easier to interact with
- (?) Put in preset "whys"
- Start polishing UI
​
## Week 6 - Polish
- Finalize layout and design for app
- Push to App store
- App Description
- Screenshots
- Name