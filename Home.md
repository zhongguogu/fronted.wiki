如何把static文件部署

通过nginx 
`
server {
    listen       9000;
    server_name  gsrelease.ddns.net;
    location / {
        root   /home/test/hub/hub-admin/dist;
 
    }
}
`