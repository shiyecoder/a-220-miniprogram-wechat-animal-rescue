# 基于SpringBoot+微信小程序的动物救助系统的设计与实现

**项目编号** `A-220`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-220，基于SpringBoot+微信小程序的动物救助系统的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供用户、角色、活动、动物、菜单、领养等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　救助信息发布、领养申请与审核、动物档案与照片、物资捐赠、救助进展动态、评论互动。

在部署上只依赖 JDK 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　活动标题 / 活动内容 / 活动图片 / 开始时间 / 结束时间 / 活动地点 / 最大参与人数 / 状态：0-未开始 1-进行中 2-已结束。
- **展示列**　申请用户ID / 动物ID / 领养原因 / 联系电话 / 联系地址 / 状态：0-待审核 1-审核通过 2-审核不通过 / 审核备注 / 创建时间。
- **展示列**　动物名称 / 物种 / 品种 / 年龄（月） / 性别：0-公 1-母 / 体重（kg） / 毛色 / 健康描述。
- **展示列**　标题 / 图片路径 / 内容描述 / 关联活动ID / 排序号 / 状态：0-启用 1-禁用 / 创建时间。
- **展示列**　帖子ID / 评论用户ID / 评论内容 / 创建时间。
- **展示列**　发帖用户ID / 标题 / 内容 / 图片路径 / 状态：0-待审核 1-已发布 2-审核不通过 / 创建时间 / 更新时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/01.jpg)
[![演示视频 00:38](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/02.jpg)

[![演示视频 00:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/03.jpg)
[![演示视频 00:54](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/04.jpg)

[![演示视频 01:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/05.jpg)
[![演示视频 01:48](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-220/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-220」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
