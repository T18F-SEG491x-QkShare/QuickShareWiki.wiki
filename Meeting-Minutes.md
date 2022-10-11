## Sep 14th, 2022
- Decide on roles and responsibilities
- Need someone to research the optimal character sets
- Adam is architect
- shawn is QA 
- Amine and Carina make templates for frontend and backend
- Jack is project management
- Haven't gotten forms for clients
- Jack and Adam will make the wiki 
- PR with 1 review required
- PR template (Changes made, testing done)

## Sep 25th, 2022
- Remove text input from mock and only allow uploading files? Need client feedback
- Need AWS limits so the project doesn't become too expensive. 
- **Find Clients #1 priority. Get client emails and give to prof**
  - Add them to a group chat for each client (or one group chat, depending on number of clients) and have biweekly meetings
  - Can be acquaintances and coworkers
- Ask prof about funding
- Set up payments for aws

**Research to be done this week:**
- Cant add payment limits for new users if they are free tier. Abuse is very likely
- Anonymous tier that has a file limit of 20 MB (May be adjusted). (bigger than discord file limit of 8 MB)
- protect public api with ip tracking
- If account is setup, set higher file size limit?
- With client pretend they have 5$ subscription (access to all functionalities)
- Research on the correct character sequence for readbility

Start doing Sprints
- Jack will organize everything talked about into the project board for this sprint

**Authentication**
- Adam and Sean will figure out how authentication will work. (Auth0?)
- Carina will make a login page, and UI flow for use cases

**Backend**
- Amine will work on file upload

**General Project Management**
- Jack will add build script 
- ask about funding
- Jack will arrange meetings with clients
- Jack will make a rough road map

## Oct 2nd, 2022
**Updates:**  

- Amine:
  - Added API to accept all filetypes
  - Set up database to accept files and wiped database
- Adam:
  - Authentication Part login and logout button auth0
  - google SSO
  - Get auth working with auth0 and jwt fullstack
- Carina:
  - Make a login page? kinda done already
  - UI Mockup, and notes
    - **Flow for use cases:**  
      - Share text/file
        1. Enter text or drop file
        2. Be able to set password in case of extremely sensitive information
        3. Be able to set timeout (premium feature? standard options: 24 hours, 5 days, 7 days?)
        4. Be able to share via generated code or link
        5. If text: formatting? markdown supported? or something else like that?
      - Retrieve text/files
        1. Enter code given by sharer or search link
        2. Will pull text or file(s?)
- Jack:
  - Added S3 Musker plugin
  - Build tweaks
  - eslint and prettier for backend
  - Talk about meeting
  - Send emails to clients
- Sean:
  - Worked on Auth0 With Adam
  - Looked into JEST
  - Learn more jest and start writing tests

**Estimates**  
- Finish MVP by end of October
- Start iterating Agile style

### This Week
- Research
  - Adam will make a form to determine what the best code generator would be
- DevOps
  - Jack will get the backend to run without errors on AWS
  - Write a guide for setting up aws dev environment
- UI
  - Carina: Upload file box workflow
- Backend (Sean and Amine)
  - Set up testing framework
  - Start writing tests
- Testing (Sean)
  - look into e2e, cypress
- Clients (Jack)
  - Provide emails to professor
  - Start talking to clients


# Oct 10th, 2022
## Round Table
- Shawn (unable to join)
  - "I was not able to get much done, I was busy with my other classes. This upcoming week is also a heavy week, I have 2 assignments 2 quiz and 2 midterms so I’m not sure if i can contribute much. Next week my schedule will be cleared and I will have time to work on the capstone from 17th to 31st."
- Adam
  - Survey portion
  - Made a survey questionnaire to evaluate different code lengths and character sets (including symbols) to see if people can memorize the results
- Carina
  - Finished issue 41, upload flow. Needs integration with backend
  - Look into deveoping iOS + Android app (possibility of needing a macbook?) following client meeting w/ Biya
  - Gave feedback to Adam about survey
- Jack
  - Organize client meeting
  - Work on aws express routing bug
- Amine
  - Setup jest
  - Wrote backend unit tests for all endpoints
## To Do

### This Week
- Note: This week is super busy for everybody because of midterms
- Setup AWS accounts (everyone except for Jack)
- Development with iOS + Android (Carina)
- Getting the production backend fully configured (Jack)
- Send survey to prof (get feedback) (Adam)
- Communicate with Issam to setup regular meetings (Jack)
- Test automation for backend (Amine)
### Future (if you have time but not a priority)
- setting up cypress (Shawn)
- Add frontend for file downloading (Adam)
- Backend for file downloading (Adam or Amine)