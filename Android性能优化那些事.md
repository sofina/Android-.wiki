Android设备的的内存和CPU资源是有限的，如果过多地使用内存，并且不及时释放，那么将导致内存溢出，也就是OOM。而如果过多地使用CPU资源，特别是在UI线程中，做耗时操作，那么将直接导致程序无法响应，即ANR。
## Android性能优化方法
### 布局优化
1，减少布局的层级

减少布局的层级能够提高应用性能，这个道理是浅显易懂地。
>`View`的三大流程主要是`Measure`、`Layout`和`Draw`，也就是测量，布局和绘制过程。

那么多使用一层`ViewGroup`，就要增加额外的`Measure`、`Layout`和`Draw`的开销。每个`ViewGroup` 的`Measure` 方法，除了要完成自己的测量过程外，还需要在`onMeasure`方法中遍历所有子元素，完成子元素的测量。如果这些子元素也是`ViewGroup`，那么又是一次巨大的遍历测量开销。同理，`Layout`过程也是一样。`Draw` 过程比较简单，`ViewGroup` 通过调用`dispatchDraw`方法遍历所有子元素，完成子元素的绘制，但是一般情况下，我们不需要对`ViewGroup`进行绘制，此时可以在调用`setWillNotDraw()`方法，标记这个`ViewGroup`不需要绘制自己。源码如下：

```java
    /**
     * If this view doesn't do any drawing on its own, set this flag to
     * allow further optimizations. By default, this flag is not set on
     * View, but could be set on some View subclasses such as ViewGroup.
     *
     * Typically, if you override {@link #onDraw(android.graphics.Canvas)}
     * you should clear this flag.
     *
     * @param willNotDraw whether or not this View draw on its own
     */
    public void setWillNotDraw(boolean willNotDraw) {
        setFlags(willNotDraw ? WILL_NOT_DRAW : 0, DRAW_MASK);
    }
```


从上述论述中，我们可以得出结论，在日常开发过程中，应尽可能减少布局的层级嵌套。

那么如何减少布局的层级嵌套呢？其中一种方式是采用`<include>`、`<merge>`标签和`ViewStub`。

* `<include>`标签

`<include>标签可以将一个指定布局添加到当前的布局中去。
```java
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:context="com.example.sofina.vectordrawable.MainActivity"
    tools:showIn="@layout/activity_main">
    
    <include layout="@layout/title_bar"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!" />

    <ImageView
        android:layout_width="100dp"
        android:layout_height="100dp"
        android:scaleType="fitXY"
        android:id="@+id/check_animation"/>
</RelativeLayout>
```
上述布局文件将`@layout/title_bar`布局添加进来，`<include>`标签内除了id以外，只支持以 `android`：`layout_` 开头的属性， 例如`android`:`layout_width`、 `android`:`layout_height`。如果在`<include>`标签内设置了id，在引用的layout内部也设置了id， 那么最终以`<include>`指定的id为准。

* `<merge>`标签

上述布局文件中的`@layout/title_bar`代码如下：
```java
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="80dp"
    android:background="@color/colorPrimary"
    android:gravity="center">

    <TextView
        android:id="@+id/image1"
        android:gravity="center"
        android:text="Title Bar"
        android:layout_width="200dp"
        android:layout_height="200dp"/>

    <TextView
        android:id="@+id/image2"
        android:gravity="center"
        android:text="button"
        android:layout_toEndOf="@+id/image1"
        android:layout_width="200dp"
        android:layout_height="200dp"/>

</RelativeLayout>

```

`title_bar` 布局文件中指定了最外层的`ViewGroup`是`RelativeLayout`，它以`include` 的形式被包含在了另外一个根布局是`RelativeLayout` 的布局中，这里无形中就增加了一层布局嵌套，但是最终呈现的视觉效果是一样的。因此应将`title_bar`的根布局改为`<merge>`标签。

### 绘制优化
绘制是指一个`view`在onDraw() 方法中，在自己的画布（canvas）上绘制内容。onDraw()方法的内部实现应注意以下两点：

* 不要做大量耗时操作
  
  Google官方给出的性能优化典范中，绘制的帧率最好保持在60fps，这就要求每次绘制不要超过16ms(1000 / 60)；因此，在onDraw()方法中不能做耗时操作，通过打开 [开发者选项]--> [GPU呈现模式分析] 可以查看16ms 的阈值线(绿色的水平线)，如果如果绘制超过16ms，则蓝色线条会超过绿色的水平线，也就是我们所谓的掉帧，此时界面出现卡顿现象。因此在执行绘制时，应尽量保持蓝色线条在16ms以下，但是要追求丝滑的感觉，最好让红色，蓝色，橙色的线条都在16ms以下。

* 不要创建新对象

  onDraw() 会被频繁调用，因此如果在次方法中创建新对象，会导致在短时间内产生大量临时对象，造成频繁GC，降低执行效率。如果在onDraw()方法中创建新对象，Android Studio则会提示warning。

* 减少过度绘制

  [过度绘制](http://www.cnblogs.com/liuling/p/2015-10-08-2.html)