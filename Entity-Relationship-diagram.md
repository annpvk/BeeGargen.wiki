### Diagram Description

The Entiry Relationship diagram consists of three collections : User, Resource, Media.

All of the relatationship between them is one to many.

A **user** could have a lot of **resources**.

A **resource** could contain a lot of **media**.


![ER diagram](https://github.com/annpvk/BeeGargen/blob/main/docs/ER_Heard.svg)

***
### User collection

**User collection** contains the user's personal data to which he granted access when logging in via Google.

firstName – user name;

lastName – last name of the user;

email – user’s email;

picture – URL link to the user's profile picture;

accessToken – token provided from Google Login for authorization and authentication;

googleId -  a unique user ID in the Google system.

***

### Resource collection
**Resource collection** contains the data about user’s downloaded resources : books, magazines, artices, etc.

title – title of the resource;

notes – notes, additional information;

image – URL link to the picture of the resource;

userId – created by user ID.

***
### Media collection

**Media collection** contains data that is obtained in the process of scanning a photo and generating an audio file according to it. 

imageLinkURL – URL of a link to a photo of the text to Storage;

imageAudioURL – URL link to the user's generated audio file to Storage;

imageText – scanned text from image;

locale – the language of the scanned text;

ssmlTextMarkup – ssml markup for audio generation;

isTextEdited – indicator that the text has been edited by user;

audioDuration – duration of the generated audio recording in seconds;

userId – added by user ID;

resourceId – parent resource identifier.
