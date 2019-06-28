# Front-end
The front-end uses JavaScript, HTML and CSS, which has been generated using Jekyll, as static html generator. 
Creative theme is used, found at https://github.com/volny/creative-theme-jekyll.
This theme is based on Bootstrap, which has been used to make the page responsive.
The front-end is linked to the back-end using an API, this gives the possibility to use multiple front-ends for Moodify.

### Welcome-page
The first thing that’s shown is the start page, this contains general information about Moodify, with an option to clock "find out more" to scroll to the about section of the page. After clicking the “get started”-button  users get redirected to a dashboard page containing the following sections: 

##### Mood
Contains a radar- and heat chart that shows excitedness and happiness for the entire listening history of a user, along with a description explaining the different (sections) of the graph(s) on the page.

##### Review
Contains the full history or favorite songs in a scroll window. By selecting a song, the mood of this song is showed as Analysis, which the user can reflect upon and send in his own mood for this selected song. In “more like this” recommendations are given based on the current song and mood of that song. 

##### Recommendations
Contains a button to select a mood or theme. Based on this and the listening history of the user song recommendations are generated. 

##### Analytics
Contains a graph that shows the features, excitedness and happiness of songs along with buttons to select which features to show in the graph. The features can be shown as averages per day, hour or per song. The days, songs or time frame to examine.

