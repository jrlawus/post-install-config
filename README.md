<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How To Configure osTicket, post-installation](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (25H2)

<h2>Post-Install Configuration Objectives</h2>

- Item 1
- Item 2
- Item 3
- Item 4
- Item 5

<h2>Configuration Steps</h2>

<p>
Configure Roles (for grouping permissions)
<p>Let's create a new role called Supreme Admin 
<p>To start, go to Admin Panel -> Agents -> Roles -> Add New Role
<img width="1246" height="381" alt="image" src="https://github.com/user-attachments/assets/d810a6cb-02d8-435c-a8e8-a442891bb840" />
<img width="1236" height="565" alt="image" src="https://github.com/user-attachments/assets/ed057f5e-4448-4084-a625-1c1943abf7a3" />
<p>Next, we will set the permissions for this newly created role
<img width="1234" height="709" alt="image" src="https://github.com/user-attachments/assets/cd778f99-17e5-45c1-a139-718c3a9e6005" />
<br />

Configure Departments (Ticket Visibility, Help Desk vs SysAdmins, vs Networking)
<p>Let's differentiate between which department has access to certain help desk tickets. We'll create a SysAdmins department for this example.
<p>To start, go to Admin Panel -> Agents -> Departments -> Add New Department 
<img width="1244" height="1130" alt="image" src="https://github.com/user-attachments/assets/fbca788d-0997-413e-a9ba-2d1dd3362a8c" />
<br />

Configure Teams
<p>Let's create a team consisting of members from different departments called "Online Banking"
<p>Start by going to Admin Panel -> Agents -> Teams -> Add New Team
<img width="1242" height="673" alt="image" src="https://github.com/user-attachments/assets/78ba51db-0475-4192-b469-6c1076903bd6" />
<br />

Allow anyone to create tickets
<p>Let's say you want end users to create their own tickets, start off by going to Admin Panel -> Settings -> User Settings (UNCHECK: Registration Required: Require registration and login to create tickets 
<img width="1223" height="685" alt="image" src="https://github.com/user-attachments/assets/ef77f157-7f1e-49e8-a322-2f5af712944d" />
<br />
  
Configure Agents
<p>Here is the process for adding new employees to the ticketing system.
<p>Start by going to Admin Panel -> Agents -> Add New
<img width="1238" height="340" alt="image" src="https://github.com/user-attachments/assets/734ef657-c0f1-499a-9723-067481c78878" />
<p>Let's name this one:
Jane (Dept: SysAdmins)
<img width="1228" height="955" alt="image" src="https://github.com/user-attachments/assets/6e3aad50-5e1e-4479-939c-9e65f07d129f" />
<img width="1236" height="535" alt="image" src="https://github.com/user-attachments/assets/86c9ad38-ca55-4253-a3ef-fa0ccf67e19d" />
<img width="1232" height="425" alt="image" src="https://github.com/user-attachments/assets/572c22b7-2c74-49be-9305-63f746d066e9" />
<br />
  
Configure Users
<p>Here is the process for adding users to the ticketing system.
<p>Go to Agent Panel -> Users -> Add New
<img width="1235" height="349" alt="image" src="https://github.com/user-attachments/assets/ed3ce5d5-6108-415f-b5b3-8deb89117d8d" />
<p>We'll call this one, Karen
<img width="1238" height="612" alt="image" src="https://github.com/user-attachments/assets/b20e3387-f2d6-4992-95b1-b4f4b23a030d" />
<br />

Configure SLA
<p>Next, we will configure SLA or Service Level Agreement. Essentially this is how much time you have to do a certain task, (exa. responding or settling a ticket)
<p>Start by going to Admin Panel -> Manage -> SLA
Sev-A (Grace Period: 1 hour, Schedule: 24/7)
<img width="1246" height="651" alt="image" src="https://github.com/user-attachments/assets/a481915c-a3a7-4fb1-8fe9-98fb0ace8930" />
Sev-B (Grace Period: 4 hours, Schedule: 24/7)
<img width="1236" height="655" alt="image" src="https://github.com/user-attachments/assets/4b84d833-4d7b-4f9d-bfd0-64c403c0b7ee" />
Sev-C (Grace Period: 8 hours, Business Hours)
<img width="1243" height="660" alt="image" src="https://github.com/user-attachments/assets/13b4a934-5e7a-4d3f-9073-016c5e14402d" />
<br />
  
Configure Help Topics (For when users create a ticket)
<p>When an employee or end user makes a ticket, these help topics will help organize them correctly.
<p>Start by going to Admin Panel -> Manage -> Help Topics
Business Critical Outage
<img width="1243" height="628" alt="image" src="https://github.com/user-attachments/assets/e1a834cf-09a3-44f2-81b9-77585412680d" />
Personal Computer Issues
<img width="1241" height="626" alt="image" src="https://github.com/user-attachments/assets/367a6aeb-7037-4efd-81ea-9e9017f7cfa8" />
Equipment Request
<img width="1238" height="630" alt="image" src="https://github.com/user-attachments/assets/45a6dcad-63b8-46a0-bd75-e1fa40cf01ed" />
Password Reset
<img width="1236" height="633" alt="image" src="https://github.com/user-attachments/assets/aaadbc87-bb45-4f56-8d67-3698d395aae7" />
Other
<img width="1237" height="629" alt="image" src="https://github.com/user-attachments/assets/b6ded72e-2e16-41cf-98b9-655725263254" />
<img width="1240" height="645" alt="image" src="https://github.com/user-attachments/assets/afe54f0d-c9d0-4a17-8751-b7ccda2db5dd" />

<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
