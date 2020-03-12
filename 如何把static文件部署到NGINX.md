### 1、新增front.conf配置文件

在/etc/nginx/conf.d/目录下，新增front.conf文件，内容如下
```
server {
    listen       9000;　　　//端口
    server_name  release.ddns.net; //可以不填写
    index index.html;//可以不填写
    location / {
        root   /home/test/hub/dist;
 
    }
}
```
### 2、将dist文件拷贝到/home/test/hub目录下
### 3、扩展下 location root和alias的区别
```
/etc/nginx/conf.d$ cat hhu.conf 
server {
        listen 9100;
        index index.html;
        location / {
                root /home/panda/;
        }

	location /hhu {
	     alias /home/panda/project/;
        }
	
       location /pdf {
      	     alias /apache/researchjson;   ==之前网上有人说该目录后面一定需要加/，但是测试发现，不加/ 也能匹配到
      }
}
```
/pdf 
http://10.21.1.1:9100/pdf/em/abc/201901/11.pdf => /apache/researchjson/em/abc/201901/11.pdf
/hhu
http://10.21.1.1:9100/hhu/pdflux/logs/debug.log => /home/panda/project/pdflux/logs/debug.log 

4、参考网上一个例子
```
[root@web01 vhosts]# cat www.kevin.com.conf
server {
      listen      80;
      server_name www.kevin.com;
     
      access_log  /data/nginx/logs/www.kevin.com-access.log main;
      error_log  /data/nginx/logs/www.kevin.com-error.log;
     
 location / {
      root /data/web/kevin;
      index index.php index.html index.htm;
      }
 
  location /document/ {
      alias /data/web/document/;
}
  }
[root@web01 vhosts]# ll /data/web/
total 4
drwxrwxr-x 2 app app   33 Nov 22 10:22 document
drwxrwxr-x 4 app app  173 Sep 23 15:00 kevin
 
如上配置后,则:
访问http://www.kevin.com/admin   就会找到/data/web/kevin/admin目录
访问http://www.kevin.com/document  就会找到/data/web/document 目录 (里面是一些静态资源)
```
```
一般情况下，在nginx配置中的良好习惯是：
1）在location /中配置root目录；
2）在location /path中配置alias虚拟目录。
```