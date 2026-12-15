# 基于SpringBoot+Vue的宠物用品租赁系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向宠物主人与共享驿站运营方的宠物用品在线租赁平台，针对宠物笼具、玩具、推车等用品购置闲置率高、线下门店库存混乱、归还后卫生消杀缺乏追溯等痛点，整合驿站网点导航、用品分类检索、押金租金核算、库存流水监控与清洁再上架流程，构建“浏览下单—取货使用—归还核验—清洁消杀—再次上架”的共享租赁闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 MyBatis-Plus、JWT 与 Element Plus 实现前后台解耦与权限隔离，区分前台租户与后台管理员角色；内置租金押金自动计算、库存变动日志留痕、逾期记录管控、清洁验收再上架及 ECharts 数据看板，适合作为毕业设计、课程设计与共享经济信息系统开发参考。

## 主要功能模块

- **用户认证与个人中心**：支持用户登录注册及 JWT 令牌鉴权，用户可在个人中心修改昵称、头像与登录密码等资料
- **共享驿站分布查询**：前台展示各服务驿站网点信息与覆盖范围，方便宠物主人就近选择租赁取还物品的线下驿站
- **宠物用品分类浏览与详情**：支持按品类与所属驿站多维筛选宠物用品，查看物品图片、租金押金标准及可租库存详情
- **在线租赁下单与计费**：选定用品与租赁天数后系统自动核算租金及押金总额，提交订单生成对应租赁履约记录
- **我的订单与归还跟踪**：用户端实时查看订单状态与租赁进度，覆盖待取货、使用中、已归还及逾期提醒等履约阶段
- **管理后台数据可视化看板**：基于 ECharts 汇总展示租赁订单量、物品出租分布与营收指标，辅助管理员掌握驿站运营态势
- **驿站分类与物品档案管理**：管理员可维护共享驿站网点、用品分类体系及租赁物品基础信息，并支持图片资源上传
- **库存流水与变动监管**：实时追踪各驿站物品可租库存数量，自动记录出入库及租赁扣减日志确保账实一致
- **归还清洁消杀流程管理**：物品归还后进入待清洁流程，管理员登记清洁消毒记录后方可重新上架投入下一轮租赁
- **订单审批与逾期记录管控**：后台支持订单状态流转审核与归还确认，对超期未还订单生成逾期记录以便追缴处理

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + JWT + Validation + Lombok
- **前端**：Vue 3 + Vue Router + Pinia + Element Plus + ECharts + TypeScript + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/03-%E7%89%A9%E5%93%81%E6%B5%8F%E8%A7%88.png" alt="03-物品浏览" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/04-%E7%89%A9%E5%93%81%E8%AF%A6%E6%83%85.png" alt="04-物品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/05-%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="05-我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/06-%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="06-数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/07-%E7%89%A9%E5%93%81%E7%AE%A1%E7%90%86.png" alt="07-物品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/08-%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="08-订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petsupplies/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
