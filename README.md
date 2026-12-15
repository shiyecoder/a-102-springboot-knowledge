# 基于SpringBoot+Vue的多囊卵巢综合征知识服务平台设计与实现

**项目编号** `A-102`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-102，基于SpringBoot+Vue的多囊卵巢综合征知识服务平台设计与实现」。具体材料以回复为准。

## 项目简介

基于Spring Boot + Vue3的多囊卵巢综合征(PCOS)健康知识服务平台，面向PCOS患者、医护人员和管理员三类用户，提供健康知识服务、健康论坛、健康数据监测和智能问诊等核心功能。

为管理员提供知识、仪表盘、记录、用户、帖子、回复等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　平台全局管理，包括用户管理、内容审核、数据统计。
- **医护人员(doctor)**　知识库编辑、问诊回复、患者数据查看。
- **患者(patient)**　知识浏览、论坛互动、健康监测、在线问诊。

#### 核心功能

**用户管理模块**

- 用户注册（患者/医护人员，医护需资质审核）。
- 个人信息管理（头像上传、基本信息修改）。
- **用户列表管理（管理员**　分页查询、启用/禁用、角色审核）。

**健康知识服务模块**

- **知识分类管理（三级分类**　疾病概述/治疗方案/生活方式指导）。
- 知识文章管理（CRUD、富文本编辑、图片上传、分页列表）。
- 知识文章浏览（前台分类展示、搜索、详情查看）。

**健康论坛模块**

论坛版块管理（体重管理、药物治疗、饮食调理、心理健康、备孕指导等）。帖子发布（图文帖子、图片上传）。帖子列表（分页、按版块筛选、按热度/时间排序）。帖子审核（管理员处理违规内容）。

**健康数据监测模块**

健康指标录入（体重、血糖、月经周期、激素水平等）。数据趋势图表（折线图展示历史数据）。

在线问诊（患者发起、支持图文）。

**系统管理模块（后台首页仪表盘）**

用户统计图表（注册趋势、角色分布）。文章统计图表（分类分布、发布趋势）。论坛统计图表（帖子活跃度、版块热度）。健康数据统计图表（监测频次分布）。

图片上传组件（头像、文章图片、帖子图片、问诊图片）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　帖子标题 / 帖子内容 / 图片路径(逗号分隔) / 版块ID / 发帖用户ID / 浏览次数 / 回复次数 / 状态: 0待审核 1正常 2违规。

- **展示列**　用户ID / 记录日期 / 体重(kg) / 血糖(mmol/L) / 收缩压(mmHg) / 舒张压(mmHg) / 月经状态: 0未来 1经期中 2已结束 / 月经备注。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

- **文件存储**　本地文件系统（D盘根目录）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/01.jpg)
[![演示视频 00:34](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/02.jpg)

[![演示视频 01:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/03.jpg)
[![演示视频 01:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/04.jpg)

[![演示视频 01:27](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/05.jpg)
[![演示视频 01:41](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/06.jpg)

[![演示视频 01:54](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/07.jpg)
[![演示视频 02:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/08.jpg)

[![演示视频 02:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/09.jpg)
[![演示视频 02:34](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-102/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-102」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
