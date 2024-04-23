### F01: The application will have a BackOffice

Level: **MUST**       
Description: The Organizers will use the BackOffice to modify the application's contents. This will trigger a build pipeline, that will create a new static version of the application with the updated contents, and it will then deploy it.

Sub-functionalities:

<details>
 <summary><strong>F01.A</strong>: The application will allow only the Organizers to login to the BackOffice (<strong><i>MUST</i></strong>); </summary>
 
* [USER01](https://github.com/gdgpescara/hedwig/issues/115)
* [INFRA07](https://github.com/gdgpescara/hedwig/issues/116)
* [INFRA08](https://github.com/gdgpescara/hedwig/issues/117)
</details>

* **F01.B**: A script will set the first Organizer when the application is going to be installed for the first time (_**RECOMMENDED**_);
* **F01.C**: The application will allow the Organizers to add changes to the contents until they get approved (_**MUST**_);
<details>
 <summary><strong>F01.D</strong>: The application will trigger a build pipeline when the changes to the contents get approved (<strong><i>MUST</i></strong>); </summary>

* [INFRA09](https://github.com/gdgpescara/hedwig/issues/118)
</details>
* **F01.E**: The application will allow the Organizers to promote a registered user to Organizer role (_**SHOULD**_).

### F02: The BackOffice will allow to provide general informations

Level: **MUST**

Sub-functionalities:


* **F02.C**: The application will allow the Organizers to provide informations about the venue (_**MUST**_);
* **F02.D**: The application will allow the Organizers to provide informations about the sponsors (_**MUST**_);
* **F02.E**: The application will allow the Organizers to provide general informations that will be linked in the footer (_**MUST**_);
* **F02.F**: The application will allow the Organizers to provide informations on how to reserve a ticket (_**MUST**_);
* **F02.G**: The application will allow the Organizers to provide a routing configuration (_**MUST**_);
* **F02.H**: The application will allow the Organizers to provide a general customization of the UI theme (_**OPTIONAL**_).

<details>
 <summary><strong>F02.B</strong>: The application will allow the Organizers to provide informations about the team (<strong><i>MUST</i></strong>);</summary>
 
* [BO16](https://github.com/gdgpescara/hedwig/issues/181)
* [BO17](https://github.com/gdgpescara/hedwig/issues/182)
* [BO18](https://github.com/gdgpescara/hedwig/issues/183)
* [BO19](https://github.com/gdgpescara/hedwig/issues/184)
</details>

### F03: The application will provide general informations about the conference

Level: **MUST**      
Description: The application will provide components for showing some informations and pre-built pages. Organizers will be able to create their own customized pages by mixing the provided components

Sub-functionalities:

* **F03.A**: The application will provide a component with a map to show where is the venue(_**MUST**_);
* **F03.B**: The application will provide a component that shows a markdown content (_**MUST**_);
* **F03.C**: The application will provide a component that shows informations about the team (_**MUST**_);
* **F03.D**: The application will provide a component that shows informations about the sponsors (_**MUST**_);
* **F03.E**: The application will provide a component that shows informations about the tickets (_**MUST**_);
* **F03.F**: The application will provide a component for the footer (_**MUST**_);
* **F03.G**: The application will provide generic customizable pages (_**MUST**_);
* **F03.H**: The application will have a customizable theme (_**MUST**_);
* **F03.I**: The application will get the routing rules from the configuration created by the Organizers (_**MUST**_).

### F04: The application will provide informations about the agenda

Level: **MUST**

Sub-functionalities:

* **F04.A**: The BackOffice will allow the Organizers to provide informations about the speakers (_**MUST**_);
* **F04.B**: The BackOffice will allow the Organizers to provide informations about the talks (_**MUST**_);
* **F04.C**: The BackOffice will allow the Organizers to provide informations about the scheduling of the talks (_**MUST**_);
* **F04.D**: The BackOffice will allow the Organizers to import the agenda from Sessionize (_**RECOMMENDED**_);
* **F04.E**: The application will provide a component that shows informations about the speakers (_**MUST**_);
* **F04.F**: The application will provide a component that shows informations about the talks (_**MUST**_);
* **F04.G**: The application will provide a page that shows the agenda (_**MUST**_);
* **F04.H**: The application will provide social share buttons to share informations about a single talk (_**RECOMMENDED**_).

### F05: The application will allow attendees to build their own personalized agenda

Level: **SHOULD**

Sub-functionalities:

<details>
 <summary><strong>F05.A</strong>: The application will allow a user to register with an email, or a Google, Facebook, X, Apple account  (<strong><i>SHOULD</i></strong>); </summary>

* [INFRA08](https://github.com/gdgpescara/hedwig/issues/117)
* [USER03](https://github.com/gdgpescara/hedwig/issues/128)
</details>

* **F05.B**: The application will allow a user to request the deletion of the account (_**MUST**_);
* **F05.C**: The application will allow a registered user to mark a session as preferred (_**SHOULD**_);
* **F05.D**: The application will allow a registered user to display the list of preferred sessions (_**SHOULD**_);
* **F05.E**: The application will send a registered user notifications when a preferred session is about to begin (_**RECOMMENDED**_);
* **F05.F**: The application will allow a registered user to configure the way the application will notify upcoming saved sessions (_**OPTIONAL**_);
* **F05.G**: The BackOffice will allow the Organizers to show all the registered users (_**MUST**_);
* **F05.H**: The BackOffice will allow the Organizers to delete a registered user (_**MUST**_).

### F06: The application will be accessible by anyone

Level: MUST

Sub-functionalities:

<details>
 <summary><strong>F06.A</strong>: he application will be SEO friendly (<strong><i>SHOULD</i></strong>); </summary>
* [INFRA10](https://github.com/gdgpescara/hedwig/issues/119) 
* [INFRA11](https://github.com/gdgpescara/hedwig/issues/120)
* [INFRA13](https://github.com/gdgpescara/hedwig/issues/122)

<details>
 <summary><strong>F06.B</strong>: The application will be completely accessible (no a11y vulnerabilities) (<strong><i>MUST</i></strong>); </summary>

* [INFRA12](https://github.com/gdgpescara/hedwig/issues/121)
</details>
* **F06.B**: T(_**MUST**_);
* **F06.C**: The application will support multi languages (_**SHOULD**_);
* **F06.D**: The application will have a robust UX design (_**RECOMMENDED**_);
* **F06.E**: The application will be responsive (_**MUST**_).

### F07: The application will have a blog

Level: **OPTIONAL**

Sub-functionalities:

* **F07.A**: The BackOffice will allow the Organizers to write blog articles using markdown (_**OPTIONAL**_);
* **F07.B**: The BackOffice will allow the Organizers to classify blog articles using categories (_**OPTIONAL**_);
* **F07.C**: The BackOffice will allow the Organizers to classify blog articles using tags (_**OPTIONAL**_);
* **F07.D**: The BackOffice will allow the Organizers to set a title to a blog article (_**OPTIONAL**_);
* **F07.E**: The BackOffice will allow the Organizers to add a main image to a blog article (_**OPTIONAL**_);
* **F07.F**: The application will provide a component to show blog articles (_**OPTIONAL**_);
* **F07.G**: The application will provide pages to show the blog (_**OPTIONAL**_);
* **F07.H**: The application will allow to share a blog article using social sharing buttons (_**OPTIONAL**_).

### F08: The application will allow to archive an edition of the conference

Level: **OPTIONAL**  
Description: it could be very useful to link past editions of a conference's website. In some cases, past editions's websites will be created with different templates. Therefore, in those cases the application should just allow to link the website.  
Otherwise, the application will allow the Organizers to archive the current edition, setting up a name for it, and create a new edition that will be served as the default one

Sub-functionalities:

* **F08.A**: The BackOffice will allow Organizers to link past editions' external websites (_**OPTIONAL**_);
* **F08.B**: The BackOffice will allow Organizers to archive current edition. This will automatically create a new edition, asking the Organizer to set a label to the archived one (_**OPTIONAL**_);
* **F08.C**: The application will list past editions in the footer (_**OPTIONAL**_);
* **F08.D**: The application will serve contents based on the edition requested using a path parameter (_**OPTIONAL**_).