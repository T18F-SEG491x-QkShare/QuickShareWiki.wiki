## Apr 4th, 2023
### Round Table
- Adam
  - iOS: myshares done + working
  - modified env variables in xcloud
  - touching up UI, finalizing submission on app store
- Amine
  - working on making r2 bucket public - no option to make it public?
    - have to make it public through cloudflare worker
  - want to delete files after a certain amount of time?
    - links to r2 files expire after 24 hours, would need it to last longer
    - fetch signed urls in backend instead? might be more complicated
- Carina
  - didn't do much this week
  - this week: help Jack w/ stripe is top priority, label shares next priority
- Jack
  - doing stripe thing, but hit a wall
    - The user stripe id needs to be added to the database before the subscription can be enabled. BUT the events trigger within less than a ms of each other - - so I can't guarantee the order and everything breaks. 
    - tried implementing a queue, but that would only work if there's one server
    - check and wait a couple times to see that the user is created
- Shawn
  - import from photo library implemented
  - UI more responsive on upload
  - get file previews working this week

### Things to do/Important Stuff
- Client meetings
  - Angie - Mon @ 4pm
  - Issam - this week? need to find a date
  - Invite Biya + Angie to final presentation
- Wrap everything up this week