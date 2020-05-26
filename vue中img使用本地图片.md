1、引入图片
```
import userAvatar from '@/assets/avatar/user1.png'
```
2、data 返回
``` 
data(){
    return {
      avatar:userAvatar
    }
  },
```
3、使用
```
  <img :src="avatar+'?imageView2/1/w/80/h/80'" class="user-avatar">
```
参考 https://blog.csdn.net/qq_40557812/article/details/84775111

##方法二
直接在data() 里使用require方法
```
data(){
    return {
      avatar:userAvatar
      avatar1:require('@/assets/avatar/user1.png')
    }
  },

        DeviceVO byDeviceId = deviceService.findByDeviceId(project.getDeviceId());
        String uuid = byDeviceId.getUuid();
        String projectName = project.getProjectName();
        String auditFilePath = MessageFormat.format(AUDIT_HTML, uuid, projectName);
        logger.info("get audit file from path {}. for project id {}",auditFilePath,projectId);
        File indexHtml = new File(auditFilePath);
        if (indexHtml.exists()) {
```