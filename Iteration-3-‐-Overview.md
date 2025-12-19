# 1. Plan

This sprint focused primarily on **consolidation, quality improvements, and UX refinements**, rather than introducing large new feature sets. The sprint backlog included tasks related to testing, UI data consistency, notifications, account configuration, and Scrum process organization.

The planned work covered:
- Improvements to **group chat notifications**
- Enhancements in **money management logic**
- Refinement of **account management and onboarding**
- Strengthening **unit and acceptance test coverage**
- UI polishing and replacement of dummy data
- Better structuring of **Scrum-related recurring tasks**

Overall sprint estimation was aligned with the team’s velocity, with tasks ranging from small UI fixes to high-priority testing improvements.

<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 34 53" src="https://github.com/user-attachments/assets/43c9461c-eee3-465a-b6d7-1c41c6fac810" />
<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 35 03" src="https://github.com/user-attachments/assets/852d0918-52a9-43f5-9a04-53d6ea178cee" />
<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 35 10" src="https://github.com/user-attachments/assets/4cd82222-4e29-4657-a998-325ea96130a1" />



# 2. Developed Features

## Results Description

During this sprint, the team focused on **stabilizing and refining the platform**, improving reliability, user experience, and development process maturity. Rather than expanding the feature surface, the sprint emphasized **correctness, completeness, and maintainability** of existing functionality.

Several critical areas — especially testing and notifications — were strengthened, ensuring the application is more robust and production-ready.

### New Features / Improvements (Planned)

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

# 3. Project Overview

At the end of this sprint, the project reflects a **more polished and stable version** of the platform:

- UI components are now fully backed by real data.
- Core user flows (account management, expenses, chat, tasks) are more consistent and reliable.
- Test coverage has improved, reducing the likelihood of regressions.
- Onboarding and configuration flows are clearer for new users.

Overall, the system feels **more cohesive, predictable, and production-ready** than in the previous sprint.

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

File | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-- | -- | -- | -- | -- | --
All files | 🟩 88.52 | 🟩 76.69 | 🟩 89.92 | 🟩 89.82 |  
src | 🟥 29.54 | 🟥 30 | 🟩 75 | 🟥 23.68 |  
├─ app.controller.ts | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 | 6
├─ app.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-34
├─ app.service.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ main.ts | 🟥 0 | 🟥 0 | 🟥 0 | 🟥 0 | 1-47
src/auth | 🟩 92.64 | 🟩 76.64 | 🟩 100 | 🟩 93.43 |  
├─ auth.controller.ts | 🟩 100 | 🟨 70 | 🟩 100 | 🟩 100 | 32-136
├─ auth.module.ts | 🟥 0 | 🟥 0 | 🟩 100 | 🟥 0 | 1-26
└─ auth.service.ts | 🟩 97.97 | 🟩 82.35 | 🟩 100 | 🟩 97.94 | 98,106,510
src/auth/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ change-password.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ forgot-password.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ login.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ refresh-token.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ register.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ reset-password.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ verify-email.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/auth/guards | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ jwt-auth.guard.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/auth/strategies | 🟩 100 | 🟩 81.25 | 🟩 100 | 🟩 100 |  
├─ google.strategy.ts | 🟩 100 | 🟩 83.33 | 🟩 100 | 🟩 100 | 8-12
└─ jwt.strategy.ts | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 | 8-12
src/chat | 🟩 93.16 | 🟩 82.1 | 🟩 100 | 🟩 94.39 |  
├─ chat.controller.ts | 🟩 100 | 🟨 64.28 | 🟩 100 | 🟩 100 | 27-83,99
├─ chat.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12
└─ chat.service.ts | 🟩 100 | 🟩 96.22 | 🟩 100 | 🟩 100 | 17
src/chat/dto | 🟩 95 | 🟩 100 | 🟥 0 | 🟩 95 |  
├─ create-chat-message.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ mark-messages-read.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ read-chat-messages.dto.ts | 🟩 85.71 | 🟩 100 | 🟥 0 | 🟩 85.71 | 11
└─ update-chat-message.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/expense | 🟩 95.18 | 🟩 80.12 | 🟩 90.56 | 🟩 95.79 |  
├─ expense.controller.ts | 🟩 100 | 🟩 77.77 | 🟩 100 | 🟩 100 | 31-106,128-143,158-179
├─ expense.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12
└─ expense.service.ts | 🟩 97.64 | 🟩 81.37 | 🟩 88.37 | 🟩 97.56 | 251,441,579,583,798
src/expense/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ create-expense.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-expense.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/house | 🟩 92.63 | 🟩 75.36 | 🟩 100 | 🟩 94.31 |  
├─ house.controller.ts | 🟩 100 | 🟥 58.33 | 🟩 100 | 🟩 100 | 21-110
├─ house.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-11
└─ house.service.ts | 🟩 100 | 🟩 93.93 | 🟩 100 | 🟩 100 | 17
src/house/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ create-house.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-house.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/notifications | 🟩 91.66 | 🟩 75.75 | 🟩 100 | 🟩 93.75 |  
├─ notifications.controller.ts | 🟩 100 | 🟥 59.37 | 🟩 100 | 🟩 100 | 21-76
├─ notifications.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-10
└─ notifications.service.ts | 🟩 100 | 🟩 91.17 | 🟩 100 | 🟩 100 | 8,51-52
src/notifications/dto | 🟩 88 | 🟥 55.55 | 🟩 100 | 🟩 87.5 |  
├─ create-notification.dto.ts | 🟩 100 | 🟨 60 | 🟩 100 | 🟩 100 | 13-18
├─ find-all-by-user.dto.ts | 🟩 100 | 🟥 50 | 🟩 100 | 🟩 100 | 10-14
└─ update-notification.dto.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-4
src/pantry | 🟩 94.26 | 🟩 86.48 | 🟩 100 | 🟩 95.13 |  
├─ pantry-monitor.service.ts | 🟩 100 | 🟩 91.42 | 🟩 100 | 🟩 100 | 9,75
├─ pantry-notification.logic.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ pantry.controller.ts | 🟩 100 | 🟨 66.66 | 🟩 100 | 🟩 100 | 18-40
├─ pantry.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-13
└─ pantry.service.ts | 🟩 98.43 | 🟩 80 | 🟩 100 | 🟩 98.33 | 219
src/pantry-item | 🟩 89.87 | 🟨 67.74 | 🟩 100 | 🟩 91.54 |  
├─ pantry-item.controller.ts | 🟩 100 | 🟨 60.71 | 🟩 100 | 🟩 100 | 22-68
├─ pantry-item.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-9
└─ pantry-item.service.ts | 🟩 95.83 | 🟩 73.52 | 🟩 100 | 🟩 95.45 | 60,94
src/pantry-item/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ create-pantry-item.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-pantry-item.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/pantry/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-pantry.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/prisma | 🟨 61.53 | 🟩 100 | 🟩 100 | 🟨 66.66 |  
├─ prisma.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-10
└─ prisma.service.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/shared | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ function-verify-string.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ notification-constants.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ pantry-constants.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/shared/email | 🟨 70.58 | 🟩 100 | 🟩 100 | 🟩 76.92 |  
├─ email.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-8
└─ email.service.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/shared/image | 🟨 61.53 | 🟩 100 | 🟩 100 | 🟨 66.66 |  
├─ image.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-8
└─ image.service.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
src/shared/image/providers | 🟩 93.75 | 🟩 80 | 🟩 100 | 🟩 93.75 |  
└─ cloudinary.provider.ts | 🟩 93.75 | 🟩 80 | 🟩 100 | 🟩 93.75 | 32
src/shared/websockets | 🟥 41.66 | 🟩 100 | 🟥 0 | 🟥 37.5 |  
├─ websocket.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-8
└─ websocket.service.ts | 🟨 71.42 | 🟩 100 | 🟥 0 | 🟨 60 | 10-26
src/shared/websockets/providers | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 |  
└─ pusher.provider.ts | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 | 32
src/tasks | 🟩 74.87 | 🟩 73.5 | 🟥 58.53 | 🟩 76.63 |  
├─ tasks.controller.ts | 🟩 89.28 | 🟩 78.94 | 🟩 75 | 🟩 88.46 | 83,130,142
├─ tasks.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-13
└─ tasks.service.ts | 🟩 76.07 | 🟩 72.72 | 🟥 54.54 | 🟩 77.63 | 88,105,107,538,549,591,611,630,662,690-740,802-857
src/tasks/dto | 🟩 100 | 🟩 83.33 | 🟩 100 | 🟩 100 |  
├─ create-task.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-task.dto.ts | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 | 61-70
src/user | 🟩 88.42 | 🟩 72.72 | 🟩 100 | 🟩 89.56 |  
├─ user.controller.ts | 🟩 100 | 🟥 58.49 | 🟩 100 | 🟩 100 | 26-98
├─ user.module.ts | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12
└─ user.service.ts | 🟩 92.94 | 🟩 83.82 | 🟩 100 | 🟩 92.77 | 301-320
src/user/dto | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ invite-to-house.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ join-house.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
├─ leave-house.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  
└─ update-user.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |  


<hr>
<p><strong>Test Summary:</strong></p>
<ul>
<li><strong>Test Suites:</strong> 30 passed, 30 total</li>
<li><strong>Tests:</strong> 366 passed, 366 total</li>
<li><strong>Snapshots:</strong> 0 total</li>
<li><strong>Time:</strong> 14.446 s (estimated 22 s)</li>
</ul>



### Acceptance Tests

<table>
  <tr>
    <td><img width="923" height="882" alt="Captura de ecrã 2025-12-05 162532" src="https://github.com/user-attachments/assets/d16ace7d-7b2d-4831-a588-474fa4784360" /></td>
    <td><img width="926" height="865" alt="Captura de ecrã 2025-12-05 162556" src="https://github.com/user-attachments/assets/0aa6b87f-e4b2-42ca-a78d-37fbb4c09586" /></td>
  </tr>
  <tr>
    <td><img width="925" height="853" alt="Captura de ecrã 2025-12-05 162613" src="https://github.com/user-attachments/assets/0f40a717-6bbd-4523-b970-124d9f705df6" /></td>
    <td><img width="923" height="573" alt="Captura de ecrã 2025-12-05 162625" src="https://github.com/user-attachments/assets/33379679-43d3-4552-9bc9-41c2d2b80170" /></td>
  </tr>
</table>

<p><strong>Test Summary:</strong></p>
<ul>
<li><strong>Tests:</strong> 50 passed, 50 total</li>
<li><strong>Time:</strong> 2.3m </li>
</ul>

