# 1. Plan
<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 34 53" src="https://github.com/user-attachments/assets/43c9461c-eee3-465a-b6d7-1c41c6fac810" />
<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 35 03" src="https://github.com/user-attachments/assets/852d0918-52a9-43f5-9a04-53d6ea178cee" />
<img width="270" height="606" alt="Captura de Tela 2025-11-21 às 16 35 10" src="https://github.com/user-attachments/assets/4cd82222-4e29-4657-a998-325ea96130a1" />


# 2. Developed features

## Results Description

During this sprint, the team successfully completed all planned features, focusing on account management, money management, groups, stock management, and task notifications. Notably, features related to user notifications and group interactions were finalized, improving overall user experience and system functionality.

### New Features (Planned)
- **Dashboard**: Users now have access to an overview of the entire House as soon as they log-in.
- **Account Management:** Users can adjust settings and login with Google. Password reset functionality is also available.
- **Money Management:** Users can view a summary of total and individual expenses, see how much each person owes or is owed, and automatically split expenses among chosen members.
- **Groups:** Users can control access to group information and view other users in a household. Additionally, admins were created with the ability to remove users from a house and promote them to admins.
- **Stock Management:** Users receive notifications for expiring items, ensuring better inventory tracking.
- **Scrum / Tasks:** Users can assign tasks to a specific user, receive notifications when tasks are completed, and categorize tasks by estimated size.
- **Group Chat:** Users can send and receive messages in real time within a group.

### Unexpected Features
- **Account Management:** Users can visualize the terms and conditions.
- **Group Chat:** Users can reply, delete and even edit messages in real time within a group, not just send messages.
- **Groups:** Admins can also edit the house name and delete their house.


### Notes
- All planned tasks for this sprint were completed successfully, improving user management, task tracking, and household/group collaboration.

### Video


https://github.com/user-attachments/assets/2850339a-2c68-4c79-b610-1bc0ef1a96cc



This sprint’s demo video showcases the most significant new features, presented in the following order:

1. **Dashboard UI enhancement** - Overviewing the current state of the household's Taskboard, Pantry and Expenses
2. **Expense overview and management** - Viewing total and individual expenses, splitting expenses among members, and tracking owed amounts.
3. **Group controls** - Managing access to household information, viewing users in a group, and leaving a household.
4. **Stock notifications** - Receiving alerts for items nearing expiration.
5. **Scrum enhancements** - Assigning tasks to specific users, receiving task completion notifications, and categorizing tasks by estimated size.
6. **Group Chat** - Sending and receiving messages in real time within a household group.


# 3. Project Overview
This is how the project looked at the end of our sprint

<img width="920" height="677" alt="Captura de ecrã 2025-12-05 184101" src="https://github.com/user-attachments/assets/ead82387-924a-493a-b5e2-d4da53ba2502" />

<img width="920" height="621" alt="Captura de ecrã 2025-12-05 184121" src="https://github.com/user-attachments/assets/d5313a51-383b-4e5d-8c54-2a7ab59bff35" />


# 4. Sprint Retrospective

## ✅ What Went Well

* Successfully delivered **all planned work**, plus several **additional improvements**.
* Added **more acceptance tests**, increasing overall reliability.
* Integrated **acceptance tests into the CI/CD pipeline**, ensuring automated validation.
* Achieved **higher unit test coverage**, improving confidence in the codebase.
* Improved **development server configuration**, making it easier for the teacher to review the project.
* CI/CD pipeline continues to run **smoothly and consistently**.

---

## 🔄 What We Should Do Differently

* Improve **branching discipline** - ensure each branch addresses **only one problem** or feature.
* Aim to **finish tasks earlier** to avoid coding during the retrospective day and "rush" the process.
* **Estimate tasks** more rigorously and more often to improve sprint planning accuracy.

---

## ❓ Open Questions / Puzzles

* How should we handle the **Get Started page**?
* Best approach for **barcode scanning** on the Pantry page?
* How to implement **multilanguage support (i18n)** effectively?
* Should we introduce **currency conversion**, and how would it work within the app?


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

