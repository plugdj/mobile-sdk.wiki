# FAQ

### Does this library provide access to all features of the app?

This API doesn’t provide access to all features of the app. However, we’ll continue to work on adding new features in coming months, if you have a suggestion what you would like to have in the API feel free to contact us via email mobile-sdk@plug.dj.

### Is it possible to start my activity?

It’s impossible to start your activities as your extension will run in the app process which means that your activities won’t be registered. Fortunately, there is available API that allows you to start an activity with your fragment.

### How does it work?

It's simple at the beginning it scans all the packages/applications installed on your device looking for metadata in manifests. If it found anything, it will do additional checks to make sure that it's an extension. Then it copies the apk file/s into a safe place, compiles and creates class loader which loads your main class and all your code. 


### Can I start my own Service?

The answer is yes and no - weird isn’t it? You won’t be able to start your service in the app process but it’s possible to start your service in your extension process however, your service won’t be able to access any of the plug API. The only way to overcome this is to use AIDL which will allow communication with your service.

### My extension works fine on Android X but doesn't on version X

You need to be careful of what methods will you use in your code as not all methods are available in older releases of Android. Also, make sure that your project doesn't include any of dependencies that are used by plug.dj, if you need to add a library that we use then you should modify your Gradle configuration and change 'compile' to 'provided' this won't pack such libraries into your apk file, instead it will use it from the app.
