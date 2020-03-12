背景：前端访问后端地址，去客户部署时，需要提前知道客户环境中后端端口地址，然后再打包，这样一旦后端服务地址变动，就得需要重新打包
是否可以像java config配置文件一样，支持后端服务地址等信息可配置。

## 1、在public目录新建serverConfig.json文件
src目录就是开发目录，代码都是在此目录下开发；public目录就是存放那些不需要打包的文件，我们的那个公共路径的文件就是放在这个目录下。

{
	"baseURL":"http://10.24.21.85:9202"
}
## 2、修改main.js文件
```
import axios from 'axios'

function getServerConfig () {
  return new Promise ((resolve, reject) => {
    axios.get('./serverConfig.json').then((result) => {
      console.log(result)  // 看打印出来的结果
      let config = result.data;
      for (let key in config) {
        Vue.prototype[key] = config[key];
      }
      console.log(Vue.prototype.baseURL)  // 验证是否已经把属性挂在了Vue上
      resolve();
    }).catch((error) => {
      console.log(error);
      reject()
    })
  })
}

async function init() {
  await getServerConfig();
  new Vue({
    router,
    store,
    render: h => h(App),
  }).$mount('#app')
}

init()
```
## 3、修改http.js
```
import Vue from "vue";
const get = (url, data, config) => {
  let axiosConf = {
    method: "get",
    params: data,
    url: Vue.prototype.baseURL + url   //``` 这里引用main.js 里重新获取的baseURLVue.prototype.baseURL    ```
  };
  if (config && typeof config === "object") {
    axiosConf = {
      ...axiosConf,
      ...config
    };
  }
  return Axios(axiosConf);
};
```
```
参考文档 https://www.jianshu.com/p/ed6ea9a4aeda
```