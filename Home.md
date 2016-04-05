Welcome to the ToDoList wiki!

这里例举一些初步的Idea

1. 关于Shake力度，可以参考 http://developer.android.com/guide/topics/sensors/sensors_motion.html#sensors-motion-stepcounter
   这里有详细使用各种 运动检测的Sensor的说明

2. User应该可以选择关闭或者开启闹钟提醒

3. Clock的提醒可以参考 http://developer.android.com/reference/android/app/AlarmManager.html；
   http://developer.android.com/reference/android/os/SystemClock.html
   我们可以基于Alarm Service做一个 Clock的队列，这样确保 device 休眠或者APP被停止时依然可以及时的
   通知用户某个事项

4. 每个事项分为四个优先级：重要/紧急，重要/不紧急，不重要/紧急，不重要/不紧急；User可以记录下自己完成事项的心得


# 参考资料
1. www.gugeanzhuangqi.com
2. www.google.com/design/spec/material-design/
3. Git使用基础教程 http://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes
4. Syncing a fork in Github: https://help.github.com/articles/syncing-a-fork/
