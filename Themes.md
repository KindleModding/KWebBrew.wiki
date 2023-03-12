As of v1.2.0 KWebBrew supports themes!

Themes work almost exactly the same as apps, if you haven't, it is recommended you read the tutorial on making a KWebBrew app

Theme's differ in the sense that:
- They are placed in the `kwebbrew/themes` folder
- They do not use HTML or JS files
- Their manifest format differs

Below is an example of a theme's manifest format:
~~~json
{
    "manifestVersion": 1,
    "themeVersion": "v1.0.0",
    "id": "com.kwebbrew.default",
    "name": "Default",
    "author": "Bluebotlaboratories",
    "description": "The default theme for KWebBrew",
    "repo": "https://github.com/Bluebotlaboratories/KWebBrew",
    "entrypoint": "default.css"
}
~~~
The theme is located in `kwebbrew/themes/com.kwebbrew.default` and as you might have guessed, the corresponding CSS file is located at `kwebbrew/themes/com.kwebbrew.default/default.css`

The CSS file only overrides the KWebBrew dashboard, not any apps, to see what can be changed, look at the `index.html` file or the `main.css` file in the `kwebbrew` folder