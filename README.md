# MissionOS

A demo web app for planning a space mission: requirements, risks, tests and documents in one place.

![MissionOS sign-in page](docs/images/sign-in.png)

I built it to practise systems engineering on paper and in code. It has eleven screens, such as requirements, a traceability matrix, a risk list and a simulator.

## What is real and what is not

- **The missions are invented.** The six missions, their requirements and risks are sample data in `src/core/data.js`.
- **There is no AI model.** The requirement quality score comes from simple written rules.
- The documents follow the IEEE 830 layout for a requirements specification.

## Run it

```bash
git clone https://github.com/rajmodi262/MissionOS-Systems-Engineering-Platform.git
cd MissionOS-Systems-Engineering-Platform
npm install
npm run dev
```

## Documents

- [Requirements specification](docs/SRS_Document.md)
- [Architecture](docs/Architecture_Document.md)
- [Test plan](docs/Test_Plan.md), 58 written test cases
- [UML diagrams](docs/UML_Diagrams.md), eight in total

![Class diagram](docs/diagrams/class_diagram.png)

## Built with

JavaScript, Vite, Canvas 2D, Chart.js. Selenium is set up for browser tests.

## How it works inside

```mermaid
flowchart LR
  D["Sample missions<br/>data.js"] --> S["State"] --> R["Router"] --> V["Eleven screens"]
  V --> E["Events"] --> S
  Q["Written rules"] --> V
```

## Limits

- Data is kept in the browser only. There is no server and no real sign-in.
- **The traceability matrix and the N² matrix are placeholders.** Their cells are filled at random and change on each visit.
- Changes to requirements and documents are lost when you leave the screen.
- The browser tests need ChromeDriver and are not part of the automatic build check. Three of the twelve groups still look for old element names and fail.
