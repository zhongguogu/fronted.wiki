用户列表页面，通过隐藏dialog实现新增用户，或者编辑用户，因为form表单添加了一些校验，所以新增完成一个用户后，再次新增，输入框都是空值，所以会提示错误信息，界面很不友好


```
<div v-if="dialogFormVisible">
        <el-dialog id="new-user-dialog" :title="textMap[dialogStatus]" :visible.sync="dialogFormVisible"  customClass="customWidth" >
            <el-card >
             <el-form  :model="tempUser" :rules="userRules"  label-position="left" label-width="80px"   >
                <el-form-item label="用户名" required :disabled="dialogStatus=='create'" prop="userName">
                    <el-input  ref="userName" type="text" v-model="tempUser.userName" name="userName">
                    </el-input>
                </el-form-item>
                <!-- <el-form-item label="昵称" require>
                    <el-input type="text" v-model="tempUser.nickName">
                    </el-input>
                </el-form-item> -->

                <el-form-item label="密码" v-if="dialogStatus=='create'" required prop="password">
                    <el-input type="password" v-model="tempUser.password" name="password">
                    </el-input>
                </el-form-item>
                <el-form-item label="新密码" prop="password" v-else>
                    <el-input type="password" v-model="tempUser.password" placeholder="不填则表示不修改">
                    </el-input>
                </el-form-item>
                <el-form-item label="确认密码" v-if="dialogStatus=='create'" required prop="confirmPassword">
                    <el-input type="password" v-model="tempUser.confirmPassword">
                    </el-input>
                </el-form-item>

                <el-form-item label="角色" required>
                    <el-select v-model="tempUser.roleId" placeholder="请选择">
                        <el-option v-for="item in roles" :key="item.roleId" :label="item.roleName" :value="item.roleId">
                        </el-option>
                    </el-select>
                </el-form-item>

                <el-form-item label="邮箱" required prop="mail">
                    <el-input type="text" v-model="tempUser.mail">
                    </el-input>
                </el-form-item>
                <el-form-item label="电话" required prop="phone">
                    <el-input type="text" v-model="tempUser.phone">
                    </el-input>
                </el-form-item>
                <el-form-item label="办公单位" required prop="office">
                    <el-input type="text" v-model="tempUser.office">
                    </el-input>
                </el-form-item>
                <el-form-item label="所属班组" required>
                    <el-select v-model="tempUser.teamId" placeholder="请选择">
                        <el-option v-for="item in teams" :key="item.id" :label="item.name" :value="item.id">
                        </el-option>
                    </el-select>
                </el-form-item>
                <el-form-item label="类型" required>
                    <el-checkbox-group v-model="tempUser.typeArray">
                        <el-checkbox label="监护人员"></el-checkbox>
                        <el-checkbox label="厂家人员"></el-checkbox>
                        <el-checkbox label="工作人员"></el-checkbox>
                    </el-checkbox-group>
                </el-form-item>
            </el-form>
            </el-card>

            <div slot="footer" class="dialog-footer">
                <!-- <section style="margin-top:10px;  "  > -->
                <el-button @click="dialogFormVisible = false" type="primary" >取 消</el-button>
                <el-button v-if="dialogStatus=='create'" type="success" @click="createUser">创 建</el-button>
                <el-button type="success" v-else @click="updateUser">修 改</el-button>
            </div>
                <!-- </section>  -->
        </el-dialog>
```


在el-dialog 外围添加一个div，就能完美解决该问题

在Vue开发中，有时需要我在同一个列表中，多次加载同一个组件，但问题来了。
该组件只在页面加载中，加载一次，后面不会再加载了，如el-dialog,解决办法如下，在el-dialog外再加一层div.
示例代码如下：

   <div v-if="dialogFormVisibleAdd">
        <el-dialog :title="dialogAddOrEdit" 　
:visible="dialogFormVisibleAdd"   :modal="dialogFormVisibleAdd"  
 :before-close="openAddDialogClose">
 
     ..
 
        </el-dialog>
        </div>
div中以v-if来控制组件el-dialog的出现与否,每次弹出el-dialog，都会执行mounted,而不加div,只会执行一次。
参考文档https://blog.csdn.net/weixin_34067102/article/details/89564799