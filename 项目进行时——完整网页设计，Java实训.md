# 项目进行时——完整网页设计，Java实训

# 写在前面
## 1.个人经验总结，可能存在错误
## 2.一些解决方案来自他人博客，已注明。
# 前端
## 1.padding问题
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593446191532-c129dab4-71a7-4dea-b113-f48d64539fad.png#align=left&display=inline&height=237&margin=%5Bobject%20Object%5D&name=image.png&originHeight=400&originWidth=762&size=30305&status=done&style=none&width=452)


## 2.屏蔽eslint检查
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593521405111-6b9c7e37-fee4-4bcf-bd43-350d4416d3b4.png#align=left&display=inline&height=232&margin=%5Bobject%20Object%5D&name=image.png&originHeight=210&originWidth=402&size=10101&status=done&style=none&width=444)


## 3.p标签的font-size影响p的margin：
修正：手动设置margin为0
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593523901263-9ade3666-1157-454a-9124-5dee3fd986b8.png#align=left&display=inline&height=110&margin=%5Bobject%20Object%5D&name=image.png&originHeight=159&originWidth=437&size=7771&status=done&style=none&width=301)


## 4.element-ui的el-header等有默认属性，且优先级高；
需要内置height改变默认值
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593603017729-c8a5ccbe-dbf0-4ab4-a7ba-f860590c989e.png#align=left&display=inline&height=44&margin=%5Bobject%20Object%5D&name=image.png&originHeight=89&originWidth=609&size=10180&status=done&style=none&width=304.5)


## 5.自定义CCS样式失效，采用了浏览器自定义样式
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593613196852-96827bee-5c4f-4494-bd40-4cf127a22e36.png#align=left&display=inline&height=364&margin=%5Bobject%20Object%5D&name=image.png&originHeight=729&originWidth=1449&size=80384&status=done&style=none&width=724.5)
说明代码处有错：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593613217619-3243c763-8888-44b9-ace0-d629aab3c09a.png#align=left&display=inline&height=139&margin=%5Bobject%20Object%5D&name=image.png&originHeight=183&originWidth=386&size=9540&status=done&style=none&width=293)
注：ccs的注释格式不支持//
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593613256439-ac455188-26d1-4d9c-9179-9f63e3c765f7.png#align=left&display=inline&height=162&margin=%5Bobject%20Object%5D&name=image.png&originHeight=212&originWidth=336&size=11139&status=done&style=none&width=256)


## 6.iconfont图标引入变为小方块：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593672829271-d7d54163-ceb8-4c1a-b2a5-21f166b9a4b4.png#align=left&display=inline&height=95&margin=%5Bobject%20Object%5D&name=image.png&originHeight=91&originWidth=206&size=799&status=done&style=none&width=214)
原因：引入图标的class前要加 iconfont
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593672989486-8dabf3cd-553c-449d-8281-1624da8dcee3.png#align=left&display=inline&height=84&margin=%5Bobject%20Object%5D&name=image.png&originHeight=149&originWidth=552&size=12265&status=done&style=none&width=311)


## 7.auto设置失效
原因：auto只有在父类元素display:flex时生效，display：block时无效


## 8.页面禁止渲染，错误：TypeError: Cannot read property '_wrapper' of undefined
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593705973516-0cb63f5f-b491-4891-9392-c1db6773bde6.png#align=left&display=inline&height=185&margin=%5Bobject%20Object%5D&name=image.png&originHeight=370&originWidth=1238&size=62410&status=done&style=none&width=619)
cllick绑定方法在methods中不存在


## 9.element的el-input标签设置class=“”，但是样式无效
## label-width也有同样的问题（width自定义无效）。
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594192381414-16c8117b-71b7-419f-b40a-d7ec0614b895.png#align=left&display=inline&height=58&margin=%5Bobject%20Object%5D&name=image.png&originHeight=86&originWidth=629&size=9091&status=done&style=none&width=421)
原因：el-input的封装问题，class并未到textarea层次
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594192390725-e3266c1c-005b-4b50-8c4c-20fc6e73c6a0.png#align=left&display=inline&height=73&margin=%5Bobject%20Object%5D&name=image.png&originHeight=130&originWidth=906&size=14409&status=done&style=none&width=509)
解决：直接使用textarea，或者在el-input上直接属性定义；
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594192498159-54c9c44a-c1db-44f5-b303-d74a81ecc1d9.png#align=left&display=inline&height=39&margin=%5Bobject%20Object%5D&name=image.png&originHeight=61&originWidth=616&size=6329&status=done&style=none&width=397)


## 10.elment的form的函数resetFields()无效
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594205292238-a60ea9c2-880a-4393-b155-5a4c7dcdaff6.png#align=left&display=inline&height=79&margin=%5Bobject%20Object%5D&name=image.png&originHeight=131&originWidth=563&size=10448&status=done&style=none&width=340)![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594205306189-509e0058-e796-4d06-a1d4-5ff0a7db7604.png#align=left&display=inline&height=94&margin=%5Bobject%20Object%5D&name=image.png&originHeight=188&originWidth=523&size=7207&status=done&style=none&width=261.5)
原因：必须有prop并且不能重复
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594205434234-72bfa805-5286-4311-9afa-d5ed227ea807.png#align=left&display=inline&height=70&margin=%5Bobject%20Object%5D&name=image.png&originHeight=140&originWidth=272&size=9700&status=done&style=none&width=136)
更改掉即可，
其他可能原因：:model何ref内容必须一样
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594205496247-6ebfd80c-63cd-4190-9986-0d9fbf631904.png#align=left&display=inline&height=37&margin=%5Bobject%20Object%5D&name=image.png&originHeight=73&originWidth=772&size=13626&status=done&style=none&width=386)


## 11.elment的el-form-item的label默认为右对齐，且优先级高覆盖自定义样式。
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594205626088-9b245c8a-ecce-4568-bfec-99a8594c1537.png#align=left&display=inline&height=141&margin=%5Bobject%20Object%5D&name=image.png&originHeight=281&originWidth=529&size=11381&status=done&style=none&width=264.5)
解决：1.在自定义样式后加 !important提高优先级（个人尝试，无效果，未解决问题）
2.官方设置方式：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594206149741-263f7a4f-e54c-463d-b8b9-ba852fa6699c.png#align=left&display=inline&height=46&margin=%5Bobject%20Object%5D&name=image.png&originHeight=50&originWidth=528&size=6911&status=done&style=none&width=483)![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594206121738-34703dc9-a9b5-4151-9145-cbd750ee44e7.png#align=left&display=inline&height=53&margin=%5Bobject%20Object%5D&name=image.png&originHeight=106&originWidth=425&size=7436&status=done&style=none&width=212)


## 12.element的el-dialog的body部分默认会有padding: 30px 20px;且无法通过自定义ccs样式更改（解决更改使用的封装的默认样式问题）
#### 解决方式：通过使用/deep/ 的方式
1.通过浏览器的检查，找到封装的样式的class名：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594222265947-91b6ee6b-4f9a-43cf-afa3-73ecc9610850.png#align=left&display=inline&height=169&margin=%5Bobject%20Object%5D&name=image.png&originHeight=337&originWidth=1283&size=65968&status=done&style=none&width=641.5)
2.在局部的ccs样式中修改封装的默认样式：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594222313182-20465f71-6582-4722-9d3c-797d3d5c6d4c.png#align=left&display=inline&height=78&margin=%5Bobject%20Object%5D&name=image.png&originHeight=111&originWidth=408&size=6948&status=done&style=none&width=285)
```html
/deep/ .el-dialog__body{
  padding-right: 0;
}
```
来源：[https://www.cnblogs.com/yyh28/p/12992861.html](https://www.cnblogs.com/yyh28/p/12992861.html)
/deep/简单介绍：[https://developer.aliyun.com/article/694810](https://developer.aliyun.com/article/694810)
[https://www.jianshu.com/p/83907d4221cd](https://www.jianshu.com/p/83907d4221cd)


## 13.element的checkbox的多选框失效，选一个就都选中了
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594275166817-48dec474-df70-4cb9-b103-29704d12ab99.png#align=left&display=inline&height=60&margin=%5Bobject%20Object%5D&name=image.png&originHeight=107&originWidth=622&size=4674&status=done&style=none&width=351)
原因：el-checkbox必须设置label属性且不相同。
```html
<el-checkbox-group class="wo-form-item-in" v-model="customerInfoForm.tag">
  <el-checkbox label="latent" name="latent"><span class="row-two-tag">潜在客户</span></el-checkbox>
  <el-checkbox label="compa" name="latent"><span class="row-two-tag">上市公司</span></el-checkbox>
</el-checkbox-group>
//即使多选的内容在内部写（如上面的span），还是要使用label来区分
```


## 14.用element分页的实例：
[https://www.cnblogs.com/zhoulifeng/p/9395295.html](https://www.cnblogs.com/zhoulifeng/p/9395295.html)
[https://www.jb51.net/article/152479.htm](https://www.jb51.net/article/152479.htm)
[https://blog.csdn.net/qq_39057641/article/details/83061640](https://blog.csdn.net/qq_39057641/article/details/83061640)




## 15.element的评分el-rate的texts设置无效：(在标签的参数中变量等js方式的方式)
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594384649364-df47535e-df13-4b1a-82e9-e480688ecc35.png#align=left&display=inline&height=44&margin=%5Bobject%20Object%5D&name=image.png&originHeight=88&originWidth=878&size=12188&status=done&style=none&width=439)
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594384672688-9f7d75d8-3304-4f9b-8392-e7b17079d6f3.png#align=left&display=inline&height=49&margin=%5Bobject%20Object%5D&name=image.png&originHeight=69&originWidth=221&size=1780&status=done&style=none&width=157)
原因：对于标签的参数内为js语言或变量时,需要在参数前加:


## 16.element的form表单的label文字加空格（el-form-item的参数label的另一种写法）
```html
<el-form-item class="wo-form-item" :label-width="woFormLabelWidth" prop="others">
  <label slot="label">&nbsp;&nbsp;其他评价</label>	//通过slot参数
  <el-input type="textarea" width="314px" :rows="6" resize="none" class="ftextarea wo-form-item-in" v-model="CumstomerRateForm.others" placeholder="请输入内容"></el-input>
</el-form-item>
```
[https://www.jianshu.com/p/d8e03f8fc17c](https://www.jianshu.com/p/d8e03f8fc17c)
## 17.触发el-dialog对话框后，整个页面包括对话框都变灰了
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594394538898-68cec399-7604-4390-9ebc-2f8e250c7a3e.png#align=left&display=inline&height=515&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1030&originWidth=1920&size=221702&status=done&style=none&width=960)
原因：再某个地方设置position:fixed，一般在本文件中，怎么刷新都会这样；
如果不在本页面中刷新后会正常（最好style后加scoped）:
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594395212396-45a751ec-ae8d-4e28-9064-7b9cd2e43ccc.png#align=left&display=inline&height=110&margin=%5Bobject%20Object%5D&name=image.png&originHeight=172&originWidth=412&size=9842&status=done&style=none&width=263)


## 18.div在设置宽度后，还是被同一级别的div挤压导致宽度小于设定宽度
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594397905173-9f861c89-ac14-4863-abb3-57cbbb663eff.png#align=left&display=inline&height=76&margin=%5Bobject%20Object%5D&name=image.png&originHeight=151&originWidth=866&size=15839&status=done&style=none&width=433)
原因：暂时不明确，应该和样式的规定有关
解决方案：设置最小宽度；


![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594397969539-edd0f092-7691-4edd-802b-df2ade5eb179.png#align=left&display=inline&height=170&margin=%5Bobject%20Object%5D&name=image.png&originHeight=339&originWidth=386&size=18553&status=done&style=none&width=193)


## 19.解决el-menu刷新时不能保持状态不变的问题
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594400852296-5ed35ebe-1056-4394-948a-a5cce1c330b9.png#align=left&display=inline&height=84&margin=%5Bobject%20Object%5D&name=image.png&originHeight=157&originWidth=684&size=17016&status=done&style=none&width=366)
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594400884674-8c3a6841-8e00-4be5-9d6d-1525c87fb718.png#align=left&display=inline&height=99&margin=%5Bobject%20Object%5D&name=image.png&originHeight=198&originWidth=460&size=10192&status=done&style=none&width=230)
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594400916911-221dc1fd-e197-4974-9c74-3ab57828c357.png#align=left&display=inline&height=148&margin=%5Bobject%20Object%5D&name=image.png&originHeight=296&originWidth=640&size=25119&status=done&style=none&width=320)
（前提是index要设置为path名：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594400979866-63a414e4-2372-4fe1-acb6-03c4759a5d2f.png#align=left&display=inline&height=130&margin=%5Bobject%20Object%5D&name=image.png&originHeight=259&originWidth=813&size=28718&status=done&style=none&width=406.5)
）
[https://www.cnblogs.com/willend/p/9066962.html](https://www.cnblogs.com/willend/p/9066962.html)


## 20.解决vue this.$router.push 后页面不刷新
添加watch观察路由， 发生变化重新获取数据
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594401132750-f8de6bc2-6d3c-40a3-8cc3-7b0b38f9f155.png#align=left&display=inline&height=202&margin=%5Bobject%20Object%5D&name=image.png&originHeight=403&originWidth=801&size=30501&status=done&style=none&width=400.5)
[https://www.cnblogs.com/thinkingthigh/p/7196435.html](https://www.cnblogs.com/thinkingthigh/p/7196435.html)


## 21.vue项目更改项目名后：
# Error: Cannot find module 'array-includes'
当下载一个vue项目运行时，报错Error: Cannot find module 'array-includes'
1.删除node_modules文件夹；
2.执行npm cache clean，不行的话就执行npm cache clean --force；
3.cnpm install
4.npm run dev
[https://www.jianshu.com/p/a464a1ad5208](https://www.jianshu.com/p/a464a1ad5208)


## 22.深拷贝
```html
let tmp = JSON.stringify(this.customerInfoForm);
this.ci = JSON.parse(tmp);
```
[https://segmentfault.com/a/1190000018371840](https://segmentfault.com/a/1190000018371840)


## 23.关于VUE2.0中v-if使用数组内的条件动态判断无法生效判断


[https://blog.csdn.net/qq_31659129/article/details/99552612](https://blog.csdn.net/qq_31659129/article/details/99552612)


## 24.端口连接报错500，（后端错误）
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1594631539178-d911e11d-d180-432d-aa70-bd5c13f6ae22.png#align=left&display=inline&height=132&margin=%5Bobject%20Object%5D&name=image.png&originHeight=263&originWidth=1547&size=93640&status=done&style=none&width=773.5)
原因：后端有某个地方未对好
此处原因：.xml中使用了{commonWord.lib}等，但是对于自身entity对象的使用不用commonWord,
注意：.xml中sql语句使用的变量都是entity的对于对象内的成员

## 25.Cannot deserialize value of type `java.util.Date` from String "2020-07-14 01:15:34": expected format 'yyyy-MM-dd'T'HH:mm:ss.SSSX', parsing fails (leniency? null))


```java
 @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+8")
 
private Date sendTime;	//在Date这个变量前加上上面这句
```


[https://www.cnblogs.com/Jimc/p/13141171.html](https://www.cnblogs.com/Jimc/p/13141171.html)


# 后端
## 1.步骤
### 1）持久化
#### 1.创建实体类
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593498264912-8e371c53-481f-4b3d-a33f-147bd280f57f.png#align=left&display=inline&height=115&margin=%5Bobject%20Object%5D&name=image.png&originHeight=116&originWidth=345&size=5407&status=done&style=none&width=342)
#### 2.mapper接口（实际情况，应先建立业务层的函数，再返回做这一步）
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593498309619-9d1cff4b-b14d-41d4-aded-a218f286be52.png#align=left&display=inline&height=88&margin=%5Bobject%20Object%5D&name=image.png&originHeight=99&originWidth=344&size=5321&status=done&style=none&width=307)
标识@mapper
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499715440-606eedc2-5cc8-48e0-b956-d6a323c01b5d.png#align=left&display=inline&height=132&margin=%5Bobject%20Object%5D&name=image.png&originHeight=200&originWidth=623&size=21089&status=done&style=none&width=411)
#### 3.mapper.xml，实现数据库语句
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593498352321-0e8cb0e6-946b-42b8-be94-292841ad0a9c.png#align=left&display=inline&height=120&margin=%5Bobject%20Object%5D&name=image.png&originHeight=120&originWidth=352&size=6870&status=done&style=none&width=353)


### 2）业务层biz
#### 1.添加biz接口，业务层功能实现的函数
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499060217-57797e88-2f15-4803-afba-2156aa80dbfb.png#align=left&display=inline&height=197&margin=%5Bobject%20Object%5D&name=image.png&originHeight=261&originWidth=463&size=15064&status=done&style=none&width=349)


#### 2.添加biz下impl文件夹下：bizimpl，业务实现层
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499133676-19b088ef-0029-4cae-84e9-54588072e13d.png#align=left&display=inline&height=198&margin=%5Bobject%20Object%5D&name=image.png&originHeight=214&originWidth=344&size=10333&status=done&style=none&width=318)
内部实现函数：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499229822-e6baf0d8-30ac-4c1d-bd41-55c8ba18a231.png#align=left&display=inline&height=47&margin=%5Bobject%20Object%5D&name=image.png&originHeight=94&originWidth=656&size=13901&status=done&style=none&width=328)
表示业务层 ：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499546021-0429e76a-bbe8-4ad0-98d2-aee6140164a4.png#align=left&display=inline&height=166&margin=%5Bobject%20Object%5D&name=image.png&originHeight=248&originWidth=632&size=23881&status=done&style=none&width=424)
依赖的持久化对象：
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499417752-98fd883b-dd41-496c-853e-47e799dd2bbd.png#align=left&display=inline&height=143&margin=%5Bobject%20Object%5D&name=image.png&originHeight=201&originWidth=574&size=18753&status=done&style=none&width=407)




### 3)控制层
1.新建类
![image.png](https://cdn.nlark.com/yuque/0/2020/png/665656/1593499993209-3fdf1bc2-8edf-478c-ac88-0b11e9276f02.png#align=left&display=inline&height=112&margin=%5Bobject%20Object%5D&name=image.png&originHeight=138&originWidth=321&size=7356&status=done&style=none&width=261)


2.@Controller标识








