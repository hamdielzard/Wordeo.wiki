# 2023.9.16 Sat 1:00 PM

- Duration: 50 min
- Attendance: All present
- Agenda
	- Meeting times
	- Project Brainstorming

**Discussion**

Meeting Times
- Everyone available after 1:30 Friday for meetings with TA.
	- In-person or online meetings both available.
	- In-person meetings preferred.
Outcomes

- Have regular meetings with TA on Friday 1:30 PM
- Utilize time after class to discuss minor planning and updates

**Project Brainstorming**
- Members wanted to create a fun and interactive project: game
- Game ideas
	- tic tac toe
	- word game
	- some kind of multiplayer game
	- a collection of mini games
- Game feature ideas
	- accounts
	- game
	- leaderboard
	- custom games
	- different themes/music
	- reward system
- Technology suggestions
	- MERN
	- -ERN with SQL
**Outcomes**
- Decided project to be the word game
- Decided to have the primary features as:
	- Account system
	- Game
	- Leaderboard
	- Custom game
- Decided to do more research on the tech stack

**Action Items**
- Research on available tech stack
- Define game/feature details
- Write up user stories, project summary
- Setup a Github repository

# 2023.9.22 Fri 1:25 PM

- Duration: 50 m
- Attendance: Everyone + TA
- Agenda:
    - Discuss project details with TA

**Discussion**

Idea proposal
- What different features could we have
	- Different game modes
	- Wordeo is not too expandable
		- come up with new project;
		- or change game mechanics (make it more complex)
- What tech stack would we use
	- Shared everyone's work experience
		- Select roles based on experience
		- 2 back/2 front, Souvik prefers full

**Action Items**
- Come up with new ideas for the project including 5 main features 

# 2023.9.24 Sun 5:00 PM
Fri Sep 22. 1:25 PM

- Duration: 1h 30 m
- Attendance: Everyone
- Agenda:
    - Make final decision on project and split tasks

**Discussion**
- Select a new project based on new proposals
	- wordeo upgraded
	- telegram replacement community
- Wordeo upgraded - choose new core features
- Split action items for the week
- Next meeting on Monday 5 PM

**Action Items**
* Proposal document (All)
	* Project Vision/Summary
	* User stories
	* Technology
* Prepare for presentation (Souvik, Hamdi)
* Software/block diagram (Alyssa)
* User stories as issues (Benedict)
* Meeting notes (Dani)

# 2023.9.25 Mon 5:00 PM

- Duration: 50 m
- Attendance: Everyone
- Agenda:
	- Prepare presentation slides

**Discussion**
- Worked on presentation slides and notes
- Distributed slides to each members

**Action Items**
Practice Presentation
- Start up: Dani 1-3
- Features & Feat1: Alyssa 4-5
- Feat 2, 3: Souvik 6-7
- Feat 4, 5: Benedict 8-10
- Sneak peek: Hamdi 11-

# 2023.10.04 Wed 

- Duration: - m (async meeting)
- Attendance: Everyone
- Agenda:
	- Distribute workload for sprint 2

**Discussion**
- Come up with actual dev tasks for the two core features due on sprint 2
- Choose work role for each member

**Outcome**
Possible dev tasks
1. **account management dev tasks**
_database layer_
- create schema for account (name, password, description, empty list of achievements, best score, games played, whatever other stats)
- if we are doing achievments rn then a shema for achievement with title and description

_logic layer_
- add user to database (create account)
- delete user from database (delete account)
- update user in database (edit account)
- check if credentials exist in database (user is trying to login)

_visual layer_
- page for login/create account
- account page (displays name, description, etc. button to log out or edit)

2. **core game dev tasks** i think some tasks might already be up for this so this is less specific 
_database layer_
- schema for word-hint pair

_logic layer_
- give word/hints to clients
- game logic (client side)

_visual layer_
- visual feedback for game logic

3. **Backend/Ops Tasks**
- CI
	- Setup CI to build
	- Setup CI to run all tests
- Backend API
	- Setup backend server ✔️
	- Create User endpoints
		- create user
		- delete user
		- update user
		- authenticate user
		- get user scores
	- Create Game endpoints
		- get word
		- get list of words
	- Database
		- Create mongo db schema ✔️
		- Create models (assuming we use an ODM)
			- user
			- word
			- score
		- Add word-definition pairs

Roles for each member:
- Backend
	- Dani
	- Souvik
- Frontend
	- Hamdi
	- Alyssa
	- Benedict
- PM
	- Hamdi
- Ops
	- Dani

# 2023.10.18 Wed 4:00 PM

- Duration: 1 h
- Attendance: Everyone
- Agenda:
	- Check-in progress and discuss remaining work

**Discussion**
- Talked about the current progress on the project
- Checked backend & frontend components
- Reviewed test plan document

**Action Items**
- Complete account endpoints & tests - Souvik
- Cookies & make actual calls to backend server for accounts - Alyssa
- Implement timer & score calculation for core game - Hamdi
- Make actual calls to the backend server for accounts - Benedict
- Add unit missing unit & integration tests for existing features - Dani

# 2023.10.26 TR 2 PM

- Duration: - m (async meeting)
- Attendance: All
- Agenda:
	- Distribute the Sprint 3 Work Items

**Discussion**
- Rearranged and distributed work todo for Sprint 3

**Action Items**
- Store and Power-up Frontend - Benedict
- Multiplayer Front & Backend - Hamdi
- Achievements and Store Backend - Souvik
- Leaderboard and Achievements Frontend - Alyssa
- Integration, testing and CD - Dani

# 2023.10.30 Mon 6:00 PM

- Duration: 10 m
- Attendance: Alyssa, Benedict, Dani
- Agenda:
	- Distribute technical seminar presentation

**Discussion**
- Distributed slides to present on for the technical seminar

**Action Items**
- Intro & Design (1-3) - Benedict
- Design Issues & Solution (4-5) - Hamdi or Souvik
- Demo of solution (6-8) - Hamdi or Souvik
- Fetching Data with Rendering (9) - Alyssa
- Testing stateful components & Summary (10) - Dani