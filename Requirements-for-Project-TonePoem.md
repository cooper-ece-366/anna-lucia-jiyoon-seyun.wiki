[<Back to wiki top<](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/wiki)

# Business Outcomes
## User Requirements
![](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/blob/main/tonepoem2.drawio.png)
* (UR-1) Website to solicit users to tag a preexisting audio samples with an abstract adjective label <br>
* (UR-2) Provide the user with a finite list of adjectives to label audio clips <br>
* (UR-3) Give a unique and interesting visual representation of clips <br>
* (UR-4) Reveal literal description and information of the audio sample to the user after the audio sample is labeled to create an engaging experience <br>
* (UR-5) Data visualization of already collected user labels of audio sample <br>
* (UR-6) Open-source aspect to allow dataset to be downloaded for use with machine learning applications <br>
* (UR-7) Allow users to search clips with tags from other users (i.e. clip most commonly tagged for each label) <br>
* (UR-8) Personalized analytics for individual users according to preferences <br>
* (UR-9) Provide the user a distribution of adjectives chosen by other users. <br> 

## System Requirements
* (SR-1) User will access the web app via a desktop or mobile browser<br>
* (SR-2) User can label the sound sample via clicking buttons on the application<br>

# User Profiles
* System administrator <br>
* User/Labeler <br>
* User/Searcher <br>
* Researcher <br>

# Functional Requirements
* (FR-1) Requirement: From UR-1, the user will listen to the sound sample, and check the adjective that best describes the sample<br>
* (FR-2) Requirement: From UR-3, the user would be given a list of adjectives in a hierarchical manner, starting from the largest pool to the specific description.<br>
** (FR-1-A) Assumptions(s): Selections are presented in a clear manner so that they can be easily selected by the user.<br>
* (FR-3) Requirement: From UR-9, the user will be presented with a distribution of adjectives selected by other users for reference. <br>


# Non-functional Requirements

# Use Case
* (UC-1): From FR-1, the user will go to the address https://tonepoem.com, choose sign-up to create their account and register, or choose log-in.<br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use.<br>
** [Link to definition page](https://github.com/cooper-ece-366/anna-lucia-jiyoon-seyun/wiki/(US-1):-Purchase-the-Domain-Name)<br>
* (UC-2): From FR-1, the user will click a button that will play a new audio sample and then provoke labeling.<br>
* (UC-3): From FR-2, the user will first see a page with a small number of general adjectives. After clicking the most suitable description, he or she would be given another set that specifies the audio sample.<br>
** Assumption(s): The words on the lists are commonly used words or a dictionary with the definition is given to the user.<br>
* (UC-4): From FR-3, after each user chooses the adjectives for the sound, he/she can choose to view the distribution of adjectives chosen by other users for the audio sample. 

# User Stories
* (US-1): From UC-1, purchase the domain name<br>
* (US-2): From UC-1, configure domain name into the cloud provider of choice<br>
* (US-3): From UC-2, research and choose an open-source sound, well-documented bank (geotagged, with rich sound explanations) to take audio samples from<br>
* (US-4): From UC-2, play randomized clips from the database on the webpage<br>
* (US-5): From UC-3, find a thorough but non-repetitive list of adjectives, determine a hierarchy<br>
* (US-6): From UC-3, create a GUI for navigation of the adjective tree 
* (US-7): From UC-3, crawl a large number of adjectives and their corresponding definitions from the internet to present to user to choose from
* (US-8): From UC-4, after each user chooses the adjectives for the sound, store their answers to compute statistics. 
* (US-9): From UC-4, develop a visually pleasing representation of sounds
* (US-10): From UC-4, find some way of determining primary components of audio clips to extrapolate patterns in abstract identification
* (US-11): From UC-4, develop search functionality for user databases

Markdown: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax