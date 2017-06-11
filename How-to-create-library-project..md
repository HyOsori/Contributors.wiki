# How to create library project at Android Studio

## 1. Create new Project

Create new project for your library. This project will include library module and sample application module.

* File > New > New Project to create your library project.

    <img src="https://user-images.githubusercontent.com/17852124/27010352-6741ffec-4edd-11e7-8b53-ec7acec99456.png" width=400>

* Put your library project name and click next.
 
    <img src="https://user-images.githubusercontent.com/17852124/27010355-6adb25b6-4edd-11e7-8685-d8996a591504.png" width=800 />

* Select your min SDK version and click next. If you don't know SDK exactly, just click next!

    <img src="https://user-images.githubusercontent.com/17852124/27010357-6e6e33b2-4edd-11e7-9377-4adb22b3559b.png" width=800/>

* Select your application MainActivity format. If you don't know how it works, just click Empty Activity and click next

    <img src="https://user-images.githubusercontent.com/17852124/27010360-723674f0-4edd-11e7-9fd5-9902558d5e2a.png" width=800 />

* Click finish!

    <img src="https://user-images.githubusercontent.com/17852124/27010363-76194084-4edd-11e7-9406-235eb0b18903.png" width=800 />


## 2. Create new library module

When you open created project, you can see project and application module.

You have to add library module on your project. In this section, you add new library module and import this library on your application module. 

* File > New > New Module to create library module

    <img src="https://user-images.githubusercontent.com/17852124/27010364-7c4a5862-4edd-11e7-9751-3bb51fbcc505.png" width=400 />

* Select Android Library and click Next

    <img src="https://user-images.githubusercontent.com/17852124/27010365-81327e18-4edd-11e7-9b75-1ec60d4d4227.png" width=800 />

* Click finish!

    <img src="https://user-images.githubusercontent.com/17852124/27010366-84e356a4-4edd-11e7-9539-7785953459ca.png" width=800 /> 

After this, creation library module is done. Then .. Let's import your library module on your application module at this project.

Go to application module build.gradle file.

add this code on your depencencies .

```gradle
dependencies {
    ......

    debugCompile project(':yourlibrarymodule')
}
```

<img src="https://user-images.githubusercontent.com/17852124/27010367-8a35fb66-4edd-11e7-9c4c-aeeccc361f38.png" width=800 />

At yourlibrarymodule, write your own library module name. Then you can use your library at your application module.

***Do it!***

## 3. How to upload your library on JitPack

http://thdev.tech/androiddev/2016/09/14/Android-AAR-Publish-Jit.html