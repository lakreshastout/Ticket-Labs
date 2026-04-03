# VPN Connection Ticket Resolution Report

## Platform
Help Desk Ticket Simulation
Kali Linux Virtual Machine
Local User Account Authentication Test 

## Scenario
User Grace Jones reported being unable to connect to the VPN. The user stated that authentication was failing and they could not access company resources. Initial suspicion pointed to either expired credentials or an account authentication issue.

---

## Tools Used
- Kali Linux Terminal
- spiceworks (ticketing system)
- Gen AI (scenario)

---

## Ticket Intake and Initial Review

# Original User Ticket
The ticket was submitted by the user reporting inability to connect to VPN. The request included a description of the issue and indicated authentication failure when attempting to log in.

This established the initial problem and confirmed the issue was related to remote access.

![User Ticket](VPN Connection Ticket/images/orginal user ticket .png)

# User Error Message
The user provided a screenshot showing the authentication failure message. This helped confirm the issue occurred during login and suggested a credential related problem.

This information narrowed the scope of the investigation to authentication or account related causes.

![User error message](VPN Connection Ticket/images/user error message image.png)

# Initial Response to User
An acknowledgement was sent to the user requesting additional troubleshooting information. This step ensured communication was established and allowed the investigation to proceed with more accurate details.

Maintaining communication with the user helps reduce downtime and provides clarity during troubleshooting.

![First response to user](VPN Connection Ticket/images/First response to user.png)

# User Follow Up Response
Additional information was requested from the user to determine whether the issue was related to connectivity or authentication. The user confirmed internet access was working and the error appeared after entering credentials.

This confirmed the issue was isolated to authentication and not general network connectivity.

![User response](VPN Connection Ticket/images/user response.png)

# Triage Notes
Initial triage was performed to categorize the issue and determine impact. The ticket was identified as a VPN authentication issue affecting a single user. Priority was set accordingly and troubleshooting began.

This step established scope, priority, and direction for investigation.

![Triage note](VPN Connection Ticket/images/triage note.png)

---

## Investigation
The password status for the user account was checked to determine whether the account was locked, expired, or otherwise restricted.

Command used:

sudo passwd -S GraceJones

The account was active but required a password change. This indicated the password had expired.

To confirm authentication behavior, the password was forced to expire and tested.

Command used:

sudo passwd -e GraceJones

Authentication was then tested:

Command used:

su - GraceJones

The system prompted for a password change. A temporary password was entered to gain access to the account and verify authentication behavior. Access was successfully obtained which confirmed the issue was related to expired credentials.

After verifying successful authentication, the user session was exited to return to the administrative account.

The password was then set to expire again so the user would be prompted to create a new password at next login. This ensures the user can securely set their own credentials.

![Password status](VPN Connection Ticket/images/password status.png)

![Forced password change](VPN Connection Ticket/images/forced password change .png)

![testing password](VPN Connection Ticket/images/forced password change .png)

![Exit user account](VPN Connection Ticket/images/exit user account .png)

![User needs to create new password](VPN Connection Ticket/images/user now has to creat new password .png)

---

## Root Cause
The user's password had expired which prevented successful authentication to the VPN and internal resources.

---

## Resolution
The password reset requirement was enforced and authentication was verified by successfully accessing the user account using a temporary password. After confirming access, the session was exited and the password was set to expire again so the user would be prompted to create a new password at next login.

The ticketing system was updated with investigation findings, root cause, and resolution details. The user was notified of the password reset and instructed to create a new password upon login to restore access to VPN and company resources.

![Resolution response](VPN Connection Ticket/images/investigation and resolution responce .png)

![Exit user account](VPN Connection Ticket/images/resolution message to user .png)
