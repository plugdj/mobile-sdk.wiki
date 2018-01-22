If you still don't know how to create your extension for plug.dj here is an example:

[Source Code](https://github.com/plugdj/mobile-sdk/tree/master/examples/mobilesdkexample1)

## Step 1
 - Name your application however you want, in my case I named it mobile-sdk-example1.
 - Change your package name so it starts with `dj.plug.plugin.<your_name>.<extension_name>`.
 - Don't include C++ or Kotlin support.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step1.png?raw=true)

## Step 2
Set your minimum Android API level, don't set it to lower than 19.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step2.png?raw=true)

## Step 3
This step is completely optional, but we recommend to set it to `Add No Activity`
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step3.png?raw=true)

## Step 4
Now you can create your extension module where you'll write your code.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step4.png?raw=true)

## Step 5
Select `Android Library`.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step5.png?raw=true)

## Step 6
Unlike in the app module here, you can set all fields to whatever you want.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step6.png?raw=true)

## Step 7
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step7.png?raw=true)

## Step 8
Open `build.gradle` for app module and add `compile project(":<your_module_name>")` in dependencies.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step8.png?raw=true)

## Step 9
Now we need to import `plug-sdk-release.aar` which contains crucial APIs. The easiest way to do it is to switch from `Android` to `Project` view then copy the file to `<your_module_name>/libs/`. 
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step9.png?raw=true)

## Step 10
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step10.png?raw=true)

## Step 11
Add `provided(name: 'plug-sdk-release', ext: 'aar')` to your dependencies in `build.gradle` for your extension module.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step11.png?raw=true)

## Step 12
Finally, you can create your main class which will be loaded by the app.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step12.png?raw=true)

## Step 13
Do exactly as in the picture below, however, you can change the name and keep the package as it is.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step13.png?raw=true)

## Step 14
Override onEnable and onDisable methods and add your code.  
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step14.png?raw=true)

## Step 15
Now, open your main android manifest file and add required meta-data just as in the picture below.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step15.png?raw=true)

## Step 16
As we don't have an activity in our project we have edit launch configuration.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step16.png?raw=true)

## Step 17
Change `Default Activity` to `Nothing` and click `OK`. When you try to run your extension Android Studio will compile it and install it on an emulator or your device.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step17.png?raw=true)

## Step 18
Now when you open the app go to Extensions view and enable your extension to see the results.
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step18.png?raw=true)
![](https://github.com/plugdj/mobile-sdk/blob/master/images/example/step19.png?raw=true)
