[<Back to wiki top<](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/wiki)

# TonePoem Wiki 

## Business Outcomes
This application will allow users to label audio samples based on the mood/feeling evoked by the audio. The goal of the project is to create a classified database of sounds with abstract labels which can be used in further machine learning applications and allow users to explore the database.

![](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/blob/main/UseCaseDiagram.drawio.png)
### Figure 1: Use Case UML Diagram
![](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/blob/main/ClassHierarchyDiagram.drawio.png)
### Figure 2: Class Hierarchy UML Diagram
![](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/blob/main/SequenceDiagram.drawio.png)
### Figure 3: Sequence UML Diagram
### User Requirements
* (UR-1) Website to solicit users to tag a preexisting audio samples with an abstract adjective label <br>
* (UR-2) Provide the user with a finite list of adjectives to label audio clips <br>
* (UR-3) Give a unique and interesting visual representation of clips <br>
* (UR-4) Reveal literal description and information of the audio sample to the user after the audio sample is labeled to create an engaging experience <br>
* (UR-5) Data visualization of already collected user labels of audio sample <br>
* (UR-6) Open-source aspect to allow dataset to be downloaded for use with machine learning applications <br>
* (UR-7) Allow users to search clips with tags from other users (i.e. clip most commonly tagged for each label) <br>
* (UR-8) Personalized analytics for individual users according to preferences <br>
* (UR-9) Provide the user a distribution of adjectives chosen by other users. <br> 

### System Requirements
* (SR-1) User will access the web app via a desktop or mobile browser<br>
* (SR-2) User can label the sound sample via clicking buttons on the application<br>

### User Profiles
* User/Labeler (login required) <br>
* User/Searcher (login not required) <br>

### Functional Requirements
* (FR-1) Requirement: From UR-1, the user will listen to the sound sample, and check the adjective that best describes the sample<br>
* (FR-2) Requirement: From UR-3, the user would be given a list of adjectives in a hierarchical manner, starting from the largest pool to the specific description.<br>
** (FR-1-A) Assumptions(s): Selections are presented in a clear manner so that they can be easily selected by the user.<br>
* (FR-3) Requirement: From UR-9, the user will be presented with a distribution of adjectives selected by other users for reference. <br>


## Non-functional Requirements

### Use Case
* (UC-1): From FR-1, the user will go to the address https://tonepoem.com, choose sign-up to create their account and register, or choose log-in.<br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use.<br>
** [Link to definition page](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/wiki/(US-1):-Purchase-the-Domain-Name)<br>
* (UC-2): From FR-1, the user will click a button that will play a new audio sample and then provoke labeling.<br>
* (UC-3): From FR-2, the user will first see a page with a small number of general adjectives. After clicking the most suitable description, he or she would be given another set that specifies the audio sample.<br>
** Assumption(s): The words on the lists are commonly used words or a dictionary with the definition is given to the user.<br>
* (UC-4): From FR-3, after each user chooses the adjectives for the sound, he/she can choose to view the distribution of adjectives chosen by other users for the audio sample. 

### User Stories
* (US-0): Initialization. The navigation bar is created, and page routing is completed. <br>
** Update (04/03): To run it with the same version when installing, do npm install react-router-dom@5 (NOT JUST npm install react-router-dom) <br>
** Update (04/04): This portion has been pushed to the main branch. Please pull it down. <br>
* (US-1): From UC-1, purchase the domain name<br>
* (US-2): From UC-1, configure domain name into the cloud provider of choice<br>
* (US-3): From UC-2, research and choose an open-source sound, well-documented bank (geotagged, with rich sound explanations) to take audio samples from<br>
** (US-3-A) Find audio data <br>
** (US-3-C) Design audio play interface (pause, play, forward, backward)<br>
** (US-3-D) Audio player interface complete with play, forward, backward buttons<br>
** (US-3-E) Unit test audio player. If user clicks skip buttons, the audio should change.<br>
* (US-4): From UC-2, play clips from the database on the webpage<br>
* (US-5): From UC-3, find a thorough but non-repetitive list of adjectives, determine a hierarchy<br>
* (US-6): From UC-3, create a GUI for navigation of the adjective tree  <br>
** (US-6-A): Create a pie chart that differentiates in size based on the number of people who have selected each adjective. <br>
** (US-6-B): Add event listener to each sector of the pie chart for the users to select a descriptive adjective. <br>
** (US-6-C): Make the event listener to direct to more specified list of adjectives (or refresh the pie chart) <br>
** (US-6-D): Disable piechart toolkit (the hover value) or change it to represent the number of people (or percentage) who selected each adjective group. <br>
** (US-6-E): Change the adjectives on the pie chart to reflect the compiled adjective list. <br>
** (US-6-F): Modify the code to reflect the information specific to the sound. <br>
* (US-7): From UC-3, crawl a large number of adjectives and their corresponding definitions from the internet to present to user to choose from
* (US-8): From UC-4, after each user chooses the adjectives for the sound, store their answers to compute statistics. 
* (US-9): From UC-4, develop a visually pleasing representation of sounds
* (US-10): From UC-4, find some way of determining primary components of audio clips to extrapolate patterns in abstract identification
* (US-11): From UC-4, develop search functionality for user databases <br>
** (US-11-A): Organize database that gives a distinct ID to each sound (and have field containing the link to the sound and how many ppl selected each adjective) <br>
** (US-11-B): Connect database server to tonepoem-service <br>
* (US-12): From UC-1, setup social login. <br>
** (US-12-A): Clean up back end
** (US-12-B): Google social login on frontend. <br>
** (US-12-C): Social login on the backend. <br>
** (US-12-D): Create mongodb handler and start mongo server for storing users. <br>
** (US-12-E): Create user handler for storing and verifying user login. <br>
** (US-12-F): Set up authorization header for api requests. <br>
** (US-12-G): Frontend login authorization and logout. <br>
* (US-13):  From UC-1, Wireframing and website details. <br>
** (US-13-A): More info page. <br>
** (US-13-B): Generate project citations. <br>
** (US-13-C): Add links to other resources. <br>

Markdown: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax