# Android Study

### index

* <a href="#custom_dialog">CustomDialog</a>
* <a href="#fragment_viewpager">Fragment ViewPager</a>
* <a href="#mvp_pattern">MVP pattern</a>
* <a href="#shortcut">Shortcut Key of Android studio</a>
* <a href="#about_context">About Context</a>
* <a href="#butter_knife">View binding library, Butter Knife</a>
* <a href="#advanced_recyclerView">Customized RecyclerView Library, Advanced RecyclerView</a>
* <a href="#mobile_database_realm">Mobile Database, Realm</a>
* <a href="#customized_calendar">Customized Calender</a>
* <a href="#notification_push">Notification Push</a>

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

|<h3>Shortcut key</h3>|<h3>description</h3>|
|:----|:----:|
| ***Shift + F10*** |어플리케이션 실행하기|
| ***Ctrl + F9*** |프로젝트 빌드|
| ***Ctrl + D*** |현재 라인이나 선택된 블락 복제하기|
| ***Ctrl + Y*** |현재 라인이나 선택된 블락 삭제하기|
| ***Alt + Shift + up / down*** |현재 라인 밑 / 위 로 이동시키기|
| ***Ctrl + Alt + L*** |Coding convention 에 맞춰 코드 정렬|
| ***Shift + F6*** |변수, method 이름, 파일 rename|
| ***Ctrl + G*** |입력한 행, 렬 로 이동하기|
| ***Alt + Enter*** |Quick fix|
| ***Ctrl + /*** |comment / uncomment|
| ***Alt + Insert*** |getter, setter 등 필요한 코드들 자동 생성|
| ***Ctrl + (Shift) + F*** |검색하기(find). Shift 를 포함하면 프로젝트 내에서 검색, 포함하지 않으면 파일 내에서 검색|
| ***Ctrl + (Shift) + R*** |치환(replace). Shift 는 find 에서와 같은 역할을 한다.|
| ***Ctrl + SpaceBar*** |자동완성|

# <a name="about_context">About Context</a>

* [WhatIsContextActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week7/WhatIsContextActivity.java)

    Context 가 무엇인지 예제가 짜여진 Activity 이다.

* [activity_what_is_context.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_what_is_context.xml)

    WhatIsContextActivity 의 layout 이다.

* **Context**

    Application 환경에 관한 정보를 접근하기 위해 필요한 interface 이다.

    Context 로 할 수 있는 일은

    1. **Start activity**
    2) **Bind service, Start service**
    3) **Send broadcast, Receive broadcast**
    4) **LayoutInflate**
    5) **Get device system service**
    6) **Access on device storage**
    7) **Get resource (drawable, string, color)**

    등이 있다.

* Deeper ...

    Context, ContextWrapper, ContextImpl

    Context 는 최 상단 abstract class 이며 ContextWrapper 는 이를 상속 받은 객체이다.

    ContextImpl 는 실제 Context 의 implementation 이 정의 되어 있으며, ContextWrapper 안에 wrapping 되어있다.

    ContextImpl 는 각 component 별로 존재한다. ApplicationContext 는 singletone 이며 항상 동일한 instance 반환

# <a name="butter_knife">View binding library, Butter Knife</a>

* [ButterKnifeActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week8/ButterKnifeActivity.java)

    ButterKnife library 를 activity 에서 어떻게 적용하는 지를 알려주는 예제이다.

* [SampleAdapter.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week8/SampleAdapter.java)

    ButterKnife library 를 recyclerView Adapter 에서 어떻게 적용하는 지를 알려주는 예제이다.

* [activity_butter_knife.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/activity_butter_knife.xml)

    ButterKnife Activity 의 layout 이다.

* [item_butter_test.xml](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/res/layout/item_butter_test.xml)

    ButterKnife RecyclerView 의 item 이다.

# <a name="advanced_recyclerView">Customized RecyclerView Library, Advanced RecyclerView</a>

* [SwipeViewAcitivity.java](https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/java/com/example/wanjukim/myapplication/week2/SwipeViewAcitivity.java)

    Advanced RecyclerView Library에서 RecyclerViewSwipeManager와 createWrappedAdapter를 어떻게 이용하는지 알려주는 예제이다.

* [SwipeViewAdapter.java](https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/java/com/example/wanjukim/myapplication/week2/SwipeViewAdapter.java)

    RecyclerView.Adapter를 상속하고 있는 SwipeableItemAdapter를 어떻게 이용하는지 알려주는 예제이다.

* [SwipeViewHolder.java](https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/java/com/example/wanjukim/myapplication/week2/SwipeViewHolder.java)

    AbstractSwipeableItemViewHolder를 상속하고 있는 ViewHolder를 어떻게 이용하는지 알려주는 예제이다.

* [swipe_example.xml](https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/res/layout/swipe_example.xml)

    Recycle할 view를 contain하는 layout이다.

* [swipe_item_view.xml](https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/res/layout/swipe_item_view.xml)

    Recycle의 대상이 되는 layout이다.

# <a name="mobile_database_realm">Mobile Database, Realm</a>

* [AndroidApplication.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/AndroidApplication.java)

    Realm 객체 초기화

* [Memo.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/model/Memo.java)

    RealmObject Memo class 정의

* [User.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/model/User.java)

    RealmObject User class 정의

* [MyDBMigration.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/MyDBMigration.java)

    Realm schema update 시 migration 하는 코드

* [RealmTestContract.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/RealmTestContract.java)

    Realm test example 의 Presenter 와 View interface 를 정의한 Contract

* [MemoAdapterContract.java]()

    Realm test example 의 MemoAdapter 의 Model 과 View interface 를 정의한 Contract

* [MemoAdapter.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/MemoAdapter.java)

    Realm test example 이 memo 를 띄워주기 위한 adapter

* [RealmTestActivity.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/RealmTestActivity.java)

    Realm test example 의 activity 코드

* [RealmTestPresenter.java](https://github.com/JunsuLime/AndroidStudy/blob/master/app/src/main/java/org/osori/androidstudy/week10/RealmTestPresenter.java)

    Realm test example 의 Presenter 코드

# <a name="customized_calendar">Customized Calender</a>

* [AndroidListAdapter.java](https://github.com/yesb0919/study/blob/master/app/src/main/java/com/example/user/androidstudy/week10/AndroidListAdapter.java)

     List의 adapter 코드

* [CalendarActvity.java](https://github.com/yesb0919/study/blob/master/app/src/main/java/com/example/user/androidstudy/week10/CalendarActvity.java)

    Calendar 의 activity 코드

* [CalendarAdapter.java](https://github.com/yesb0919/study/blob/master/app/src/main/java/com/example/user/androidstudy/week10/CalendarAdapter.java)

    Calendar 의 adapter 코드

* [CalendarCollection.java](https://github.com/yesb0919/study/blob/master/app/src/main/java/com/example/user/androidstudy/week10/CalendarCollection.java)

   Calendar의 이벤트를 저장하기 위한 코드

* [ListViewActvity.java](https://github.com/yesb0919/study/blob/master/app/src/main/java/com/example/user/androidstudy/week10/ListViewActvity.java)

   List View 을 위한 Activity 코드

# <a name="notification_push">Notification Push</a>

* [NotificationActivity.java]
(https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/java/com/example/wanjukim/myapplication/week4/NotificationActivity.java)

   NotificationCompat.Builder와 NotificationManager를 사용하여 Notification Push를 생성하기 위한 Activity 코드

* [NotificationResultActivity.java]
(https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/java/com/example/wanjukim/myapplication/week4/NotificationResultActivity.java)

   Notification을 선택했을 때 실행되는 Activity 코드

* [notification_view.xml]
(https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/res/layout/notification_view.xml)

   Notification을 생성하는 버튼이 포함된 layout xml

* [notification_result_view.xml]
(https://github.com/Wanjuuuuu/AndroidStudy_2017_2/blob/master/app/src/main/res/layout/notification_result_view.xml)

   Notification을 눌렀을 때 보이는 layout xml
