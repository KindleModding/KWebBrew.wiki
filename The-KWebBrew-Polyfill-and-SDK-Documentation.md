## The Polyfill
The KWebBrew Polyfill is provided by [polyfill.io](https://polyfill.io) containing many polyfills for the browser<br/>
However, by nature, some things cannot by added by a polyfill, namely:<br/>
- [Arrow Functions](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/Arrow_functions)<br/>
- [Default Parameters](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/Default_parameters)<br/>
<br/>
To use the polyfill you only need to include the file in your html entrypoint (usually `index.html`) and then just use the functions as you would normally.<br/>
For more information on what functions are included, see:<br/>

[this file](https://github.com/Bluebotlaboratories/KWebBrew/blob/main/downloadPolyfill.ps1)

## The SDK
Currently, the SDK is a work-in-progress but so far includes the following functions:<br/>

### fetchFile
~~~js
fetchFile(url, timeout=2000, fixKindleFormatting=true)
~~~
Fetches the contents of a file given a URL parameter, this is usually used to get the contents of local files, returns a promise with the result being the contents of the location as a string<br/>
#### Parameters:
| Paremeter           | Description                                                                                          |
|---------------------|------------------------------------------------------------------------------------------------------|
| url                 | The url of the file, this function is most commonly used with file:// urls                           |
| timeout             | Amount of time until the iframe is removed                                                           |
| fixKindleFormatting | When retrieving local files such as JSONs, the Kindle's browser often preformats it in a strange way |

### getDirectory
~~~js
getDirectory(location)
~~~
Fetch the list of files and folders in a directory, returns a promise with the result being an array of objects as so:
~~~json
[{
    "name": "ExampleFolder",
    "path": "file:///mnt/us/ExampleFolder/"
},
{
    "name": "ExampleFile.txt",
    "path": "file:///mnt/us/ExampleFile.txt"
}]
~~~
#### Parameters
| Parameter | Description                          |
|-----------|--------------------------------------|
| location  | The file:// url of the folder to get |

### flashDisplay
~~~js
flashDisplay()
~~~
A work-in-progress function that will invert the page momentarily, essentially replicating an eInk refresh

### joinPaths
~~~js
joinPaths(path1, path2)
~~~
A function which will concatenate two paths properly and return the result, ie:
~~~js
joinPaths("file:///mnt/us/ExampleFolder", "AnotherFile.html")
//-> 'file:///mnt/us/ExampleFolder/AnotherFile.html'
~~~
#### Parameters
| Parameter | Description                    |
|-----------|--------------------------------|
| path1     | The first path to concatenate  |
| path2     | The second path to concatenate |

**NOTE: This function ONLY accepts TWO arguments**