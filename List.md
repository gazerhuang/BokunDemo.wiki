## 简介
在移动端应用中，少不了以列表形式显示的数据，这里选择了开源RecyclerAdapter框架BRVAH，节省大量开发时间，集成了大部分列表常用需求解决方案。
<div align=center><img width="300"  src="https://github.com/gazerhuang/BokunDemo/raw/master/screenshots/list.png"/></div>

**依赖库：[BaseRecyclerViewAdapterHelper](https://github.com/CymChad/BaseRecyclerViewAdapterHelper)  
参考文章：[BRVAH官方使用指南](https://www.jianshu.com/p/b343fcff51b0)**
## 界面设计
设计中
## 具体实现
xml

```
<android.support.v7.widget.RecyclerView
    android:id="@+id/recycler_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```
实体类

```
public class RvItem {
    private String id;
    private String name;
    ...
    
    //get set
}
```
适配器

```
public class RvAdapter extends BaseQuickAdapter<RvItem, BaseViewHolder> {

    @SuppressWarnings("unchecked")
    public RvAdapter(int layoutResId, List data) {
        super(layoutResId, data);
    }

    @Override
    protected void convert(BaseViewHolder helper, RvItem item) {
        helper.setText(R.id.tv_header, item.getHeader());
        helper.setImageResource(R.id.avatar, item.getImageResource());
        if(item.getState().equals("已完成")){
            helper.setTextColor(R.id.tv_state, Color.parseColor("#009688"));
        }
    }
}
```
Activity

```
private void initView() {
    mRecyclerView = findViewById(R.id.recycler_view);
    mRecyclerView.setLayoutManager(new LinearLayoutManager(this));
}

private void initData() {
    mDataList = new ArrayList<>();
    for (int i = 0; i < 10; i++) {
        RvItem item = new RvItem();
        item.setHeader("header");
        item.setTitle("title"+i);
        mDataList.add(item);
    }
}

private void initAdapter(){
    rvAdapter = new RvAdapter(R.layout.item_rv, mDataList);
    rvAdapter.openLoadAnimation(BaseQuickAdapter.ALPHAIN);
    rvAdapter.setOnItemClickListener(new BaseQuickAdapter.OnItemClickListener() {
        @Override
        public void onItemClick(BaseQuickAdapter adapter, View view, int position) {
            Toast.makeText(RecyclerViewActivity.this,"position:"+position,Toast.LENGTH_SHORT).show();
        }
    });

    mRecyclerView.setAdapter(rvAdapter);
}
```

