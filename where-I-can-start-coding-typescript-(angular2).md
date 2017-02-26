All the scripts should be on the folder app.
for the hello world as example, the script start on ch4.
you are free to add any new folder as learning for example hadich4 by replicating the ch4 or adding your own try from another tutorial to share knowledge on learning angular2.

in the ch4 there is the ts folder that could have many applications or modules.
the first shared module is hello-world, we could add more modules demos on the same ts folder for now.

insite the hello-world module you will notice as a start up there is 

1- app.js
2- app.html
3- index.html
4- meta.json


the meta.json is important to be copied and placed on your own folder on same pattern.
for example if you have hadinewtutorial.
you chould create app/hadinewtutorial/ts/modulename1/meta.json

the modulename1 could be more as second module example app/hadinewtutorial/ts/modulename2/meta.json

the meta.json will let your module be generated automatically on the home page so we can click the link and see your module. this is not an angular2 specific, but the bolarplate design pattern specific. done to be easily known and tested in the gulp automated system.

the meta.json have the following code.
`{
  "title": "Hello world application in TypeScript",
  "description": "Hello world application in TypeScript",
  "id": 2,
  "presented": true
}`

the title of your module.
the description of your module
the id should be unique, any conflicts with the number could lead to conflict in ordering your module to be viewed.
presented is always true, as published, or it won't display on the list of modules on the npm start.
