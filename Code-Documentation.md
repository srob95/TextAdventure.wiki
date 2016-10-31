activity_main_drawer.xml

> This xml file stores what menu items the user sees 

    <?xml version="1.0" encoding="utf-8"?>
    <menu xmlns:android="http://schemas.android.com/apk/res/android">

> This part creates a "Background Story" menu item 

    <item
        android:id="@+id/nav_story"
        android:title="Background Story" />

> This part creates a "Game Main" menu item 

    <item
        android:id="@+id/nav_gameMain"
        android:title="Game Main" />

> This part creates a "Player Inventory" menu item 

    <item
        android:id="@+id/nav_inventory"
        android:title="Player Inventory" />

> This part creates a "How to Play" menu item 

    <group android:id="@+id/helpGroup">
        <item
            android:id="@+id/nav_help"
            android:title="How to Play" />
    </group>

</menu>

---

fragment_help.xml
> This xml file shows the help fragment that is shown when a user presses help in the menu

     <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Look Example:\n   “Look at gem”\nMove Example:\n   “Move north”\nTake Example:\n   “Take sword from cell”\nPut Example:\n   “Put sword in cell”\nHint:\n “You can Look at me or Look at Locations“"
        android:id="@+id/helpDescription"
        android:textSize="20sp"
        android:paddingLeft="24sp"
        android:layout_margin="12sp" />
------------------------
strings.xml
> This xml file stores the string value for the storyline

    <resources>
    <string name="app_name">TextAdventure</string>
    <string name="navigation_drawer_open">Open navigation drawer</string>
    <string name="navigation_drawer_close">Close navigation drawer</string>
    <string name="action_settings">Settings</string>

> This unit stores the chapter 1 story

    <string name="chapter1">
       The game takes place in the kingdom of Warwick along time ago. The player is identified as an adventurer/treasure hunter, sneaking into the forbidden ruins of Doven in search of adventure and unfathomable wealth and riches. You have spent many years travelling the lands, gathering up strange tales about the forgotten castle, tales that tell of treasures fit for kings, dark and evil monsters and puzzles built by minds that cannot be human. Now is your time to fulfill your destiny and find the riches that you have dreamed about.
    </string>

> This unit stores the chapter 2 story

    <string name="chapter2">
        The king of the land has caught wind of your plans, and has sent his elite soldiers to impede your way. Up until now, none has been able to stop you. As you cross the hill and the castle comes into view, you see a figure in a dark cloak standing before you. The figure has a hood over their head so their face is cast in shadow. You do not recognise the person. Suddenly a voice rings out, but strangely you feel like the voice is in your mind.
    </string>

> This unit stores the chapter 3 story

    <string name="chapter3">
     “Traveeeeelllleerrr, adveeeentureeeerrr, TREASURE seekeeeeeer…. “ the voice hisses. “I am the graaaaaand wizard, appointed by King -------. Heeeeere I stand to stop youuuuuuuu. But I will defyyyyy my masteeeeers wishes and giiiive you what you deseeeerve, TREASURE hunteeeeeeeeerrrrrr.”
    </string>

> This unit stores the chapter 4 story

    <string name="chapter4">
      Suddenly, the sky goes dark and you feel a burning sensation moving up from your feet, up to your abdomen, up, up to your face, hotter and hotter. As your vision starts to get blurry, you manage to see 2 points of light in the darkness of the hood on the figure, like burning, hate filled eyes….
    </string>

> This unit stores the chapter 5 story

    <string name="chapter5">
      …You wake up in a dark room. The floor feels like rock, and you immediately believe that you are in a jail cell. You vision starts adjusting to the darkness and you realise the dim amount of light is coming from a candle on the table beside you. As you stand up, you take the candle and hold it up high to try to see the rest of the room. The walls are made of stone and completely surround, except for one side that seems to be an opening. The opening looks like it leads down a hall and you think you can almost make out a sign at the end of the hall…
    </string>

> This unit stores the chapter 6 story

    <string name="chapter6">
        So begins your adventure!
        Find a way to escape your predicament and seek out the treasures that you have dreamed about!
    </string>

    </resources>
------------------------
colors.xml
> This xml file stores the colour values

    <?xml version="1.0" encoding="utf-8"?>
    <resources>
    <color name="colorPrimary">#3F51B5</color>
    <color name="colorPrimaryDark">#303F9F</color>
    <color name="colorAccent">#FF4081</color>
    </resources>
------------------------
dimens.xml
> This xml file stores the dimension values for the game

    <resources>
    <!-- Default screen margins, per the Android Design guidelines. -->
    <dimen name="nav_header_vertical_spacing">16dp</dimen>
    <dimen name="nav_header_height">50dp</dimen>
    <!-- Default screen margins, per the Android Design guidelines. -->
    <dimen name="activity_horizontal_margin">16dp</dimen>
    <dimen name="activity_vertical_margin">16dp</dimen>
    <dimen name="fab_margin">16dp</dimen>
    </resources>
------------------------
drawables.xml
> This xml file stores the drawables for the game

    <resources xmlns:android="http://schemas.android.com/apk/res/android">
    <item name="ic_menu_camera" type="drawable">@android:drawable/ic_menu_camera</item>
    <item name="ic_menu_gallery" type="drawable">@android:drawable/ic_menu_gallery</item>
    <item name="ic_menu_slideshow" type="drawable">@android:drawable/ic_menu_slideshow</item>
    <item name="ic_menu_manage" type="drawable">@android:drawable/ic_menu_manage</item>
    <item name="ic_menu_share" type="drawable">@android:drawable/ic_menu_share</item>
    <item name="ic_menu_send" type="drawable">@android:drawable/ic_menu_send</item>
    </resources>
------------------------
styles.xml
> This xml file stores the style values for the game

    <resources>

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>

    <style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>

    <style name="AppTheme.AppBarOverlay" parent="ThemeOverlay.AppCompat.Dark.ActionBar" />

    <style name="AppTheme.PopupOverlay" parent="ThemeOverlay.AppCompat.Light" />

    </resources>
------------------------
side_nav_bar.xml
> This xml file stores configuration for the side menu

    <shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">
    <gradient
        android:angle="135"
        android:centerColor="#e6e6e6"
        android:endColor="#d9d9d9"
        android:startColor="#e5e1de"
        android:type="linear" />
    </shape>
------------------------
fragment_commands.xml
> This xml file configures how a user can control the game

    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">
> Scrollview is the layout container that allows the game content to be larger than the device and be able to scroll

    <ScrollView
        android:id="@+id/scrollView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:layout_alignParentTop="true"
        android:layout_toEndOf="@+id/descriptionView"
        android:layout_toRightOf="@+id/descriptionView"
        android:fillViewport="true">


        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent">


            <EditText
                android:id="@+id/commandProcessor"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Enter Command"
                android:paddingLeft="10sp"
                android:paddingTop="10sp"
                android:layout_alignParentTop="true"
                android:layout_alignParentLeft="true"
                android:layout_alignParentStart="true"
                android:layout_toLeftOf="@+id/confirmButton"
                android:layout_toStartOf="@+id/confirmButton" />

> Button is used to create a confirmation button for the user

            <Button
                android:id="@+id/confirmButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Confirm"
                android:layout_alignParentTop="true"
                android:layout_alignParentRight="true"
                android:layout_alignParentEnd="true" />

            <ScrollView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:id="@+id/scrollView2"
                android:layout_alignParentRight="true"
                android:layout_alignParentEnd="true"
                android:layout_below="@+id/commandProcessor"
                android:layout_alignParentLeft="true"
                android:layout_alignParentStart="true"
                android:layout_marginLeft="10sp"
                android:layout_marginRight="10sp"
                android:layout_marginTop="10sp"
                android:layout_alignParentBottom="true">

                <TextView
                    android:id="@+id/responseText"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:textSize="18sp"
                    android:text="Begin"
                    android:layout_below="@+id/commandProcessor"
                    android:layout_centerHorizontal="true" />
            </ScrollView>


        </RelativeLayout>


    </ScrollView>
    </LinearLayout>