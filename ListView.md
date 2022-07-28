### layout xml file

```
List view in linear layout

    <ListView
        android:id="@+id/list_item"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:dividerHeight="2dp"
        android:listSelector="@color/teal_200"
        />


```

![image](https://user-images.githubusercontent.com/56398175/181400725-63f78892-007a-49f2-b618-56225a9fa0ff.png)
<br><br>


### sample layout resource file

```


<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="15dp">

    <TextView
        android:id="@+id/sampleName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Name: Abdul Mukit"
        android:textSize="25dp" />

    <TextView
        android:id="@+id/sampleAge"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Age: 25y"
        android:textSize="20dp" />

</LinearLayout>


```
![image](https://user-images.githubusercontent.com/56398175/181400633-5be862d8-6f2d-47bc-9176-586f6d9137c2.png)

<br><br>

