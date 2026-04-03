Shared Folder Permission Configuration – Help Desk Ticket Lab


Tools Used:


Kali Linux VM


Linux Terminal


User & Group Management (Linux)


File Permission Commands (chmod, chgrp, mkdir)


Spiceworks Ticketing System


GenAI (Scenario Generation Only)


Scenario


A help desk ticket was created requesting a shared Accounting folder with restricted access. The requirement was that only users in the Accounting department should be able to access the folder, while other users should be denied. The scenario was generated for lab simulation and documented through the Spiceworks ticketing workflow.


Ticket Request


Create a shared Accounting directory and configure permissions so only Accounting department users have access. Verify that authorized users can access the folder and unauthorized users are denied.


Actions Performed


I created a shared directory inside /srv/company to simulate a centralized shared drive. After creating the directory, I assigned the Accounting group as the group owner to control access at the department level.


I then configured permissions so only the owner and Accounting group members had read, write, and execute access. This prevents unauthorized users from accessing the shared folder while allowing Accounting users full collaboration access.


After configuring permissions, I tested access using both an authorized user and an unauthorized user to confirm the configuration worked as expected.


Commands Used


Create shared directory:


sudo mkdir -p /srv/company/Accounting


Assign Accounting group ownership:


sudo chgrp accounting /srv/company/Accounting


Set restricted permissions:


sudo chmod 770 /srv/company/Accounting


Verify permissions:


ls -ld /srv/company/Accounting


Permission Validation


Permissions returned:
drwxrwx--- root accounting


This indicates:
Owner has full access
Accounting group has full access
All other users have no access
This configuration enforces department-only access.


Authorized User Test:


User: smitchell
Department: Accounting


I switched to the smitchell account and navigated to the shared directory. The user was able to access the folder successfully, confirming Accounting group permissions were working.


Result: Access granted


Unauthorized User Test:


User: jlee
Department: Non-Accounting


I switched to the jlee account and attempted to access the shared directory. The system denied access, confirming permissions were properly restricted.


Result: Access denied



Resolution:


The shared Accounting folder was successfully created and configured with group-based permissions. Authorized users were able to access the directory, while unauthorized users were blocked.


This ticket simulates a common help desk request involving shared drive provisioning and permission-based access control.



Skills Demonstrated:


Linux permissions management
Group-based access control
Shared directory configuration
Help desk ticket workflow
Access validation testing
Principle of least privilege
Terminal-based administration


Screenshots:


Step-by-step validation screenshots are located in the screenshots folder.




