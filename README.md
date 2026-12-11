# ECHOBox: Every Concern Has an Outlet

ECHOBox is a website where students can send complaints and suggestions, and an admin can read them, reply, and mark them as done. We made it for our Data Structures and Algorithms class (CIT10333P) at UNO-R College of IT.

**Made by:*m Sean Asher Geal, James Farren, Khaira Geoganco

The server is written in Java and the two pages are plain HTML. We wrote the data structures (arrays, linked lists, hash table, trees, heap, and so on) ourselves instead of using Java's built-in ones. You don't have to install anything except Java.

## What is inside the folder

```
echobox/
  EchoServer.java          the server
  README.md                this file
  public/
    echobox.html           the student page
    echobox-admin.html     the admin page
  data/                    made automatically the first time you run it
    reports.jsonl          all the reports
    status.tsv             status, reply and priority of each report
    qa.tsv                 questions and replies from Ask a Senior
```

## What you need

- Java 11 or newer (a JDK). To check, type `java -version` in a terminal.
- A web browser.

## How to run it

1. Open a terminal **inside the `echobox` folder** (the one that has the `public` folder in it). This is important.
2. Type:

   ```
   java EchoServer.java
   ```

3. When you see this, it is working:

   ```
   ECHOBox running:  http://localhost:8080   admin: http://localhost:8080/admin
   ```

4. Don't close the terminal while you are using the site. Press `Ctrl + C` to stop it.

## Where to open it

| For | Address |
| --- | --- |
| Students | http://localhost:8080 |
| Admin | http://localhost:8080/admin |

Please open them with these addresses. Double-clicking the HTML files won't work for the admin page.

The admin passcode is `echo-admin`.

## How to use it

### As a student

1. Click **Sign up** and make an account. The password needs at least 4 letters or numbers.
2. **Complaint and Suggestion**: pick Complaint or Suggestion, choose a category, write your message, and press **Submit**. You can attach a picture or tick *Submit anonymously*.
3. **ECHO Tracker**: shows your reports and where they are now (Submitted, Under Review, In Progress, Resolved, Closed). It also shows the admin's reply. It updates by itself every few seconds.
4. **Ask a Senior**: ask a question or answer someone else's question. Everyone can see these.
5. **Study Materials**, **Goals** and **Profile**: these are only saved in your own browser.

### As the admin

1. Go to `/admin` and type the passcode.
2. You will see all the reports, with counters, a search box and filters.
3. On each report you can:
   - pick the next status and write a reply, then press **Save reply**,
   - set a priority (Medium, High or Urgent) to put it in the priority queue,
   - press **Mark as finished** to close it right away.
4. Buttons at the top:
   - **Review next priority** takes the most urgent report and moves it to Under Review.
   - **Review next** takes the oldest waiting report and moves it to Under Review.
   - **Undo** takes back the last change.
5. **Table view** shows everything in one table, so you can see each report's priority and status at once. Click a row to open it.

A report can only move one step at a time (Submitted, Under Review, In Progress, Resolved, Closed). **Mark as finished** is the only shortcut straight to Closed.

## Changing the passcode or port

You can set these before you start the server. You don't have to.

| Setting | Default | What it does |
| --- | --- | --- |
| `ADMIN_PASS` | `echo-admin` | the admin passcode |
| `PORT` | `8080` | the port number |

Mac or Linux:

```
ADMIN_PASS=myPasscode PORT=9090 java EchoServer.java
```

Windows (Command Prompt):

```
set ADMIN_PASS=myPasscode
set PORT=9090
java EchoServer.java
```

Windows (PowerShell):

```
$env:ADMIN_PASS="myPasscode"; $env:PORT="9090"; java EchoServer.java
```

## Using it on a phone or another computer

Run the server on one computer. On the other device (same Wi-Fi), open `http://<IP address of that computer>:8080`. If it doesn't load, the computer's firewall may be blocking Java. Change the admin passcode first, because anyone on the Wi-Fi can open the page.

Student accounts, goals and study materials are saved in each browser, so they don't move to another device.

## About the saved data

- Reports, statuses, replies, priorities and Ask a Senior posts are saved in the `data` folder, and they come back when you start the server again.
- To make a backup, copy the `data` folder. To start over, stop the server and delete the `data` folder.

## If something goes wrong

| Problem | What to try |
| --- | --- |
| The browser says **Not found** | Use `/` for students and `/admin` for the admin. Also make sure you started the server inside the `echobox` folder. The page tells you which file it can't find. |
| `java` is not recognized | Install a JDK (version 11 or newer), then open a new terminal. |
| `Address already in use` | Another program is using that port. Close it, or start with a different `PORT`. |
| Admin page says **Cannot reach the server** | The server isn't running. Start it again. |
| Admin page says **Wrong passcode** | Use `echo-admin`, or whatever you set as `ADMIN_PASS`. |
| A student's report doesn't show up for the admin | The server may have been off when it was sent. The student page tries again by itself when the server is back. Very long messages (more than about 20,000 letters) are never accepted. |
| My changes to the code don't show | Stop the server with `Ctrl + C` and run it again. |

## Things that are not perfect yet

We tested the system and found these problems. We didn't fix them in this version.

- Passwords are saved in the browser as plain text, so this is only for a school project, not for real passwords.
- The reports are kept in a binary search tree sorted by ID. Our IDs go up with time, so the tree turns into a long chain. Up to a few thousand reports it works fine, but around 14,750 reports the admin list stops loading.
- Study materials stay in the browser of the student who added them. Other students can't see them.
- The default admin passcode is written in the code, so change it if you share the site.
