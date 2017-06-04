# Android Study

ref: https://github.com/JunsuLime/AndroidStudy

### index

* 1주차: CustomDialog 만들기
* 2주차: Fragment ViewPager 만들기

### CustomDialog 만들기

***component***
* [CustomDialogActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week1/CustomDialogActivity.java)

    CustomDialog 를 띄울 Button과 실제 dialog 에 띄워질 내용을 다룬다.

* [activity_custom_dialog.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_custom_dialog.xml)

    CustomDialog를 다룰 study의 activity 화면


* [item_custom_dialog.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/item_custom_dialog.xml)

    Customize 할 dialog layout


### Fragment ViewPager 만들기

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


### MVP pattern 익히기