# 毕业论文选题与过程管理系统

**项目编号** `054`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 054，毕业论文选题与过程管理系统」。具体材料以回复为准。

## 项目简介

课题申报与志愿表靠群文件传递，版本混乱，双选结果无法自动核对。

任务书、周志、中期检查表分散保存，学院统计进度要挨个找教师收集。

答辩分组手工编排，教师回避关系与场地时段冲突经常在答辩当天才发现。

#### 适用角色

- **院系教学秘书**　审核课题、组织调剂、登记查重、编排答辩、导出过程统计。
- **系统管理员**　管理用户、角色、菜单、字典、参数和操作日志。
- 角色权限按“菜单权限 + 按钮权限 + 数据范围”三层控制：普通用户在门户只看到与本人相关的数据。
- 业务人员按本人或本部门范围查看，管理员按授权组织范围查看。前端隐藏按钮不等于授权，所有写接口必须后端复核。

#### 核心功能

**课题申报与审核**

教师填写课题名称、研究方向、来源、类型、可带人数、难度和不少于50字的简介，保存后可预览学生端展示效果。教学秘书按方向符合度、工作量、可行性三项审核，通过后课题进入选题广场，退回须选择原因并填写说明。

双选截止后教学秘书执行自动调剂，按志愿顺序和匹配度依次分配，志愿全空的学生进入待人工分配池。

下达前校验计划结束日期早于答辩开始日期、主要任务不少于200字，不满足时定位到对应字段。

答辩记录页录入陈述时长、提问记录、答辩成绩和论文成绩，综合成绩按答辩50%、论文50%计算并保留一位小数。

业务字典（状态、类型、级别）写入 sys_dict_type 与 sys_dict_data，页面下拉统一从字典接口取。

**统计看板**

- **看板规则**　默认展示最近 30 天，可切换本月、本季度、本年和自定义日期。筛选条件刷新后保持。
- 图表点击后跳转到带对应筛选条件的列表，统计总数必须与明细总数一致。首页按 1440×900 一屏设计，不出现横向滚动。

深靛蓝主色，流程以时间轴呈现，表格密度适中，重点状态用金色标签强调，不使用插画和渐变背景。

状态不能只靠颜色表达，必须同时显示中文标签或图标。图表颜色从主色、辅助色、强调色和中性灰派生，同一含义跨页面保持一致。

**关键页面**

- **选题广场**　顶部按研究方向、教师、难度筛选，卡片展示课题名、可带人数与已选人数，右侧固定填报志愿抽屉。
- **周志批阅页**　左侧学生周次时间轴，中间周志正文与附件，右侧评分、评语和退回按钮，提交后自动跳转下一份。

#### 业务流程与规则

**业务流程与状态机**

- **主流程**　待审核→可选题→已被选→指导中→待答辩→已归档。
- 状态流转统一由后端 transition 服务校验：先判断当前状态是否允许目标状态，再校验操作人、数据范围和必填原因。
- 最后在同一事务内更新业务表、写状态流水和站内消息。禁止前端直接提交 status 字段绕过流转。

#### 系统设计

**技术选型与运行环境**

- **数据库**　MySQL 8.0，库名 new_054，字符集 utf8mb4，排序规则 utf8mb4_general_ci。
- **文件存储**　本地磁盘 uploads/ 目录，按业务类型分目录，数据库只存相对路径。
- **构建**　Maven 3.9 构建后端，npm 构建前端。JDK 必须为 17。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/054/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 054」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
