# Updates
* SEYUN-US-3-C<br>
** (04/017): Audio file now plays on the web app. Used ReactPlayer. Install npm install react-player

* JIYOON-US-0<br>
** (04/04): This portion has been pushed to the main branch. Please pull it down.<br>

* JIYOON-US-6<br>
** (04/06): The version has been pushed to the main branch. The navigation bar is working, and a placeholder pie chart exists on link: localhost:3000/info.

* SEYUN-US-3<br>
** (04/04): Merged SEYUN-US-3 branch with main after Jiyoon's push.

* SEYUUN-US-3<br>
** (04/08): Display audio interface to Explore page

* LUCIA-US-12<br>
** (04/11): Google login button works on front end, next steps are saving users accounts and connecting with backend

# Notifications
** (04/03): To run it with the same version when installing, do npm install react-router-dom@5 (NOT JUST npm install react-router-dom). Or just npm install and it will work <br>

## Errors to Address
* JIYOON-US-6<br>
** (04/11): I am getting a warning in the charts, saying that it is failing the parse source map. It seems like there is no error on the chart itself. If anyone is able to solve the issue or knows about it please let me know.

* LUCIA-US-12<br>
** (04/11): Google login button doesn't work on chrome due to restrictions, this will be solved with backend, works on edge and firefox

* SEYUN-US-3<br>
** (04/11): Getting proxy error when trying to play music on the website. Firefox seemed to work better but it still does not play the music.<br>
** NOTES : Demo React version doesn't support loading data from the server. Look into issues regarding playing audio on React with DOM. 