# Analysis

## Mood analysis
To classify a user's mood, songs need to be analysed and be given a mood. Calculating the mood of a song might seem simple for humans, but moods turn out to be very difficult to determine. Personal preferences highly influence moods. These preferences can not be calculated in while determining the mood of a single song for a single individual. To solve this problem, a learning mood analysis algorithm was created. Using a researched training set, excitedness and happiness from songs can be classified. 
The analysis is written in Python.

#### Training set
The training set used in the mood algorithm has been determined by The University of Utrecht in their paper [_Studying emotion induced by music through a crowdsourcing game. Information Processing & Management_ (A. Aljanaki, F. Wiering, R. C. Veltkamp. , 2015.)](http://www2.projects.science.uu.nl/memotion/emotifydata/).
A prediction is made using the training set and songs which need to be classified. 

#### Flow
Firstly the training set is loaded in. Using these sets and Gradient Boosting, the excitedness and happiness are predicted. Gradient Boosting is mostly used as ranking machine learning classifier, which makes it useful when ranking songs by their moods given many parameters. Moods are classified from -10 to 10 with 10 being the most happy/excited and -10 being the most sad/unexcited.

#### Feedback
Because the training set is small, the predictions can vary quite a bit. For this reason, song feedback is implemented. Using user feedback about the mood of a song, the set can be retrained and can become more accurate. The user gives the mood of a song in their history if they feel that is has been wrongly classified. If the user thinks a song is happier than the analysis indicated, they can change it to the desired happiness. 



## Song recommendation

There are three ways in which songs are recommended. All three ways base their recommendation on songs that the user listened to and on a given mood. In order to recommend the songs the recommendation tool from the Spotify API is used together with the mood analysis function. The mood analysis function returns the excitedness and happiness of songs. 

### Mood recommendation

This type of recommendation is based on the desired mood of a user. The user can choose to be either excited, sad, neutral, mellow or angry. Based on this given mood and the current mood of the user a target mood gets calculated. The target mood is always in the middle of the current mood and the target mood. 

#### Flow

The Spotify API gets the five most recently listened to songs and uses this to find fifty songs to recommend. These fifty songs go through the mood analyser to obtain the excitedness and happiness of the songs. Thereafter the songs get ordered based on their Euclidean distance from the target mood. 

### Mood determination
Based on the excitedness and happiness values five moods can be determined:
* excited: excitedness   -   10, happiness   -   10
* mellow: excitedness   -   -10, happiness   -   10
* angry: excitedness   -   10, happiness   -   -10
* sad: excitedness   -   -10, happiness   -   -10
* neutral: excitedness   -   current excitedness of user, happiness   -   current happiness of user

### Usage
The function can be called with the API.

## Event recommendation
This type of recommendation is based on a given event. The user can choose between the events party, study and karaoke. Based on these events, song features that correspond to the events get determined. The target mood is the current mood of a user.

### Flow
The features that correspond to a given event are given to the Spotify recommendation API to recommend fifty songs. These fifty songs go through the mood analyser to obtain the excitedness and happiness of the songs. Thereafter the songs get ordered based on their Euclidean distance from the target mood, the target mood is the current user mood.

### Features
The features of a song are preset by Spotify. Every feature has its own meaning, understanding the meaning of every feature is important when analysing moods and events. 
* Danceability:
Describes how suitable a track is for dancing with a number between 0.0 and 1.0.
* Acousticness:
Confidence measure of how certain a track is acoustic from 0.0 to 1.0.
* Energy:
Determines how intense and active a song is from 0.0 to 1.0.
* Instrumentalness:
Confidence measure of how certain a track lacks vocals from 0.0 to 1.0. Meaningless vocal sounds are counted as instrumental sounds but words are seen als vocals.
* Loudness:
The overall amount of decibels in a song.
* Speechiness:
Confidence measure of how certain a song has only vocals on a scale of 0.0 to 1.0. A value between 0.33 and 0.66 indicates a combination of music and vocals.
* Tempo:
The overall beats per minute of a song.
* Valence:
The overall positivity given by a song on a scale of 0.0 to 1.0.

These features can now be used to determine their importance and range within certain events or moods. 

### Feature determination
For the determination of the features a testset was created. This testset contained seventy songs per event. Every event had seven preselected Spotify playlists which fall in the events category. From every playlist, ten songs were selected. The song features are received from Spotify. The features are put together and groups of songs began to form, this can be seen in figure 2. The groups are used to classify and select songs within a certain event. Outliers are filtered by having a rule of thumb that at least 10% of all songs have to be below the range. So if 9% of the songs are above 0.5 danceability, then they are not counted and the range is cut off at 0.5 danceability.
 
In figure 2, the classified parameters for dance songs are: 
* minimal danceablility: 0.4                                     
* minimal energy:  0.5 
* minimal loudness: -10  
* minimal tempo: 60
* maximal acousticness: 0.2                                       
* maximal instrumentalness: 0.15
* maximal loudness: -2
* maximal speechiness: 0.3 
* maximal tempo: 130

For karaoke songs, the parameters are as shown in figure 3: 
* minimal energy: 0.1
* minimal loudness: -15
* maximal instrumentalness: 0.15
* maximal loudness: -4
* maximal speechiness: 0.2

Lastly study songs are classified as figure 4:
* minimal acousticness: 0.6
* minimal instrumentalness: 0.5
* minimal loudness: -30,
* maximal danceablility: 0.1
* maximal energy: 0.35
* maximal instrumentalness: 1.0
* maximal loudness: -10
* maximal speechiness: 0.1

By giving back recommendations based on the classified parameters, songs within a certain event can be recommended by Spotify. 

![](https://github.com/SkylarGeeta/Pictures/blob/master/photo5816533626559508725.jpg)

_Figure 1: Legend of parameter graphs_

![](https://github.com/SkylarGeeta/Pictures/blob/master/photo5816533626559508726.jpg)
_Figure 2: Parameter graph of 70 dance songs._
![](https://github.com/SkylarGeeta/Pictures/blob/master/photo5816533626559508724.jpg)
_Figure 3: Parameter graph of 70 karaoke songs._
![](https://github.com/SkylarGeeta/Pictures/blob/master/photo5816533626559508727.jpg)
_Figure 4: Parameter graph of 70 study songs._
### Usage
The function can be called with the API RecommendationMetric.

## Selected song recommendation
This type of recommendation is based on one given song. The user can choose a song from their history. The target mood is the current mood of a user.

### Flow
The given song is given to the Spotify recommendation API to recommend fifty songs. These fifty songs go through the mood analyser to obtain the excitedness and happiness of the songs. Thereafter the songs get ordered based on their Euclidean distance from the target mood, the target mood is the current user mood.

### Usage
The function can be called with the API
