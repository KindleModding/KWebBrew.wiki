Each app has a `manifest.json` file, for example, the one for kchess is:
~~~
{
  "minVersion": 1,
  "waf": false,
  "name": "devtools",
  "version": 1,
  "author": "Bluebotlaboratories",
  "description": "Chess on a Kindle!",
  "repo": "https://github.com/Bluebotlaboratories/KWebBrew",
  "icon": "icon.jpg",
  "entrypoint": "index.html"
}
~~~

Here's a quick explanation of what everything does:
| Key         | Description                                                             |
|-------------|-------------------------------------------------------------------------|
| minVersion  | The minimum KWebBrew version required to run                            |
| waf         | RESERVED FOR FUTURE USE - Setting to true will cause the app to not run |
| name        | The display name of the app                                             |
| version     | The version of the app                                                  |
| author      | The author of the app                                                   |
| description | A short description of the app                                          |
| repo        | A link to the repository or mobileread thread                           |
| icon        | The name of the icon file in the app's directory                        |
| entrypoint  | The name of the main app file in the app's directory                    |

The current latest version number (for minVersion) is: 1
For historic reference, previous version numbers were:
| Version Number | Version |
|----------------|---------|
| 1              | v1.0.0  |
