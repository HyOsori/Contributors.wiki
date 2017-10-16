# Android Study

### index

* <a href="#custom_dialog">CustomDialog</a>
* <a href="#fragment_viewpager">Fragment ViewPager</a>
* <a href="#mvp_pattern">MVP pattern</a>
* <a href="#shortcut">Shortcut Key of Android studio</a>
* <a href="#about_context">About Context</a>

# <a name="custom_dialog">CustomDialog</a>

***component***
* [CustomDialogActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week1/CustomDialogActivity.java)

    CustomDialog 를 띄울 Button과 실제 dialog 에 띄워질 내용을 다룬다.

* [activity_custom_dialog.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_custom_dialog.xml)

    CustomDialog를 다룰 study의 activity 화면


* [item_custom_dialog.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/item_custom_dialog.xml)

    Customize 할 dialog layout


# <a name="fragment_viewpager">Fragment ViewPager</a>

***component***

* [ViewPagerActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week2/ViewPagerActivity.java)

    ViewPager 를 가지고 있는 activity 이다. 여기에 fragment 들을 추가해서 fragment ViewPager 를 만들 것 이다.

* [activity_viewpager.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_viewpager.xml)

    ViewPagerActivity 의 layout 이다 TabLayout 과 ViewPager로 이루어져 있다.


* [ViewPagerAdapter](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week2/ViewPagerAdapter.java)

    ViewPager 가 Fragment 를 가지게 하려면 FragmentPagerAdapter 를 상속받은 Adapter 를 ViewPager 에 달아줘야한다.

* [FirstFragment.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week2/FirstFragment.java)

    첫번째 fragment 객체이다. 별건 없다.

* [fragment_first.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/fragment_first.xml)

    ViewPager 첫번째로 들어가있는 fragment 의 layout 이다. 별건 없다.

* 2번째, 3번째 fragment 들 또한 1번째와 마찬가지로 별게 없기 때문에 생략한다.


# <a name="mvp_pattern">MVP pattern</a>

***component***

* [Cat.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week3/Cat.java)

    Cat model 이 정의 되어있는 class 이다.

* [CatContract.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week3/CatContract.java)

    해당 app 의 view 와 presenter 가 정의되어있는 class 이다. view interface 에는 실제 화면에서 갱신되는 일들이 정의되어있고, presenter interface 에는 user 의 action 을 notify 해줄 일들이 정의되어있다.

* [CatActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week3/CatActivity.java)

    Android 에서는 Activity 자체가 View 의 역할을 한다. 따라서 Activity 는 Contract 에서 정의된 View interface 를 상속받는다.
    

* [CatPresenter.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week3/CatPresenter.java)

    Cat Presenter 는 Contract 에서 정의된 Presenter interface 를 상속 받는다. user 의 action으로 인해 들어온 notify 들에 대해서 적절한 model 갱신 및 view update 작업을 실행한다.

* [activity_cat.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_cat.xml)

    해당 activity 의 layout 이다. 고양이의 hp, name, 고양이 image, 그리고 button 2개로 구성되어있다.

# <a name="shortcut">Shortcut Key of Android Studio</a>

|number|Shortcut key|description|pic| 
|:--- |:----|:----:|:----:|
|1| Shift + F10 |" project run "||
|2| Ctrl + F9 |" project build "||
|3| Ctrl + D | " Duplicate current line or selected blocks "||
|4| Ctrl + Y | " Delete current line or seleted blocks "||
|5| Alt + Shift + up / down | " Move current line to up / down "||
|6| Ctrl + Alt + L | " Reformat Code"||
|7| Shift + F6 | " Rename variable or method "|<img src="https://user-images.githubusercontent.com/26712130/31594974-5bfbde92-b273-11e7-9994-6c8289dd06cb.png" width=300/>|
|8| Ctrl + G | " Go to line"||
|9| Alt + Enter | " Quick fix "||
|10| Ctrl + / | " comment / uncomment "||
|11| Ctrl + Shift + A | " find action "||


# <a name="about_context">About Context</a>

TODO: ...