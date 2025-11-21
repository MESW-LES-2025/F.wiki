# 1. Plan

<img width="271" height="572" alt="Captura de Tela 2025-11-07 às 15 26 19" src="https://github.com/user-attachments/assets/a69b6745-fabc-4ab4-beeb-15f53f03afba" />
<img width="271" height="572" alt="Captura de Tela 2025-11-07 às 15 26 40" src="https://github.com/user-attachments/assets/209199f2-9c1c-485e-b054-fff60cc63988" />  
  
# 2. Developed features

## Results Description

During this sprint, the team successfully completed all planned features except for the notification for expiring items, which remains in progress and close to completion. We were also able to implement additional account management features related to user login, including changing passwords and updating user information.

### New Features (Planned)
- **House:** Users can quickly switch between Houses in a dropdown located in the header of house-related tabs 
- **Money Management:** Users can record expenses for a House with details such as amount, payer, description, and category. They can also view a list of all expenses and split their expenses between multiple members of the group.
- **Scrum / Tasks:** Fixed the relation between Tasks and Houses, linking each task to it's correct house. Users can now view a list of completed tasks and view tasks organized by status.
- **Groups:** Users can receive an invite, create a household group, and invite other users to their group.
- **Account Management:** Users can update their profile picture and change their password.
- **CICD / Deployment:** Deployed backend and frontend to the staging server, and implemented centralized image storage and management solution.

### Unexpected Features
- Account Management: Users can change password, update user info; these were not part of the original sprint plan.

### Notes
- The pending notification feature is close to being finished and will be prioritized for the next sprint.

### Video



This sprint’s demo video showcases the most significant new features, presented in the following order:

1. **Profile Picture update** — Centralized storage implemented and API updated.
2. **Drag-and-drop task status updates** — moving tasks between *To Do*, *Doing*, and *Done*.
3. **Task history view** — archiving and accessing the list of completed or archived tasks.
4. **Household context switching** — navigating between different houses via the Header and confirming correct data updates.
5. **Expenses module** — full CRUD functionality and the corresponding UI.
6. **Profile updates** — modifying expense-related user information on his profile.
7. **Household invitations** — inviting users to a house and accepting group invitations.
8. **User-task integration** — demonstrating that newly invited users can be assigned to tasks, revisiting the task CRUD to confirm everything works with the updated membership.
9. **Task filters** — Filtering tasks by timestamps, assignees and status


https://github.com/user-attachments/assets/1f2ca350-f805-467b-98fb-67d34c9f5d0c




# 3. Project Overview
This is how the project looked at the end of our sprint
<img width="1465" height="702" alt="Captura de Tela 2025-11-21 às 16 15 47" src="https://github.com/user-attachments/assets/288babac-1231-4d5d-8bae-db10d26e2534" />
<img width="262" height="610" alt="Captura de Tela 2025-11-21 às 16 16 17" src="https://github.com/user-attachments/assets/799de080-39fb-41a5-9dcb-05eab0ef93a6" />
<img width="262" height="610" alt="Captura de Tela 2025-11-21 às 16 16 28" src="https://github.com/user-attachments/assets/1e0fe379-1322-4ba6-b0e5-8e5b51376e77" />
<img width="262" height="610" alt="Captura de Tela 2025-11-21 às 16 16 43" src="https://github.com/user-attachments/assets/d891aa39-22e6-4d26-a48f-8c295189bce7" />
<img width="262" height="610" alt="Captura de Tela 2025-11-21 às 16 16 53" src="https://github.com/user-attachments/assets/11cf3c16-35b0-4285-96d7-e40888263c93" />



# 4. Retrospective

### Did Well
* Resolved all compatibility issues with Docker, ensuring smooth local and CI/CD environments.  
* Aligned chosen sprint issues better with project priorities.  
* Added automated checks in GitHub workflows to prevent deploy failures and improve pipeline reliability.  
* Successfully delivered nearly all planned features within the sprint timeframe, leaving little to no work left to do in the remaining issue.  

### Do Differently
* Implement Acceptance Tests incrementally during feature development rather than at the end of the sprint, to reduce confusion and catch issues earlier.  


### Puzzles
* How should we schedule notifications for expired items? Should we use a background job queue, cron-like scheduler, or another approach?  
* What email service and strategy will we use for critical features such as password recovery, user invitations, and other transactional emails?


# 5. Unit/Acceptance Tests Coverage
### Unit Tests

Test Suites: 17 passed, 17 total<br>
Tests:       195 passed, 195 total<br>
Snapshots:   0 total<br>
Time:        4.105 s

| File                          | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                   |
|------------------------------|---------|----------|---------|---------|--------------------------------------|
| **All files**                | 🟩 75.85 | 🟨 64.52 | 🟩 77.63 | 🟩 77.24 |                                      |
| src                          | 🟥 30.95 | 🟥 30 | 🟩 75 | 🟥 25 |                                      |
| ├─ app.controller.ts         | 🟩 100 | 🟩 75 | 🟩 100 | 🟩 100 | 6                                    |
| ├─ app.module.ts             | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-30                                 |
| ├─ app.service.ts            | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ main.ts                   | 🟥 0 | 🟥 0 | 🟥 0 | 🟥 0 | 1-47                                 |
| src/auth                     | 🟩 78.33 | 🟩 73.52 | 🟩 78.94 | 🟩 80.35 |                                      |
| ├─ auth.controller.ts        | 🟩 96 | 🟨 68.75 | 🟩 85.71 | 🟩 95.65 | 79                                   |
| ├─ auth.module.ts            | 🟥 0 | 🟥 0 | 🟩 100 | 🟥 0 | 1-23                                 |
| ├─ auth.service.ts           | 🟩 100 | 🟩 93.33 | 🟩 100 | 🟩 100 | 22                                   |
| └─ users.controller.ts       | 🟥 0 | 🟥 0 | 🟥 0 | 🟥 0 | 1-68                                 |
| src/auth/dto                 | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ change-password.dto.ts    | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ login.dto.ts              | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ refresh-token.dto.ts      | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ register.dto.ts           | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/auth/guards              | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ jwt-auth.guard.ts         | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/auth/strategies          | 🟥 0 | 🟥 0 | 🟥 0 | 🟥 0 |                                      |
| └─ jwt.strategy.ts           | 🟥 0 | 🟥 0 | 🟥 0 | 🟥 0 | 1-25                                 |
| src/expense                  | 🟩 79.56 | 🟨 70.27 | 🟩 94.11 | 🟩 80 |                                      |
| ├─ expense.controller.ts     | 🟩 100 | 🟩 76.47 | 🟩 100 | 🟩 100 | 31-56,71-92                           |
| ├─ expense.module.ts         | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12                                 |
| └─ expense.service.ts        | 🟩 81.25 | 🟨 65 | 🟩 90.9 | 🟩 80 | 217-224,232-237,243-255,266           |
| src/expense/dto              | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ create-expense.dto.ts     | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-expense.dto.ts     | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/house                    | 🟩 87.5 | 🟨 74.19 | 🟩 100 | 🟩 89.79 |                                      |
| ├─ house.controller.ts       | 🟩 100 | 🟨 62.5 | 🟩 100 | 🟩 100 | 18-44                                |
| ├─ house.module.ts           | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-11                                 |
| └─ house.service.ts          | 🟩 100 | 🟩 86.66 | 🟩 100 | 🟩 100 | 15                                   |
| src/house/dto                | 🟥 50 | 🟩 100 | 🟩 100 | 🟥 50 |                                      |
| ├─ create-house.dto.ts       | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-house.dto.ts       | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-4                                  |
| src/notifications            | 🟩 80 | 🟨 64.81 | 🟩 100 | 🟩 84.61 |                                      |
| ├─ notifications.controller.ts | 🟩 100 | 🟨 60.71 | 🟩 100 | 🟩 100 | 21-68                                |
| ├─ notifications.module.ts   | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-10                                 |
| └─ notifications.service.ts  | 🟩 81.81 | 🟨 69.23 | 🟩 100 | 🟩 86.2 | 49-51,106                             |
| src/notifications/dto        | 🟨 70.83 | 🟥 44.44 | 🟥 0 | 🟨 73.91 |                                      |
| ├─ create-notification.dto.ts| 🟨 73.33 | 🟥 40 | 🟥 0 | 🟨 78.57 | 46-49                                |
| ├─ find-all-by-user.dto.ts   | 🟩 100 | 🟨 50 | 🟩 100 | 🟩 100 | 10-14                                |
| └─ update-notification.dto.ts| 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-4                                  |
| src/pantry                   | 🟩 77.33 | 🟨 65 | 🟩 100 | 🟩 77.94 |                                      |
| ├─ pantry.controller.ts      | 🟩 100 | 🟨 66.66 | 🟩 100 | 🟩 100 | 18-40                                |
| ├─ pantry.module.ts          | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-10                                 |
| └─ pantry.service.ts         | 🟩 79.24 | 🟨 64.28 | 🟩 100 | 🟨 78 | ...7,116-132,145,180,193-199          |
| src/pantry-item              | 🟩 89.87 | 🟨 67.74 | 🟩 100 | 🟩 91.54 |                                      |
| ├─ pantry-item.controller.ts | 🟩 100 | 🟨 60.71 | 🟩 100 | 🟩 100 | 22-68                                |
| ├─ pantry-item.module.ts     | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-9                                  |
| └─ pantry-item.service.ts    | 🟩 95.83 | 🟨 73.52 | 🟩 100 | 🟩 95.45 | 60,94                                |
| src/pantry-item/dto          | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ create-pantry-item.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-pantry-item.dto.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/pantry/dto               | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-pantry.dto.ts      | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/prisma                   | 🟨 38.46 | 🟩 100 | 🟥 0 | 🟥 33.33 |                                      |
| ├─ prisma.module.ts          | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-10                                 |
| └─ prisma.service.ts         | 🟨 62.5 | 🟩 100 | 🟥 0 | 🟨 50 | 10-18                                |
| src/shared                   | 🟩 83.33 | 🟩 100 | 🟥 0 | 🟩 83.33 |                                      |
| ├─ function-verify-string.ts | 🟥 50 | 🟩 100 | 🟥 0 | 🟥 50 | 2                                    |
| ├─ notification-constants.ts | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ pantry-constants.ts       | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| src/shared/image             | 🟨 38.46 | 🟩 100 | 🟥 0 | 🟥 33.33 |                                      |
| ├─ image.module.ts           | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-8                                  |
| └─ image.service.ts          | 🟨 62.5 | 🟩 100 | 🟥 0 | 🟨 50 | 11-27                                |
| src/shared/image/providers   | 🟥 12.5 | 🟥 0 | 🟥 0 | 🟥 12.5 |                                      |
| └─ cloudinary.provider.ts    | 🟥 12.5 | 🟥 0 | 🟥 0 | 🟥 12.5 | 9-57                                 |
| src/tasks                    | 🟨 63.11 | 🟥 52.87 | 🟨 56 | 🟨 64.03 |                                      |
| ├─ tasks.controller.ts       | 🟩 89.28 | 🟩 78.94 | 🟩 75 | 🟩 88.46 | 83,130,142                            |
| ├─ tasks.module.ts           | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12                                 |
| └─ tasks.service.ts          | 🟨 59.77 | 🟥 45.58 | 🟥 47.05 | 🟨 60.24 | ...7,178-285,327,337,461-513          |
| src/tasks/dto                | 🟩 100 | 🟨 83.33 | 🟩 100 | 🟩 100 |                                      |
| ├─ create-task.dto.ts        | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-task.dto.ts        | 🟩 100 | 🟨 75 | 🟩 100 | 🟩 100 | 51                                   |
| src/user                     | 🟩 91.26 | 🟩 75.23 | 🟩 92.85 | 🟩 92.78 |                                      |
| ├─ user.controller.ts        | 🟩 96 | 🟥 57.77 | 🟩 85.71 | 🟩 95.65 | 66                                   |
| ├─ user.module.ts            | 🟥 0 | 🟩 100 | 🟩 100 | 🟥 0 | 1-12                                 |
| └─ user.service.ts           | 🟩 100 | 🟩 88.33 | 🟩 100 | 🟩 100 | 18-19,58-60,194                      |
| src/user/dto                 | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ invite-to-house.dto.ts    | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| ├─ join-house.dto.ts         | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |
| └─ update-user.dto.ts        | 🟩 100 | 🟩 100 | 🟩 100 | 🟩 100 |                                      |

### Acceptance Tests

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/f45dc16e-7351-43ca-bbad-b0c7e37d9d93" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/95620b95-9fae-4903-a931-a248f97fd90f" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/3d5fe60f-be4f-451f-922a-766b5cbdc893" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/e207e967-0207-4588-819d-d76a82640e36" width="250"></td>
  </tr>
</table>

