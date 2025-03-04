**Welcome to the PGT_LeaderBot wiki!**

<img width="876" alt="image" src="https://github.com/user-attachments/assets/d8219ef9-a885-4a23-b3c0-a677bc5da71c" />


1️⃣ **Leaderboard management:**

<img width="799" alt="image" src="https://github.com/user-attachments/assets/225ff7fc-1e03-45f4-bd74-360df747bdda" />


**1.**  **Button:** Create 

* **Command:** /leaderboard-create

* **Description:** Creates and updates a leaderboard sheet in the specified sheet for a specific month by using current data. If spreadsheet_id is empty, it will use the last created or updated sheet id. After creating the leaderboard, it will send the leaderboard to the Discord channel as a message. If the leaderboard exists for a specified date, it updates the leaderboard.
Usage: /leaderboard-create spreadsheet_id: <optional id> date: <YYYY-MM>
Spreadsheet_id: (Optional) ID of the Google Sheet to store the leaderboard. If not provided, the last created or updated sheet will be used.
Date: (Optional) Date in "YYYY-MM" format. If not provided, the current month will be used.


**2.** **Button:** View Leaderboard

* **Command:** /leaderboard-view

* **Description:** Displays the leaderboard in the specified Discord Forum thread.
Usage: /leaderboard-view thread_id: <THREAD_ID> date: <YYYY-MM>
Thread_id: The ID of the thread where the leaderboard should be displayed.
Date: (Optional) Date in "YYYY-MM" format. If not provided, the current month will be used.


**3. **Button:** Autopost controls**

**3.1** **Button:** Start auto post

* **Command:** /leaderboard-start-auto-post

* **Description:** Automatically posts the leaderboard and updates the sheet with given id every day at a specified time.
Usage: /leaderboard-start-auto-post date: <YYYY-MM> time: <HH:MM> spreadsheet_id: <optional id>
Date: Date in "YYYY-MM" format.
Time: Time in "HH-MM" format.
Spreadsheet_id: (Optional) ID of the Google Sheet. If not provided, the last created or updated sheet will be used. If not created or updated before, it will post a leader bot but will not update any sheet.

**3.2 Button:** Stop auto post

* **Command:** /leaderboard-stop-auto-post

* **Description:** Stops the auto-post leaderboard task started for a specific date.
Usage: /leaderboard-stop-auto-post date: <YYYY-MM>
Date: Date in "YYYY-MM" format for which the auto-post task should be stopped.

**4. Button:** Monthly closure 

* **Command:** /leaderboard-closure-month

* **Description:** Opens a thread that includes the Leaderboard for the month. Gets the forum channel ID from the .env file and exports the user data that contributed in the given month as csv.
Usage: /leaderboard-closure-month date: <YYYY-MM> commit_filter: <commit_filter>
Date: (Optional) Date in "YYYY-MM" format. Default is now.
Commit_filter:(Optional) Commit filter number to show only contributions greater than or equal to the specified number. The default is 10.

**5. Button:** Monthly streaks

* **Command:** /get-monthly-streaks

* **Description:** Gets monthly streaks of users and creates thread to forum channel.
Usage: /get-monthly-streaks date: <YYYY-MM>
Date: (Optional) Date in "YYYY-MM" format. Default is now.


**2️⃣ User Management:**

<img width="799" alt="image" src="https://github.com/user-attachments/assets/4455ef4a-f9c9-4b20-bf82-fda9bab780c3" />


**1. Button:** Get Monthly data

* **Description:** Exports all database of one user data to csv file.

**2. Button:** Get all data
* **Command:** /get-all-data-to-csv

* **Description:** Exports all database user data to csv file.

**3. Button:** Get AI decisions

* **Command:** /get-ai-decisions-by-user

* **Description:** Exports AI decisions as CSV file for specific users between given dates.
Usage: /get-ai-decisions-by-user username: <username> since: <since> until: <until>
Username: User handle of the requested user.
Since: "YYYY-MM-DD" format since date.
Until: "YYYY-MM-DD" format until date.


**3️⃣ Api Management:**

<img width="799" alt="image" src="https://github.com/user-attachments/assets/3eaee525-424d-446d-9219-36a7f82da768" />

**1.** **Button:** Run task

* **Command:** /run-task

* **Description:** Uses the Github Tracker Bot API /run-task endpoint.
Usage: /run-task since: <since> until: <until>
Since: "YYYY-MM-DD" format since date.
Until: "YYYY-MM-DD" format until date.
Note: It is okay to get An Error Occurred message after some time in the discord because the API request will take long time.

**2.** **Button:** Run task for user

* **Command:** /run-task-for-user

* **Description:** Uses the Github Tracker Bot API /run-task-for-user endpoint.
Usage: /run-task-for-user username: <username> since: <since> until: <until>
Username: Username for data to scraped.
Since: "YYYY-MM-DD" format since date.
Until: "YYYY-MM-DD" format until date.

**3.** **Button:** Scheduler controls

* **Command:** /control-scheduler

* **Description:** Uses the Github Tracker Bot API /control-scheduler endpoint to control the scheduler (start/stop) with an optional interval.
Usage: /control-scheduler action: <action> interval: <interval>
Action: start or stop
Interval: Time interval to run scheduler.
 
**4️⃣ Sheet Management: **

<img width="675" alt="image" src="https://github.com/user-attachments/assets/58df9f18-3a1c-4891-98da-9b939417a64b" />


**1. Button:** Create sheet

* **Command:** /commits-sheet-create

* **Description:** Creates a Google Sheet with contributions data.
Usage: /commits-sheet-create spreadsheet_name: <name> email_address: <optional email>
Spreadsheet_name: Name for the new Google Sheet.
email_address: (Optional) Email address to share the spreadsheet with. If not provided, the default email from the configuration will be used.

**2. Button:** Update sheet

* **Command:** /commits-sheet-update

* **Description:** Updates the Google Sheet with the latest contributions data in the Mongo DB.
Usage: /commits-sheet-update spreadsheet_id: <id>
Spreadsheet_id: Copy and Paste ID of the Google Sheet to be updated.

**3. Button:** Edit Sheet

* **Command:** /main-sheet-edit

* **Description:** Creates a modal to edit the Google Sheet which includes commits data from Discord.
Usage: /main-sheet-edit operation: <operation>
Operation: Operation to be performed on the sheet. Valid options are: insert for adding new users, update to update user data, add_repo to add repository and delete the user data.


5️⃣ **/get-members-and-insert-to-db**

* **Description:** Gets and inserts all members of the guild to the db in new collection with their username and discord id.
Usage: /get-members-and-insert-to-db


*️⃣ **/get-blockchain-summary**

* **Description:** Fetchs MINA Explorer Rest api and sends blockchain summary as a message
Usage: /get-blockchain-summary
