# Remote Teamwork Administrator (RTA)

A platform for running a remote company in one place: people, attendance, payroll, projects, meetings, hiring and time tracking.

I built it in 2026 as 12 NestJS microservices with 200+ REST endpoints behind an API gateway. It includes face recognition check-in and AI meeting minutes.

> **Where is the code?** The code is private. This page explains how it works.

## Screenshots

The company and all the people in these pictures are invented sample data.

**Project board**

![A project board with cards in five lists: Backlog, To do, In progress, Review and Done](images/project-board.png)

**Attendance**

![Attendance dashboard with today's numbers, monthly and yearly reports and a leave summary](images/attendance.png)

**Payroll**

![Payroll dashboard with total salary by unit, employee structure and salary statistics](images/payroll.png)

**Recruitment**

![Recruitment dashboard with candidates for each job, job post deadlines and upcoming interviews](images/recruitment.png)

## Architecture

![The React app and the desktop tracker call an API gateway, which forwards each request to one of 12 services. NATS JetStream carries events between services.](images/architecture.png)

- **One entrance.** The React app and the desktop tracker only talk to the API gateway. It checks the sign-in token and the person's role, limits the number of requests, and forwards the request to the right service.
- **Separate data.** Ten services have their own MongoDB database. File Service uses file storage, and Self Service has no database because it brings together data from the others.
- **Events.** Services tell each other what happened through NATS JetStream, which keeps every event for 30 days.

## What each service does

| Service | What it does |
| --- | --- |
| Auth | Sign-in, passwords, tokens and sign-in lock |
| Employee | Employees, roles, departments, teams, announcements, evaluations, surveys |
| Attendance | Clock-in and out, shifts, holidays, leaves |
| Payroll | Pay cycles, policies, payslips, reimbursements |
| Self Service | What employees see and do for themselves |
| Project | Workspaces, boards, cards, sprints, logged time |
| Face | Checks at check-in that it is the right person |
| Meeting | Meetings, AI-written minutes, action items, daily goals |
| Recruitment | Job posts, candidates, interviews, offers |
| Tracking | Work sessions, activity and screenshots |
| Notification | In-app and email notifications |
| File | Uploads and downloads |

## Example: from accepted offer to first sign-in

![An accepted offer becomes an event, the employee is created, a login is prepared and the new person gets an email](images/new-hire-flow.svg)

If a service is down when an event is sent, the event waits in JetStream until the service is back. If the same offer arrives twice, only one employee is created. An event that keeps failing is set aside for a person to look at.

## Design choices

- **Nobody is paid twice.** Payroll refuses to calculate a period when someone in it already has a payslip that covers one of the same days.
- **Tracking needs agreement.** No activity or screenshot is recorded until the employee agrees, and only while they are clocked in. The desktop tracker always shows its icon while it runs, and it never records which keys are pressed.
- **Access can stop at a department.** A role can cover the whole company or only the departments a person leads.
- **Sign-in is protected.** Passwords are hashed with Argon2id, and repeated wrong passwords lock sign-in for 15 minutes.
- **The code is checked against the diagrams.** A script compares the services with the architecture diagrams and fails when they differ.

## Testing

The back end has more than 2,000 automated tests. A separate system test starts a full copy of RTA in Docker and uses it through the gateway, the way the React app does.

## AI features

**Face recognition check-in**

- An employee agrees first, then registers their face. At check-in the camera asks for a few poses in a random order, so one printed photo is not enough.
- Two OpenCV models do the work: YuNet finds the face and SFace compares it. They run inside the Face Service, so no photo goes to an outside company.
- Only encrypted face measurements are stored, not the registration photos.
- A failed check never blocks anyone from checking in. It is marked for a manager to review.

**AI meeting minutes**

- The host uploads an audio recording and confirms that everyone in the meeting agreed to it.
- The recording is processed in the background through NATS JetStream. The OpenAI API turns it into a transcript, then into minutes with decisions, risks and action items.
- Whatever the host wrote by hand is kept.

## Built with

| Part | Technology |
| --- | --- |
| Front end | React |
| Services | NestJS, TypeScript, Node.js |
| Data | MongoDB |
| Events | NATS JetStream |
| AI | OpenAI API, OpenCV models (YuNet, SFace) |
| Desktop tracker | C# (Windows) |
| Running it | Docker Compose |
| Tests | Jest |

## About me

I'm Aleem Ahmad Shahid, an Automation & AI Agent Developer. You can find me on [my website](https://aleemahmadshahid.github.io), [LinkedIn](https://www.linkedin.com/in/aleemahmadshahid/) and [GitHub](https://github.com/AleemAhmadShahid).
