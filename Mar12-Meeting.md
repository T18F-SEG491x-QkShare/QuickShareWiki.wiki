## Mar 12th, 2023
### Round Table
- Adam
  - iOS licensing: applied for developer program, under review
    - updated prof with this
    - hopefully when we get license, can get it on testflight
      - will most likely get deployed
  - refactoring iOS
    - renaming for MVMM
    - need to add comments
    - UI + icons updated for homepage
  - need to implement "my shares" page
- Amine
  - worked on R2
    - Got it to work in localhost, but uploaded payload is corrupt (R2 isn't compatible with S3)
  - This week
    - Work on r2
    - Can't be using lambda if we're using r2
- Carina
  - Merged PR for [sorting user files by share date](https://github.com/T18F-SEG491x-QkShare/QuickShareMain/pull/100)
    - Had to add additional field in db to store date
  - Merged PR for [fixing myfiles page logging out on refresh](https://github.com/T18F-SEG491x-QkShare/QuickShareMain/pull/101)
    - Issue was that the request wasn't being sent in with the auth token; not entirely sure why it worked the first time around
- Jack
  - Still working on paypal stuff
    - Very confusing setup
    - Setup daily task that checks for expired subscriptions
    - Not sure when it will be done, lots of moving parts
    - Lots of documentation to read
- Shawn
  - Messaged prof about deploying + left him on read
  - This week
    - Help Adam refactor UI + be able to show clients iOS app next week

### Things to do/Important Stuff
- Client meeting setups for next week (week of Mar 19th)