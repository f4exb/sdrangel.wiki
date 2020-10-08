The high DPI displays can have compatibility issues and in a typical case some widgets and dialogs cannot be displayed correctly:

![](https://user-images.githubusercontent.com/6025237/93659493-2e280d00-f9f2-11ea-839f-d5cdf51af58f.png)

In which case you should start sdrangel with the QT_AUTO_SCREEN_SCALE_FACTOR environment variable set:

<pre><code>QT_AUTO_SCREEN_SCALE_FACTOR=1 sdrangel</pre></code>
