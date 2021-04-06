

```
create table servicer(
    sid                int          auto_increment primary key  comment '客服人员ID'
    group_id           int          not null                    comment '客服组'
    phone              char(11)     not null                    comment '手机号码(账号)'
    password           varchar(50)  not null                    comment '密码'
    online_state       boolean      default 0                   comment '在线状态'
    work_state         boolean      default 0                   comment '工作状态'
    avatar             varchar(50)                              comment '头像'    //存储url
    email              varchar(50)                              comment '邮箱'
    nick_name          varchar(50)  default Servicer            comment '客服昵称'
    real_name          varchar(50)                              comment '真实姓名'
    role               varchar(50)                              comment '角色（管理员，在线客服，工单客服，客服主管）'    
    online_time_total  varchar(50)                              comment '在线总时间'
    online_time_begin  date                                     comment '在线开始时间'
    online_time_end    date                                     comment '在线结束时间'
    dialog_cnt         int          default 0                   comment '会话数量'
    create_time        date                                     comment '创建时间'
    update_time        date                                     comment '更新时间'
) comment '客服人员'
//老师的客服表中，还有一个服务上限字段，目前不清楚概念

create table customer(
    cid                int          auto_increment primary key  comment '客户ID'
    nick_name          varchar(50)  default Customer            comment '客户昵称'    //某某地区用户
    real_name          varchar(50)                              comment '真实姓名'
    phone              char(11)                                 comment '手机号码'
    email              varchar(50)                              comment '邮箱'
    company            varchar(50)                              comment '公司'
    address            varchar(50)                              comment '地址'
    level              int                                      comment '用户级别'   ;('普通客户','VIP客户','潜在客户')
    channel                                                     comment '??'    //渠道（'客服录入','网页介入'）
    remark             varchar(100)                             comment '备注'
    tags               varchar(20)                              comment '标签'    //（'潜在用户','上市公司'）复选
    create_time        date					comment '创建时间'
    last_login_time    date                                     comment '上次登陆时间'
) comment '客户'

create table visitor(
    vid                int          auto_increment primary key  comment '访客ID'   
    ip                 varchar(20)                              comment '访客IP'
    visitor_name       varchar(50)                              comment '访客昵称'    ////某某地区用户，是否需要与客户表中的昵称采用同一命名
    state;             boolean      default 0                   comment '访客状态' ;('在线' '离线')
    terminal           varchar(20)                              comment '访客终端'    //（'App','小程序','网页'）
    browser            varchar(20)                              comment '访客浏览器'    //若使用非web终端，改字段为NULL?
    screen_size        varchar(20)                              comment '屏幕尺寸'
    device             varchar(20)                              comment '访客设备'    //（'Mac','Windows','手机'）
    visit_duration     varchar(20)                              comment '访问时长'
    sid                int          not null                    comment '访客对应的客服人员'     //访客与客服一对一的关系，同一访客多次访问时，访客ID不同？ 
    create_time        date					comment '创建时间'    //与会话开始时间一致        
) comment '访客'

create table work_order(
    oid                int          auto_increment primary key  comment '工单ID'
    type               int          default 1                   comment '工单类型'    //（'分类1','分类2','分类3'）
    description        varchar(100) not null                    comment '工单描述'
    attachement        varchar(20)                              comment '附件'
    ccopy_person       varchar(20)  not null                    comment '抄件人'
    priority           int          not null                    comment '优先级'
    state              int          not null                    comment '工单状态'    //（'未分配','待处理','处理中','已解决','已关闭'）
    channel            int          not null                    comment '工单渠道'  ;('即时聊天', '手工录入', '客户管理')
    sid                int          not null                    comment '客服ID'    //未分配时，为NULL，接单的客服，是否为创建工单的客服？
    cid                int          not null                    comment '客户ID'
    service_group_id   int          not null                    comment '受理客服组ID'    //未分配时，为NULL
    create_time        date					comment '创建时间'
    latest_time        date					comment '更新时间'
) comment '工单'

create table work_order_reply(
    reply_id           int          auto_increment primary key  comment '回复ID'
    order_id           int          not null                    comment '工单ID'
    content            varchar(50)  not null                    comment '回复内容'
    reply_time         date         not null                    comment '回复时间'
    cid                int          not null                    comment '客服人员ID'
) comment '工单回复'


//会话分为访客会话和客户会话
//对于客户需要记录会话内容，体现在客户详情中的历史会话中，访客则不需
//与访客建立的临时会话，在会话结束后，应该就已经关闭
//猜想：与访客的临时会话是否不需要建表存储？好像临时会话的内容被使用到
//下面建立与客户的会话表
create table dialog(
    dialog_id          int          auto_increment primary key  comment '会话ID'
    sid                int          not null                    comment '客服人员ID'
    cid                int          not null                    comment '客户ID'
    visitor_ip         varchar(20)  not null                    comment '客户IP'
    create_time        date         not null                    comment '创建时间'
    finish_time        date         not null                    comment '结束时间'
    channel            varchar(20)  not null                    comment '渠道（'手动录入','即时聊天','客户管理'）//仅为客户会话的话，该字段是否还需要
    evaluation_time    date         not null                    comment '评价时间'
    evaluation         varchar(20)  not null                    comment '评价（'好评','中评','差评'）
    evaluation_detail  varchar(50)  not null                    comment '评价内容'
    first_resp_time    date         not null                    comment '首次回复时间'
    customer_msg_cnt   int          not null                    comment '客户消息数'
    servicer_msg_cnt   int          not null                    comment '客服消息数'
) comment '会话'
//平均响应时间的合理计算？

create talbe dialog_msg(
    dialog_msg_id      int          auto_increment primary key  comment '会话消息ID'
    dialog_id          int          not null                    comment '会话ID'
    content            varchar(20)  not null                    comment '消息内容'
    send_time          date         not null                    comment '发送消息时间'
    sender_id          int          not null                    comment '发送者ID'
    receiver_id        int          not null                    comment '接收者ID'
)comment '会话消息'

create table tag(
    tag_id             int          auto_increment primary key  comment'标签ID'
    tag_name           varchar(20)  not null                    comment'标签名称'
    description        varchar(100)                             comment'标签描述'
    type               int                                      comment'标签类型'
    creator_id         int                                      comment'创建者ID'
    create_time        date					comment '创建时间'
) comment '标签'

create table greeting(
    gid                int          auto_increment primary key  comment '常用语ID'
    content            varchar(50)  not null                    comment '常用语内容'
    library            int          not null                    comment '常用语库'
    category           varchar(20)  not null                    comment '常用语分类'
    creator_id         int          not null                    comment '常用语创建人'
    create_time        date					comment '创建时间'
) comment '日常用语'

create table blacklist(
    blist_id           int          auto_increment primary key  comment '黑名单ID'
    time               date         not null                    comment '拉黑时间'
    cid                int          not null                    comment '被拉黑客户ID'
    sid                int          not null                    comment '操作客服人员ID'
    reason             varchar(100) not null                    comment '拉黑原因'
    create_time        date					comment '创建时间'
) comment '黑名单'

create table notice(
    notice_id          int          auto_increment primary key  comment '通知ID'
    title              varchar(20)  not null                    comment '通知标题'
    content            varchar(50)  not null                    comment '通知内容'
    creator_id         int          not null                    comment '创建者ID'
    create_time        date					comment '创建时间'
) comment '通知'

create table work_order_log(
    order_log_id       int          auto_increment primary key  comment '日志ID'
    cid                int          not null                    comment '客服人员ID'
    work_order_id      int          not null                    comment '日志对应的工单ID'
    content            varchar(50)  not null                    comment '日志内容'
) comment '工单日志'

create table sys_msg(

) comment '系统信息'

create table enterprise(

) comment '企业信息'
```

![输入图片说明](https://images.gitee.com/uploads/images/2020/0622/231932_49790bf6_6578566.png "屏幕截图.png")

**老师此处设计有问题, 明日再改**


![输入图片说明](https://images.gitee.com/uploads/images/2020/0623/221355_946ad9b7_7726596.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2020/0623/221423_b6e791da_7726596.png "屏幕截图.png")

拉黑记录应该包含黑名单，黑名单应该为还未解禁的拉黑客户，拉黑名单应该包含解禁的与未解禁的

猜想：将黑名单表看作拉黑记录表，表中添加一个 “拉黑是否仍有效” 字段

