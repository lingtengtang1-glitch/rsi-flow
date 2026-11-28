> 📖 **项目总说明（先看这个）**：[项目总说明](https://github.com/lingtengtang1-glitch/rsi-data-spring-boot/blob/main/OVERVIEW.md) —— 课题、四个仓库关系、运行步骤、核心成果

# 改动说明（相对上游）

无修改

## 相关仓库

| 仓库 | 地址 | 说明 |
|---|---|---|
| 后端 | https://github.com/lingtengtang1-glitch/rsi-data-spring-boot | 技能桥接、错误报告生成、任务编排 |
| 前端 | https://github.com/lingtengtang1-glitch/rsi-data-platform | 任务选择、运行触发、报告展示 |
| 画布框架 | https://github.com/lingtengtang1-glitch/rsi-data-visual | 技能链可视化组件库 |
| 流程框架 | https://github.com/lingtengtang1-glitch/rsi-flow | 流程引擎（`cc.eamon.open:flow-*`） |
---

## 环境依赖

| 依赖 | 版本 |
|---|---|
| JDK | 1.8+ |
| Maven | 3.6+ |

### 引用坐标

```xml
<dependency>
  <groupId>cc.eamon.open</groupId>
  <artifactId>flow-core</artifactId>
  <version>0.4.14</version>
</dependency>
```

本项目作为依赖被 `rsi-data-spring-boot` 使用，通常无需单独构建；
如需修改引擎源码，执行 `mvn install -DskipTests` 安装到本地仓库。
