# Human Roaming Guide

人间漫游指南的后端 monorepo 基座。这个仓库承载两类内容：

- 可被多个 Helper 服务复用的公共 Starter、协议和 SDK
- 面向未来拆分微服务的目录骨架与架构文档

## 目录结构

```text
roming-guide/
├── apps/
│   └── flutter-app/              # Flutter 客户端占位骨架
├── services/
│   ├── core-helper/              # 编排中枢
│   ├── talk-helper/              # TalkHelper 服务接入位
│   ├── store-helper/             # 统一存储服务
│   ├── data-helper/              # 数据服务
│   ├── running-helper/           # 沙盒执行服务
│   └── monitor-helper/           # 监控服务
├── shared/
│   ├── bom/                      # Maven BOM
│   ├── common/                   # 未来公共工具与模型
│   ├── proto/                    # Agent 通信协议
│   ├── sdk/                      # 多语言 SDK 占位
│   └── starters/                 # 已迁出的 Spring Boot Starter
├── infra/                        # 本地与云基础设施配置
└── docs/                         # 架构与 API 文档
```

## 当前已经落地

- `shared/starters/roaming-guide-starter-llm`
- `shared/starters/roaming-guide-starter-tts`
- `shared/starters/roaming-guide-starter-storage`
- `shared/starters/roaming-guide-starter-otel`
- `shared/bom/roaming-guide-bom`
- `shared/proto/agent-message.schema.json`
- 各核心 Helper 的服务目录骨架与文档占位

## 给 TalkHelper 的推荐接入方式

### 1. Maven 依赖方式

先在本仓库发布公共包：

```bash
mvn clean install
```

然后在 TalkHelper 中引入 BOM：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.roamingguide</groupId>
            <artifactId>roaming-guide-bom</artifactId>
            <version>0.1.0-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

再按需引入 Starter：

```xml
<dependency>
    <groupId>com.roamingguide</groupId>
    <artifactId>roaming-guide-starter-llm</artifactId>
</dependency>
```

### 2. SDK 方式

后续可在 `shared/sdk` 下补齐 Java SDK、Flutter SDK 或 HTTP Client SDK，由各 Helper 独立暴露统一接口。
