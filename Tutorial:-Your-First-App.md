### Creating the folder
Creating an app is simple, first create a new folder in the `apps` folder called `com.tutorial.firstapp`<br/>
<br/>
Now, in that folder, create the following files:<br/>
~~~
com.tutorial.firstapp
    icon.png
    index.html
    main.css
    main.js
    manifest.json
~~~
<br/>
Note: icon.png must be a valid image, it can be any image but it is recommended to use a square `512x512` PNG image<br/>

### Creating the app's manifest file
Now, in `manifest.json`, add the following:
~~~json
{
  "minVersion": 1,
  "manifestVersion": 2,
  "appVersion": "v1.0.0",
  "waf": false,
  "id": "com.tutorial.firstapp",
  "name": "My First App!",
  "author": "tutorial",
  "description": "Tutorial App",
  "repo": "https://example.com",
  "icon": "icon.png",
  "entrypoint": "index.html"
}
~~~
more information about the manifest format is available [here](https://github.com/Bluebotlaboratories/KWebBrew/wiki/The-Manifest-File)<br/>

### Creating the index.html file
Now in index.html, add the following:<br/>
~~~html
<!DOCTYPE HTML>
<html>
<head>
  <meta name="viewport" content="user-scalable=no"/>
  <script src="file:///mnt/us/kwebbrew/polyfill.min.js"></script>
  <script src="file:///mnt/us/kwebbrew/sdk.js"></script>

  <script src="./main.js"></script>
  <link href="./main.css" rel="stylesheet">

  <title>My First APP</title>
</head>
<body>
  <h1>My First KWebBrew App!</h1>

  <button id="myButton" onclick="buttonClick()">Click Me!</button>
</body>
</html>
~~~

This file stores the html source code of the app, you _can_ include the Javascript in this file, however, it is recommended that you put the Javascript in a seperate file for better clarity<br/>

### Coding the Javascript logic
Now in the `main.js` file, add the following:
~~~js
// Tutorial App!!!
function buttonClick() {
  document.getElementById("myButton").innerHTML = "CLICKED!"
}
~~~
This gives the button logic

### Adding some style
Finally, we will add the following to `main.css`:
~~~css
button {
  border-radius: 15px;
}
~~~
This CSS will simply give the button rounded corners<br/>

### Testing it out
Now you should be able to open KWebBrew on your Kindle, and launch your new tutorial app:
![Click Me](https://user-images.githubusercontent.com/69104218/222188077-eb791cdd-2fe9-4f87-a3d6-5231b7d6a978.png)
![Clicked](https://user-images.githubusercontent.com/69104218/222188096-e6f36e6c-6ee2-4127-8874-050a6e9ce97d.png)
