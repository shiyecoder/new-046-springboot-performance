# 基于SpringBoot+Vue的演出票务实名核销与入场检票系统

**项目编号** `NEW-046`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-046，基于SpringBoot+Vue的演出票务实名核销与入场检票系统」。具体材料以回复为准。

## 项目简介

实名购票、一证一票、动态二维码检票，闸机或人工扫码 2 秒通行，支持退票改签与座位锁定，实时统计入场人数。

演出票务的黄牛问题严重，纸质票无法实名。入场时人工撕票慢，高峰期排队几百米，还容易出现一票多人进。

#### 适用角色

- **观众**　选座购票、实名绑定、出示票码入场。
- **主办方**　场次与座位、票价、退改规则、实时看板。

#### 核心功能

**选座购票**

- **座位图**　可视化选座，已售置灰。
- **实名绑定**　一证一票，不可代购多张同场。
- **动态票码**　30 秒刷新，防截图盗用。

**检票入场**

- **重复提示**　已入场显示首次时间与闸机。
- **异常处理**　身份证核验、人工放行留痕。

**票务运营**

- **场次配置**　座位图与分区票价。
- **退改规则**　开演前 2 小时可退，收 10%。
- **实时看板**　已售、已入场、上座率。

#### 业务流程与规则

**核心业务流程**

主办方创建演出场次与座位图，设置票价分区。观众选座下单，填写观演人实名信息。支付后生成动态二维码（30 秒刷新）。入场时扫码核验，一票一进，重复扫码提示。开演前 2 小时可退票，收取手续费。实时看板展示已售、已入场、剩余座位。

**关键业务规则**

同一身份证同一场次只能购买一张票。票码每 30 秒刷新，旧码 5 分钟内仍可用于检票容错。重复检票返回首次入场时间，不放行。开演前 2 小时内退票收取 10% 手续费。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **演出场次**　相关记录包括演出名、场馆、开演时间、时长分钟、待售、售票中、已开演、已结束。
- **票价分区**　相关记录包括场次、区域名、票价、排数、列数。
- **购票订单**　相关记录包括订单号、场次、座位、观演人、身份证号、金额、票码。
- **检票记录**　相关记录包括票码、检票时间、闸机号、检票员、通过、重复、无效。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用演出场次、票价分区、座位定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-046/10.jpg)

### 功能要点

- 选座购票

- 检票入场

- 票务运营

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-046」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
