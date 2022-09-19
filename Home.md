This document describes the interface of the NAFAN prototype.  It begins with creating a nafan_admin and discusses creation of users, repositories, and finding aids.


## **Database Preparation**

The first step when creating a new NAFAN web application after installing the application is to create a nafan_admin user in the associated database.  The name and email are irrelevant but should be valid.  The important fields are the user_type which should be set to nafan_admin and the status which should be set to Active.  Currently there is no password encryption for NAFAN, so the password can be set in plain text.

## Admin Login

Once this user is created, this new admin can login to the NAFAN application.  The admin is greeted with this:

<img width="1112" alt="image" src="https://user-images.githubusercontent.com/92376088/189997328-a3a2ea8d-8785-4a8c-9db0-3bc818f673c6.png">

This is the "Home" page for nafan_admins.  This page allows navigation.  Also on this page may be Join Us requests from repositories that have requested to join the NAFAN application.  These are filled out on the public Join Us page.

<img width="914" alt="image" src="https://user-images.githubusercontent.com/92376088/189997743-d36ce9e0-7e04-49f0-947e-4fbb79173a99.png">

If there is an awaiting Join Us request, it will resemble this on the admin page:

<img width="853" alt="image" src="https://user-images.githubusercontent.com/92376088/189998325-31cbaf48-a95a-4c34-b528-5783961be9f1.png">

The Join Us entry for a repository will continue to show on the admin page until the Clear button is chosen.



## **NAFAN Users**

<img width="1418" alt="image" src="https://user-images.githubusercontent.com/92376088/191013789-a52b487b-2d80-470f-977c-51d1ffc0b640.png">

The Users pages are only accessible by nafan admins and contributor admins.  The nafan admin has the capability to add, remove, and assign roles and repositories to any user within the system.  The contributor admin has the ability to add any number of users, but can only create other contributor admins and contributors.  Further, the contributor admin can only assign repositories the nafan admin has already assigned to them.

