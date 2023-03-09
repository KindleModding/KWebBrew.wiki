Since all KWebBrew apps operate under the same "domain" this means that they can all access each others' localstorage and cookies, this is why for KWebBrew apps, it is highly recommended that you use this standardised method of naming cookie/localstorage keys:
~~~
<app ID>.<cookie name>
~~~

For example:
~~~
com.kwebbrew.settings.theme
~~~
Woud be the localStorage key used to store the theme used by kwebbrew and set by the `com.kwebbrew.settings` app.

Here is another example, from KChess:
~~~
com.bluebotlaboratories.kchess.boardData
~~~