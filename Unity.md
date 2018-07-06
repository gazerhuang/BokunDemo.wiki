### 在Android的Activity中嵌入Unity
Unity导出安卓项目，导出时注意包名需与安卓一致

将以下文件复制进对应安卓目录
1. ~\libs\unity-classes.jar
2. ~\src\main\assets\bin文件夹
3. ~\src\main\jniLibs文件夹
4. ~\src\main\java\\...\UnityPlayerActivity.java

不同版本的Unity对应的jar包与so文件不同，只修改Unity内容只需替换bin中的文件。  
AS中找到unity-classes.jar，右键Add as Library  
新建UnityActivity ==继承 UnityPlayerActivity==

XML
```
<LinearLayout
    android:id="@+id/unityViewLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    app:layout_constraintBottom_toBottomOf="parent">
</LinearLayout>
```
java

```
LinearLayout ll_unity = findViewById(R.id.unityViewLayout);
View mView = mUnityPlayer.getView();
ll_unity.addView(mView);
```

## 没什么用的效果图
<div align=center><img width="300"  src="https://github.com/gazerhuang/BokunDemo/raw/master/screenshots/unity.png"/></div>