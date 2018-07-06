## 简介
移动端图表的简单使用
<div align=center><img width="300"  src="https://github.com/gazerhuang/BokunDemo/raw/master/screenshots/chart.png"/></div>

**依赖库：[HelloCharts](https://github.com/lecho/hellocharts-android)  
参考文章：[hellocharts-android-Android图表开源库的使用](https://www.jianshu.com/p/dba47464fcfc)**

## 具体实现  
xml

```
<lecho.lib.hellocharts.view.LineChartView
    android:id="@+id/chart1"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```
Activity

```
chart = findViewById(R.id.chart1);
chart.setOnValueTouchListener(new ValueTouchListener());

List<Line> lines = new ArrayList<>();
for (int i = 0; i < numberOfLines; ++i) {

    List<PointValue> values = new ArrayList<>();
    for (int j = 0; j < numberOfPoints; ++j) {
        values.add(new PointValue(j, randomNumbersTab[i][j]));
    }

    Line line = new Line(values);
    line.setColor(ChartUtils.COLORS[i]);
    lines.add(line);
}

data = new LineChartData(lines);

Axis axisX = new Axis();
Axis axisY = new Axis().setHasLines(true);

data.setAxisXBottom(axisX);
data.setAxisYLeft(axisY);

data.setBaseValue(Float.NEGATIVE_INFINITY);
chart.setLineChartData(data);
```

