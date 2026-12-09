<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post installation stages after setting up the osTicket database. In this module, I set up accounts, user logins so I can prepare myself to work through simulation ticket samples.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)

- Remote Desktop

- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows Server 2022

<h2>Post-Install Configuration Objectives</h2>

-Microsoft Azure (To setup resource group & virtual machine)

-Virtual Machine (Setup via Azure) 

-Remote Desktop System (To login into the virtual machine)

-OSTicket preset-up installation stages completed from previous lab

<h2>Prequisites</h2>

• Lab 1 completed successfully.
• The osticket-vm Azure VM is running.
• Ability to sign into the osTicket staff control panel with an administrator account.

Lab URLs
• Staff Control Panel: http://localhost/osTicket/scp/login.php
• End-User Portal: http://localhost/osTicket

<h2>Configuration Steps</h2>

<h3>Part 1- Understand the Admin & Agent Panels <h3></h3>
  
  Objective: Be able to sign into the panels via the OSTicket database
1.  Sign in to the Staff Control Panel.
2.  Switch between the Agent Panel and Admin Panel.
3.  Observe that the Agent Panel is used for day-to-day ticket work- While the Admin Panel is used to configure the help desk.

<h3>Part 2-Configure A Role </h3>
Configure a Role
Roles define what agents are allowed to do.

1. Go to Admin Panel > Agents > Roles.
2. Create a role named Supreme Admin.
3. For this training lab, grant the permissions needed to administer and work tickets.
4. Save the role.

<h3>Part 3- Configure Departments</h3>

Objective: Create departments to categorize priorities and workload for staff

Go to Admin Panel > Agents > Departments and create or verify these departments:
• Support
• SysAdmins
• Online Banking

<h3>Part 4- Configure a Cross-Department Team</h3>

Objective: Allow agents from different departments to collaborate without changing their primary department.

1. Go to Admin Panel > Agents > Teams.
2. Create a team named Major Incident Team.
3. Leave the team available for later assignment.
4. Save the team.

<h3>Part 5- Configure Ticket Submission</h3>

Objective: Allow end users to submit tickets through the web portal without requiring account registration.

1. Go to Admin Panel > Settings > Users.
2. Review the registration and authentication settings.
3. Configure the environment so a guest user can submit a ticket for the exercises in Lab 3.
4. Save the settings.

<h3>Part 6- Create Agents</h3>
Objective: Create agent names and assign them specific access, different departments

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

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
