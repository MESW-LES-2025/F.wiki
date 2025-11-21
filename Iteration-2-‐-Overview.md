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




# 3. Retrospective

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


# 4. Unit/Acceptance Tests Coverage

Unit Tests:

Acceptance Tests:

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/f45dc16e-7351-43ca-bbad-b0c7e37d9d93" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/95620b95-9fae-4903-a931-a248f97fd90f" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/3d5fe60f-be4f-451f-922a-766b5cbdc893" width="250"></td>
    <td><img src="https://github.com/user-attachments/assets/e207e967-0207-4588-819d-d76a82640e36" width="250"></td>
  </tr>
</table>

