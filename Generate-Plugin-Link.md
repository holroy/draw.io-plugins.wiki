To use files from github as plugins in draw.io, you need to have a proper link to the javascript file. One way to do this is to use [rawgit.com](//rawgit.com/) to make this link.

The procedure to follow is:

* Navigate to the plugin you want to install from [draw.io plugins](//github.com/holroy/draw.io-plugins)
* Click on the <kbd>History</kbd> button located to the right of the filename
* Click on the <kbd><></kbd> button to reposition the entire repository to the given version
* You should now see a version of the file, with something like `Tree: 64e4130dc5` in front of the file name
* Copy the link address provided by the _Raw_ button
* Go to [rawgit.com](//rawgit.com/) and paste the link into the topmost box
* Copy the _Production_ link box, and use this as the plugin link
* Do note that you need to make a new link, if the file is updated

<sub>This procedure is partly based upon [Link and execute external JavaScript file hosted on GitHub](http://stackoverflow.com/questions/17341122/link-and-execute-external-javascript-file-hosted-on-github)</sub>