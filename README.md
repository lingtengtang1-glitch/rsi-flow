# 改动说明（相对上游）

本文件说明：本仓库相对**从上游（xiong）拉取时的原始状态**，做了哪些添加与修改。

---

## 一、上游基线

| 项 | 值 |
|---|---|
| 上游仓库 | `https://github.com/ymxiong/rsi-flow` |
| 基线提交 | `93cc223`（作者 zhuyuhan2333，`v0.4.14`） |
| 上游分支 | `origin/dev_rsi` |
| 当前分支 | `dev_rsi` |
| 当前 HEAD | `93cc223`（**与上游一致**） |

---

## 二、改动规模

```
跟踪文件改动：0 个
未提交改动：0 个
```

**本仓库没有任何改动。**

---

## 三、为什么没改

`rsi-flow` 是流程引擎核心库（`cc.eamon.open:flow-*`，版本 `0.4.14`），本研究是**使用**它，不是修改它：

- 通过 Maven 依赖引入（`cc.eamon.open:flow-core`、`flow-spring` 等）
- 使用它的 `@FlowComponent` + `@Flow` 注解机制把 Java 方法注册成流程节点
- 使用 `FlowEngine.instance().run(flowId).retrieve("result")` 执行流程

所有扩展都写在 `rsi-skill-spring-boot` 里，**没有改动引擎本身**。

---

## 四、版本信息（供追溯）

```
groupId:    cc.eamon.open
artifact:   flow-core / flow-spring / flow-remote ...
version:    0.4.14
```

---

## 五、注意事项

1. **升级需谨慎**：`rsi-skill-spring-boot` 的流程 JSON 格式（`id` 带域名、节点 `reference` 裸名）与 0.4.14 的行为强绑定，升级前需要回归验证。
2. 本仓库无需构建即可被引用（作为 Maven 依赖使用），除非需要调试引擎源码。

---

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