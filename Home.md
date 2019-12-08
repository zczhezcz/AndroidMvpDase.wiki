# 使用service
## 修改AndroidManifest；
`添加：`
`<service`
`android:name=".service.AlertService"`
`android:enabled="true"`
`android:exported="false"`
`android:process=":white" />`

##添加自定义Service类，继承Service：
`class AlertService : Service(){`
    `override fun onStartCommand(intent: Intent, flags: Int, startId: Int): Int {}`
`}`

##启动service
` val whiteIntent = Intent(applicationContext, AlertService::class.java)`
        `startService(whiteIntent)`
##servcie保活：在onStartCommand中添加启动标题栏，保证service一直运行
`        val builder = NotificationCompat.Builder(this)`
        `builder.setSmallIcon(R.drawable.ic_stock_out)`
        `builder.setContentTitle("Foreground")`
        `builder.setContentText("I am a foreground service")`
        `builder.setContentInfo("Content Info")`
        `builder.setWhen(System.currentTimeMillis())`
        `val activityIntent = Intent(this, LoginActivity::class.java)`
        `val pendingIntent = PendingIntent.getActivity(this, 1, activityIntent, PendingIntent.FLAG_UPDATE_CURRENT)`
        `builder.setContentIntent(pendingIntent)`
        `val notification = builder.build()`
        `startForeground(FOREGROUND_ID, notification)`