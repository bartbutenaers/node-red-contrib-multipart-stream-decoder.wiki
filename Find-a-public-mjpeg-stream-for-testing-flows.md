Sometimes it is useful to find public free available streams on the internet, to be able to test this node.  For example in case you don't have a camera yet, and you want to start playing with this node anyway.

***ATTENTION!!!***: some of these streams are from private camera's from people or companies that are NOT aware their camera being exposed to the internet.  Please don't make (ab)use of such streams!!!  Everybody has the right to have its privacy!!!

You will find a lot of webpages, offering free MJPEG stream url links.  However those lists are not maintained, and the links will be broken.  Because the camera's have been removed, or are not public accessible anymore.

Note that there are also similar websites that show M3U8 streams for showing live camera's, which could be used to test the MP4frag nodes in Node-RED.

Using the following steps, you can find such free MJPEG streams:

1. Navigate to [http://www.opentopia.com/webcam](http://www.opentopia.com/webcam) and find a stream that you like.

   Note that this will probably also work on other websites that offer free camera streams (like e.g. [insecam.org](http://www.insecam.org/), ...), but I haven't tested those...

2. Start an mjpeg stream to that selected camera, by selecting ***"live feed"*** in the dropdown:

   ![image](https://user-images.githubusercontent.com/14224149/208250162-13893bef-fff9-464c-800a-a910be2ca7ce.png)

   P.S. most of the camera's have this option, but not all of them...

3. Once the stream has started, do richt-click on the image and choose the ***"Inspect"*** option:

   ![image](https://user-images.githubusercontent.com/14224149/208250330-35efd141-bae3-4a21-8104-855d01fb696e.png)

   For this tutorial I have been using Chrome.  It might be that you need to do this differently in other browser types, e.g. via the Network tab of their Developer Tools.

4. The html code of the image element will be highlighted, and in the ***"src"*** attribute you will see the MJPEG url of the public camera:

   ![image](https://user-images.githubusercontent.com/14224149/208250461-13ac884d-1641-4d16-be9e-c7567876cf73.png)

5. You can copy this url now.

6. Paste this url inside the config screen of this node-red-contrib-multipart-stream-decoder node.