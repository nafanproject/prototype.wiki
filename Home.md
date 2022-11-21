This document describes the interface of the NAFAN prototype.  It begins with creating a nafan_admin and discusses creation of users, repositories, and finding aids.

## Roles

**nafan_admin**
This role represents an internal NAFAN administrator.  These users log into the nafan_admin.html page and view a list of join requests.  They can add users to any repository and add additional NAFAN admins.  They are able to perform all repository and finding aid actions for an institution, although with the findings in the Shift Collective report leaving this capability in place is problematic.

**contributor_admin**
This role represents the primary contacts for a repository. These users log into the contributor_admin.html page. Once established by the NAFAN admin, they can create other users from their assigned repositories and assign any repositories they are currently assigned to their users.  They are able to edit information about their repositories and create and modify finding aids.

**contributor**
This role is for people who only work on finding aids.  When they log in, they are directed to the finding aid page where they can create and modify finding aids.  On that page if they are assigned more than one repository, a drop down is shown displaying the repositories so they can switch among them.

**researcher**
This role is defined in the code but as of yet has no special use.

## **Database Preparation**

The first step when creating a new NAFAN web application after installing the application is to create a nafan_admin user in the associated database.  The name and email are irrelevant but should be valid.  The important fields are the user_type which should be set to nafan_admin and the status which should be set to Active.  Currently there is no password encryption for NAFAN, so the password can be set in plain text.

Another likely step need for the database is the uploading of the repository database.  There is code in the application at upload_repositories in the views.py file.  This would need to be called from somewhere.  The de-duplicated file is in the uploads folder and it is called RepoDataDeDup.csv.  This has been generated from the publicly available RepoData.csv file where the duplicate lines of a repository have been combined.  This typically entailed pulling the P.O. Box from a second line into a single line in the de-duplicated file.  It should be noted that the original file, while a magnificent effort, is not complete and contains entries which are not actually repositories.

## Admin Login

Once this user is created, this new admin can login to the NAFAN application.  The admin is greeted with this:

<img width="1112" alt="image" src="https://user-images.githubusercontent.com/92376088/189997328-a3a2ea8d-8785-4a8c-9db0-3bc818f673c6.png">

This is the "Home" page for nafan_admins.  This page allows navigation.  Also on this page may be Join Us requests from repositories that have requested to join the NAFAN application.  These are filled out on the public Join Us page.

<img width="1171" alt="image" src="https://user-images.githubusercontent.com/92376088/199966028-39f88c1f-e7d1-486d-8d23-445a33bb39aa.png">

If there is an awaiting Join Us request, it will resemble this on the admin page:

<img width="853" alt="image" src="https://user-images.githubusercontent.com/92376088/189998325-31cbaf48-a95a-4c34-b528-5783961be9f1.png">

The Join Us entry for a repository will continue to show on the admin page until the Clear button is chosen.

## **User Accounts**

<img width="1418" alt="image" src="https://user-images.githubusercontent.com/92376088/191013789-a52b487b-2d80-470f-977c-51d1ffc0b640.png">


The Users pages are only accessible by nafan admins and contributor admins.  The nafan admin has the capability to add, remove, and assign roles and repositories to any user within the system.  The contributor admin has the ability to add any number of users, but can only create other contributor admins and contributors.  Further, the contributor admin can only assign repositories the nafan admin has already assigned to them.

<img width="791" alt="image" src="https://user-images.githubusercontent.com/92376088/191014920-e4045709-ed22-4324-94c5-535130ae640e.png">


The above fields are used when creating a user.  The key ones are the email and the user type.  The email should be unique although that check is not yet in the prototype.  The user type controls the actions a user can take within the NAFAN application.  Beyond the prototype, the password field should not be on this page at all and a different method for passwords should be created.  

The status field is used to make users active/inactive.  In the final implementation of the application, the Delete capability should be sparingly used if even available to all users as removing a user who has previously done actions within the website will corrupt the auditing.

To upgrade a user from contributor to contributor_admin, change the user type.  The same works if for some reason a contributor_admin needs to be upgraded to a nafan_admin.


<img width="1382" alt="image" src="https://user-images.githubusercontent.com/92376088/191017736-7762a5e5-6173-401e-981f-1372f5c86e68.png">

<img width="1029" alt="image" src="https://user-images.githubusercontent.com/92376088/191016436-cc2e9e99-ad9c-4b20-a524-069e60ea105f.png">

The Repositories page associated to users allows the assignment of repositories.  In the image above, Sarah Jones is assigned the 1803 house repository.  She is only able to add and edit finding aids associated to that repository.  If it is desired to give Sarah more repositories to manage, the search field allows more to be discovered and assigned.  The image below is a partial clip of repositories with the name "Buffalo" in them.

<img width="947" alt="image" src="https://user-images.githubusercontent.com/92376088/191017122-179c1316-818e-4c0b-9580-07a24807ce85.png">

Removing a repository from a user has no effect on auditing.


## Repositories

The list of repositories within NAFAN is accessible from the nafan_admin login page.  This page lists the repositories and can be searched.  The Edit link in the grid allows for editing the repository's information.  The Finding Aids link takes the user to the list of Finding Aids for the repository.  New repositories are created through the New button.  Once a repository is created, users can be assigned to it.

<img width="1560" alt="image" src="https://user-images.githubusercontent.com/92376088/196242424-e515e437-eb66-498f-a018-9397ae9bd808.png">

The Edit/New page:

<img width="1551" alt="image" src="https://user-images.githubusercontent.com/92376088/196242625-d21639f7-f2fd-405c-b1e5-62f6e3fd2786.png">

## Finding Aids

Finding aids are accessed from a link on the list of repositories available to the user.  This page allows the user to create, edit, and harvest finding aids as well as set default values for finding aids within a repository.  


<img width="1685" alt="image" src="https://user-images.githubusercontent.com/92376088/199971311-3478601f-d6d2-4067-a9cf-7926e69a1b0e.png">


To create a finding aid, the user selects one of the creation or ingestion options from the Create dropdown and select Create.


<img width="320" alt="image" src="https://user-images.githubusercontent.com/92376088/199971376-76097bbb-073b-4fbb-8a21-4eb15e269bd2.png">


Using the Online Creation Form allows a user to create a finding aid from information directly entered on the website.  It is modeled after DACS guidelines.

<img width="1058" alt="image" src="https://user-images.githubusercontent.com/92376088/201923622-ac7a7600-c66c-49ea-aca0-68fe002502f6.png">

The EAD and MARC options allow a user to upload an EAD or MARC file directly into the NAFAN system.  The software as currently written does not do a complete parse of the file, but rather pulls elements relevant to the display and indexing of the information.  

<img width="481" alt="image" src="https://user-images.githubusercontent.com/92376088/201923768-e79f5b52-1108-4d69-8a71-43145be2653e.png">

Once the file is uploaded, the user can Edit the ingested file in order to provide specific information that drives how the finding aid is displayed.

<img width="507" alt="image" src="https://user-images.githubusercontent.com/92376088/201923873-b1a09964-b3fb-44ba-9620-c791b426ebbd.png">

The PDF Upload uses a form similar to the Online Creation to add information about the pdf file being added to the repository.  Once the information is saved, the pdf file itself can be attached so it is available on the public display of the finding aid.

## Harvest

<img width="380" alt="image" src="https://user-images.githubusercontent.com/92376088/203055834-e7a89da5-1502-4770-9358-20a94033bfd8.png">


The Harvest page is reached through the Finding Aids page for an individual repository.  Within it a finding aid or a set of finding aids can be designated for harvesting.  Different harvest types and file types can be specified.  The date/time functionality is not implemented, it is only displayed for demonstration of the idea.  The Harvest Now button is only displayed after the harvest has been saved and the page reentered through editing the entry.
 
## Default Finding Aid Values

<img width="1623" alt="image" src="https://user-images.githubusercontent.com/92376088/203055934-4fc59535-f39a-4fe5-8997-33c131436d00.png">

This page, also accessed through the repository's finding aid page allows a set of values to be designated as default for a repository's finding aids.  When a new finding aids is started, these values are populated into the creation page for a DACS finding aid.  They can be overwritten or left in place.

![image](https://user-images.githubusercontent.com/92376088/199969268-eb7a01c1-861b-4630-9f55-fa166bbac120.png)
