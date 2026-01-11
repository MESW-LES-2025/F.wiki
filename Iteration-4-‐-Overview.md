# 1. Plan

<img width="1565" height="320" alt="Captura de ecrã 2025-12-05 185100" src="https://github.com/user-attachments/assets/fd6a907e-9df6-49c7-91fb-2a6806890dbf" />

This sprint focused primarily on **consolidation, quality improvements, and UX refinements**, rather than introducing large new feature sets. The sprint backlog included tasks related to testing, UI data consistency, notifications, account configuration, and Scrum process organization.

The planned work covered:
- Improvements to **group chat notifications**
- Enhancements in **money management logic**
- Refinement of **account management and onboarding**
- Strengthening **unit and acceptance test coverage**
- UI polishing and replacement of dummy data
- Better structuring of **Scrum-related recurring tasks**

Overall sprint estimation was aligned with the team’s velocity, with tasks ranging from small UI fixes to high-priority testing improvements.

---

# 2. Developed Features

## Results Description

During this sprint, the team focused on **stabilizing and refining the platform**, improving reliability, user experience, and development process maturity. Rather than expanding the feature surface, the sprint emphasized **correctness, completeness, and maintainability** of existing functionality.

Several critical areas, especially testing and notifications, were strengthened, ensuring the app is more robust and production-ready.

### New Features

- **Group Chat**
  - Users are now **notified when new messages arrive**, improving real-time awareness and engagement within groups.

- **Money Management**
  - Expense splitting logic was enhanced to allow **custom percentage shares per member**, increasing flexibility and fairness when managing shared expenses.

- **Account Management**
  - Users can now **adjust their settings and profile information** more comprehensively.
  - Introduction of a **“Get Started” page** to improve onboarding and first-time user experience.

- **UI Improvements**
  - Replaced remaining **dummy UI data with real backend data**, ensuring consistency between frontend and backend behavior.

- **Scrum / Task Organization**
  - Defined and structured **daily, weekly, and monthly Scrum tasks**, improving internal process clarity and accountability.

- **Testing & Quality**
  - Added **additional unit tests**, increasing code coverage and confidence.
  - Expanded **acceptance test scenarios**, ensuring better validation of end-to-end user flows.
  - Conducted a full **application review and testing cycle** to detect regressions and edge cases.

### Notes

- This sprint significantly improved **code reliability and UX coherence**.
- Testing became a central focus, laying groundwork for smoother future development.
- The platform is now in a more stable state, suitable for further feature expansion.

---

### Video

This sprint's video showcases:

* Dashboard video showcasing bug fixes (removed unused buttons and filters)
* Expenses feature with custom expense splitting
* Pantry bug fixes (new items are now editable instead of non-functioning)
* New notification features
* Real-Time chat review
* Notifications page
* Notifications page with new types of notifications
* Get Started Page


https://github.com/user-attachments/assets/a05d8f7d-6851-4c78-b67c-0b936ca0c292

---

# 3. Project Overview

At the end of this sprint, the project reflects a **more polished and stable version** of the platform:

- UI components are now fully backed by real data.
- Core user flows (account management, expenses, chat, tasks) are more consistent and reliable.
- Test coverage has improved, reducing the likelihood of regressions.
- Onboarding and configuration flows are clearer for new users.

Overall, the system feels **more cohesive, predictable, and production-ready** than in the previous sprint.

The final "DONE" column in our application is presented below. Note that the User Stories developes throughout this Iteration (4) are in the first image (1 to 11).

<img width="1838" height="544" alt="Captura de ecrã 2025-12-19 163040" src="https://github.com/user-attachments/assets/f05210c7-5109-48f2-831a-45f28e5fd8fc" />
<img width="1823" height="464" alt="Captura de ecrã 2025-12-19 163056" src="https://github.com/user-attachments/assets/a5031750-cfe8-4392-b60e-46dd6dbac537" />
<img width="1806" height="507" alt="Captura de ecrã 2025-12-19 163104" src="https://github.com/user-attachments/assets/1c99e7b4-d597-4e6d-83b8-f92de098f22b" />
<img width="1795" height="509" alt="Captura de ecrã 2025-12-19 163116" src="https://github.com/user-attachments/assets/1ee6e260-b0be-46ec-9b86-11fc41149c3b" />
<img width="1817" height="510" alt="Captura de ecrã 2025-12-19 163138" src="https://github.com/user-attachments/assets/9d93e4fd-a505-4f1c-82ea-06c392e3864b" />

---

# 4. Sprint Retrospective

## ✅ What Went Well

- Successfully delivered **all planned backlog items**.
- Significant improvement in **unit and acceptance test coverage**.
- Enhanced **notification mechanisms**, improving real-time user feedback.
- Improved **onboarding experience** with the Get Started page.
- UI consistency increased by fully removing dummy data.
- Better definition of **Scrum recurring tasks**, helping team organization.

---

## 🔄 What We Should Do Differently

- Start **testing-related tasks earlier** in the sprint to avoid last-minute pressure.
- Continue refining **task estimation**, especially for review and testing-heavy items.
- Improve coordination between frontend and backend changes to reduce rework.

---

## ❓ Open Questions / Puzzles

- Should notification preferences be **user-configurable**?
- How far should onboarding go before becoming intrusive?
- What is the ideal balance between **test coverage and development speed**?
- Are there other areas of the UI still relying too heavily on implicit assumptions?


# 5. Unit/Acceptance Tests Coverage
### Unit Tests

| File | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|------|---------|----------|---------|---------|------------------|
| All files | 90.17 | 79.53 | 92 | 91.57 | |
| src | 28.26 | 30 | 75 | 22.5 | |
| src/app.controller.ts | 100 | 75 | 100 | 100 | 6 |
| src/app.module.ts | 0 | 100 | 100 | 0 | 1-34 |
| src/app.service.ts | 100 | 100 | 100 | 100 | |
| src/main.ts | 0 | 0 | 0 | 0 | 1-51 |
| src/auth | 93.91 | 82.78 | 96.66 | 94.64 | |
| src/auth/auth.controller.ts | 95.91 | 66.66 | 92.85 | 95.74 | 143,178 |
| src/auth/auth.module.ts | 0 | 0 | 100 | 0 | 1-26 |
| src/auth/auth.service.ts | 100 | 93.68 | 100 | 100 | 44-45,257-265,372 |
| src/auth/dto | 100 | 100 | 100 | 100 | |
| src/auth/guards | 76.92 | 0 | 0 | 66.66 | |
| src/auth/guards/google-auth.guard.ts | 62.5 | 0 | 0 | 50 | 7-11 |
| src/auth/guards/jwt-auth.guard.ts | 100 | 100 | 100 | 100 | |
| src/auth/strategies | 100 | 78.57 | 100 | 100 | |
| src/auth/strategies/google.strategy.ts | 100 | 80 | 100 | 100 | 8-12 |
| src/auth/strategies/jwt.strategy.ts | 100 | 75 | 100 | 100 | 8-12 |
| src/chat | 92.62 | 82.17 | 100 | 93.75 | |
| src/chat/chat.controller.ts | 100 | 64.28 | 100 | 100 | 27-83,99 |
| src/chat/chat.module.ts | 0 | 100 | 100 | 0 | 1-12 |
| src/chat/chat.service.ts | 98.88 | 94.91 | 100 | 98.8 | 195 |
| src/chat/dto | 95 | 100 | 0 | 95 | |
| src/expense | 97.38 | 86.14 | 100 | 98.03 | |
| src/expense/expense.controller.ts | 100 | 77.77 | 100 | 100 | 30-105,127-142,157-178 |
| src/expense/expense.module.ts | 0 | 100 | 100 | 0 | 1-12 |
| src/expense/expense.service.ts | 100 | 90.17 | 100 | 100 | 12,357,407,488,502-524,672-693 |
| src/house | 92.63 | 75.36 | 100 | 94.31 | |
| src/house/house.controller.ts | 100 | 58.33 | 100 | 100 | 21-109 |
| src/house/house.module.ts | 0 | 100 | 100 | 0 | 1-11 |
| src/house/house.service.ts | 100 | 93.93 | 100 | 100 | 17 |
| src/notifications | 91.3 | 73.33 | 100 | 93.44 | |
| src/pantry | 93.75 | 86.48 | 100 | 95.2 | |
| src/pantry/pantry.service.ts | 97.01 | 80 | 100 | 98.38 | 142 |
| src/prisma | 61.53 | 100 | 100 | 66.66 | |
| src/shared | 100 | 100 | 100 | 100 | |
| src/shared/websockets | 41.66 | 100 | 0 | 37.5 | |
| src/tasks | 83.88 | 79.88 | 72.13 | 86.05 | |
| src/tasks/tasks.service.ts | 85.78 | 81.75 | 71.11 | 88.39 | 121,149-175,229,255,275,302,322,335,345,515-533,543,567-590,689 |
| src/user | 94.16 | 78.29 | 100 | 95.41 | |

Test Suites: 32 passed, 32 total

Tests: 445 passed, 445 total


### Acceptance Tests
<img width="987" height="621" alt="Captura de Tela 2025-12-19 às 16 18 59" src="https://github.com/user-attachments/assets/c7fd031f-48d1-4f3d-935a-810e0629335d" />
<img width="987" height="347" alt="Captura de Tela 2025-12-19 às 16 19 20" src="https://github.com/user-attachments/assets/78cb409c-1cc1-48f7-a7d6-a2626d3db717" />
<img width="983" height="739" alt="Captura de Tela 2025-12-19 às 16 22 16" src="https://github.com/user-attachments/assets/682d3494-3589-4e20-8092-134a5b166e09" />
<img width="983" height="759" alt="Captura de Tela 2025-12-19 às 16 20 42" src="https://github.com/user-attachments/assets/4474e2e7-c520-442f-bc5e-b7bbe642d7e7" />
<img width="983" height="640" alt="Captura de Tela 2025-12-19 às 16 20 59" src="https://github.com/user-attachments/assets/134af270-57fb-4d9a-9e8c-a076dd8a5799" />
<img width="983" height="478" alt="Captura de Tela 2025-12-19 às 16 19 40" src="https://github.com/user-attachments/assets/8e2c7cdc-6a1f-4048-af4c-8a623bc77a89" />
<img width="983" height="346" alt="Captura de Tela 2025-12-19 às 16 20 00" src="https://github.com/user-attachments/assets/0d03be47-ee9c-4ccb-a870-359612757c7e" />


### SonarQube Coverage

See the analysis [here](https://sonarcloud.io/project/overview?id=concordia)

<img width="1728" alt="image" src="https://github.com/user-attachments/assets/43445fe0-918e-4344-892a-7b2cc7eb04bc" />


