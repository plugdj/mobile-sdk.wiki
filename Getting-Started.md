We expect you to have basic knowledge of Java language and Android SDK as this documentation won’t cover any of these.
The Javadoc website for the library is available here: [https://plugdj.github.io/mobile-sdk/javadocs/](https://plugdj.github.io/mobile-sdk/javadocs/)

## Getting the library
At first, you need to download the library which you can download from here: [https://github.com/plugdj/mobile-sdk/releases](https://github.com/plugdj/mobile-sdk/releases)

Creating project
Open Android Studio and create a new project just like you'd create a typical Android application. The only difference is that your application package must look like ‘dj.plug.plugin.<your_nickname>.<extension_name>’ or ‘dj.plug.plugin.<extension_name>’ otherwise, your extension won’t be recognised.


## Extension module
To make it fully compatible with the app, you have to create an additional android module in your project which should contain all your code and resources.

## Importing library
Once you downloaded the library, you can import it into your extension module. Copy ‘plug-SDK.aar’ to <your_project_folder>/<your_module_name>/libs and then open your Gradle configuration for this specific module and add it.

## Main class
It’s a time to create your main class which must extend PDJExtension, or it won’t load your extension.

Now you need to edit AndroidManifest of your application and add a few metadata required by the app such as:

`<meta-data android:name=“pdjExtensionName” android:value=“YOUR_EXTENSION_NAME“ />`

`<meta-data android:name=“pdjExtensionClass” android:value=“YOUR_PACKAGE.NAME_OF_YOUR_MAIN_CLASS“ />`

`<meta-data android:name=“pdjExtensionAuthors” android:value=“AUTHOR1, AUTHOR2“ />`

`<meta-data android:name=“pdjExtensionDescription” android:value=“BRIEF_DESCRIPTION_OF_YOUR_EXTENSION“ />`

`<meta-data android:name=“pdjExtensionVersion” android:value=“VERSION_OF_YOUR_EXTENSION“ />`

`<meta-data android:name=“pdjExtensionLink” android:value=“LINK_TO_YOUR_WEBSITE_OR_GITHUB“ />`

Now you’re done! If you set everything correctly, the app should be able to discover your extension and display it in the Extensions Activity where it can be enabled.

## Examples
If you don't get it yet just don't worry, take your time and check out our example project to see how's done.

### Projects:
 * [Example #1](https://github.com/plugdj/mobile-sdk/wiki/Example-%231)
 * Example #2 (TODO)