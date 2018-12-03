## 简介
通过调用Notification来实现通知功能，可以跳转相应页面，目前还没有完善后台的推送功能，很难处理保活的问题，可能还是要使用第三方的推送。
## 具体实现
Util类

```
public class NotificationUtils {
    public static void showNotification(Context context,Class cls,String title,String text){
        final String CHANNEL_ID = "channel_id_1";
        final String CHANNEL_NAME = "channel_name_1";

        Intent intent = new Intent(context, cls);
        intent.putExtra("url","http://gazerhuang.xyz:8080/app/Notification.html");
        PendingIntent contentIntent = PendingIntent.getActivity(context, 0,  intent, PendingIntent.FLAG_CANCEL_CURRENT);

        NotificationManager mNotificationManager = (NotificationManager)
                context.getSystemService(Context.NOTIFICATION_SERVICE);

        if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.O) {
            //只在Android O之上需要渠道
            NotificationChannel notificationChannel = new NotificationChannel(CHANNEL_ID,
                    CHANNEL_NAME, NotificationManager.IMPORTANCE_HIGH);
            //如果这里用IMPORTANCE_NOENE就需要在系统的设置里面开启渠道，
            //通知才能正常弹出
            mNotificationManager.createNotificationChannel(notificationChannel);
        }
        NotificationCompat.Builder builder= new NotificationCompat.Builder(context,CHANNEL_ID);


        builder.setSmallIcon(R.mipmap.ic_launcher)
                .setContentTitle(title)
                .setContentText(text)
                .setContentIntent(contentIntent)
                .setAutoCancel(true);

        mNotificationManager.notify(1, builder.build());

    }
}
```
