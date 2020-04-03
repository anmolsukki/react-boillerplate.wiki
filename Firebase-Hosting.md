go to >> https://console.firebase.google.com/

select >> [Your Firebase projects] OR [Add new Project]

select >> Hosting

select >> Get Started

Install >> ```sudo npm install -g firebase-tools``` on system globally

then run ```firebase login``` on project terminal

then run ```firebase init``` and select which firebase CLI features want to use (for select feature:- <b>scroll down key</b> for which feature want to use and press <b>space key</b> for select the feature)

select >> <b>Use an existing project</b> or <Other Option>

then when seeing "_What do you want to use as your public directory?_" type >> <b>build</b>

then when seeing _Configure as a single-page app (rewrite all urls to /index.html)?_  type >> <b>Y</b>

then when seeing _File build/index.html already exists. Overwrite? (y/N)_  type >> <b>N</b>

then run ``firebase deploy```

then copy <b>Hosting URL</b> and run in browser

