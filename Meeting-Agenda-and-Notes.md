## Community Meeting Minutes

### 2026/12/31

Topic:

TBD

Speaker:

TBD

Attendees:

TBD

Minutes:

TBD

Video Records:

- [2026-12-31-topic](https://github.com/fluid-cloudnative/community/wiki/Meeting-Schedule)

### 2026/12/16

Topic:

Fluid-Sinapis: Improving Agent Decision-Making and Execution Through Execution Feedback and State Checks

Speaker:

@徐恺睿

Attendees:

- @顾荣
- @车漾
- @徐恺睿
- @高梓博
- @张建峰
- @姜泽轩
- @谭嘉成
- @王盼盼
- @李晋明
- @窦翊恒
- @基国鼎
- @徐博涛

Minutes:

This session presents two improvements to Fluid-Sinapis intelligent cache management: Agent Events and executor state checks. Building on the previous session about retrieving past operational cases, it shows how an agent can use the previous round's execution results to inform its next decision. Agent Events record actions and their results step by step, while the executor rechecks cluster state before acting to ensure that the plan's conditions still hold.

Two experiments demonstrate these improvements: one replays a cache-prewarming timeout to show how the agent incorporates prior actions into its next decision; the other changes replica state after plan review to show how the executor detects and blocks a scale-in operation that is no longer valid.

Video Records:

- [2026-12-16-topic](https://youtu.be/ohK6S3JC_mg)

### 2026/11/26

Topic:

Fluid-Sinapis: Enriching Agent Decision Context with On-Demand Retrieval of Past Operational Cases

Speaker:

@徐恺睿

Attendees:

- @顾荣
- @车漾
- @徐恺睿
- @高梓博
- @吴江鹏
- @窦翊恒
- @苗西南
- @基国鼎
- @杨金鑫
- @陈鹏奇
- @周盛文
- @王博
- @杨烁
- @宋盛叶

Minutes:

This session covers how Fluid-Sinapis uses past operational cases to inform agent decisions. Maintainers document observed symptoms, troubleshooting steps, actions taken, and verification results. The agent initially receives only a brief case index. When it encounters a similar situation, it retrieves the relevant case details and considers them alongside current observations and policy rules.

A comparison illustrates how case retrieval can change a decision: stale metrics appeared to satisfy the policy conditions, but after consulting a relevant case, the agent rechecked the data source and deferred action because the available evidence was insufficient.

Video Records:

- [2026-11-26-topic](https://youtu.be/YG698gUJfsQ)

### 2026/11/04

Topic:

Fluid-Sinapis: Component Design of an LLM Agent–Based Intelligent Cloud-Native Cache Management System

Speaker:

- @刘建东
- @陈鹏奇

Attendees:

- @顾荣
- @车漾
- @刘建东
- @陈鹏奇
- @王盼盼
- @杨金鑫
- @李晋明
- @周盛文
- @徐恺睿
- @王博
- @闵甜
- @姜泽轩
- @窦翊恒
- @基国鼎
- @杨烁
- @江桃健
- @王佳国

Minutes:

This session of the Fluid biweekly meeting will present the open-source design of the Fluid-Sinapis intelligent caching component, sharing how we moved from the prototype system demonstrated last time to building a component project with a clear architecture that is easy to deploy and convenient for iterative development. Last time we introduced Fluid's application in cloud MaaS scenarios and demonstrated automatic model file preloading and autoscaling. This time we will go further and cover the project design, workflows, and usage methods abstracted from these capabilities.

Video Records:

- [2026-11-04-topic](https://youtu.be/oZj7SecMLOg)

### 2026/10/23

Topic:

Fluid-Sinapis: LLM Agent-Based Elastic Cache Management for Fluid

Speaker:

- @刘建东
- @陈鹏奇

Attendees:

- @顾荣
- @车漾
- @刘建东
- @陈鹏奇
- @徐之浩
- @张潇
- @杨金鑫
- @高梓博
- @姜泽轩
- @王盼盼
- @杨烁
- @江桃健
- @周宇欣
- @李晋明
- @苗西南
- @窦翊恒
- @徐恺睿
- @王博
- @闵甜

Minutes:

The 95th Fluid Bi-Weekly Meeting introduced Fluid-Sinapis, an elastic cache management system built on an LLM agent framework, presented by the Sinapis team and Fluid open-source community developers. The session addressed the challenges of metric integration and observability, limited intelligent cache decision-making, and the lack of flexibility in manual Fluid operations under large-scale, multi-tenant workloads with significant traffic fluctuations.

The system uses pluggable plugins to collect Fluid metrics, Kubernetes cluster metrics, and external business metrics, storing them in a standard Prometheus format to provide a unified data foundation for LLM and Agent decisions. At its core, an Agent Loop periodically reads monitoring metrics, and Sinapis selects an appropriate LLM to analyze the current cache state. The agent loads built-in or user-defined policy Skills as needed and generates a structured cache optimization execution plan. Sinapis then performs a second LLM selection to validate the plan for reasonableness and feasibility before invoking execution Skills to apply changes to Fluid resources.

The sharing covered the system's autonomous sensing and planning capabilities, with the goal of dynamically matching cache resources to business traffic through automatic scale-out during peaks and scale-in during quiet periods without manual intervention. The demo portion covered automatic file caching and cache scale-out, alongside discussion of Fluid, cloud-native MaaS platforms, and AI for System open-source collaboration.

Video Records:

- [2026-10-23-topic](https://youtu.be/dU2gP-AkF4Y)

### 2026/08/20

Topic:

Mooncake × Fluid Integration in Practice: Exploring Access Mechanisms for Mount-Free Caching Systems

Speaker:

- @徐博涛

Attendees:

- @顾荣
- @徐博涛
- @吴春阳
- @徐之浩
- @刘志强
- @高梓博

Minutes:

This Fluid Bi-Weekly Meeting focused on the integration practice between Mooncake and Fluid, exploring how mount-free caching systems can be supported in cloud-native environments. The session introduced Mooncake’s distributed KV cache architecture, Fluid’s existing Dataset-based data acceleration model, and the challenges encountered when integrating service-oriented cache systems without filesystem mounting.

The discussion covered the implementation process, including Fluid deployment, Dataset and Cache Runtime Class configuration, application-side cache access, and cross-pod/cross-node data validation. Experimental results demonstrated that Mooncake cache read and write operations worked correctly in Kubernetes environments without relying on FUSE mounting mechanisms.

The meeting also discussed future architectural improvements, including webhook-based injection of cache connection information, annotation-driven Dataset association, and reducing unnecessary dependencies on PVC and CSI components in mount-free scenarios. These approaches could extend Fluid from traditional storage mounting toward a more flexible cache orchestration framework for AI workloads. The session concluded with plans for further optimization, documentation, and potential upstream contributions to improve Fluid’s support for diverse caching systems.

Video Records:

- [2026-08-20-topic](https://youtu.be/YuNdyhZX23w)

### 2026/08/06

Topic:

China Merchants Bank × Fluid Community Practice Sharing & Exploring New Cloud-Native Data Acceleration Capabilities

Speaker:

- @曹一凡

Attendees:

- @顾荣
- @车漾
- @高梓博
- @吴春阳
- @曹一凡
- @基国鼎
- @milv
- @allan

Minutes:

This Fluid Bi-weekly Meeting focused on the latest progress of Fluid in cloud-native data acceleration and its production practices in AI training and inference scenarios. The session covered recent technical developments including dynamic dataset mounting, model prefetching, the Generic Cache Runtime, and distributed KV Cache acceleration. Performance results showed that Fluid significantly reduced large-model loading time and improved inference latency and throughput. China Merchants Bank also shared its production deployment experience, including high-performance storage integration, RDMA and ARM support, and optimizations for large-scale model loading. In practice, the solution improved model cold-start speed by over 50%, increased concurrent model-fetch throughput by more than 10×, and raised average AI accelerator utilization by over 30%. The meeting concluded with discussions on future community collaboration and broader adoption of Fluid in production AI infrastructure.


Video Records:

- [2026-08-06-topic](https://youtu.be/X2Wz5hflAcc)

### 2026/07/09

Topic:

Test Framework Migration: Automated PR Workflow Code Walkthrough & Curvine x Fluid Progress Sync

Speaker:

- @车漾, @Curvine Team, @基国鼎

Attendees:

- @顾荣
- @车漾
- @刘志强
- @jl
- @刘纪凤(北城)
- @闾泽军
- @徐博涛
- @基国鼎
- @吴江鹏

Minutes:

The Fluid Bi-weekly Meeting on July 9th focused on the automated PR workflow for test framework migration and the latest progress of the Curvine x Fluid joint development. The session provided a deep dive into the OpenCode-based automated workflow from a repository perspective, detailing a micro-level analysis of how various modules collaborate to execute the end-to-end process of test migration, automated PR creation, and automated Bot review handling. Following the technical walkthrough, the community synced on the latest developments of the Curvine x Fluid integration, sharing phase achievements in feature alignment, scenario validation, and subsequent development plans. The update provided clear visibility into the current progression of this initiative and highlighted specific community collaboration opportunities, before concluding with an open Q&A session.

Video Records:

- [2026-07-09-topic](https://youtu.be/1bFSAjKx92E)

### 2026/06/25

Topic:

Curvine Image Building Strategy and Fluid Alpha Integration Testing Practice

Speaker:

- @刘志强

Attendees:

- @顾荣
- @车漾
- @徐之浩
- @刘志强
- @闾泽军
- @刘纪凤
- @徐博涛
- @蒋龙
- @基国鼎
- @徐进
- @吴江鹏

Minutes:

The Fluid Bi-weekly Meeting on June 25th focused on the Alpha integration testing of Curvine with the Fluid Generic Cache Runtime. Following a quick recap of the previous demo that validated basic functionalities, the session detailed Curvine’s image building strategy, covering base image selection, dependency management, CI/CD pipelines, multi-arch support, version tags, security scanning, image slimming, and artifact distribution. The community then outlined the Fluid Alpha testing scope, known limitations, and compatibility changes, introducing an end-to-end verification matrix to cover core scenarios like data caching, loading, in-place updates, and lifecycle management. Finally, the integration roadmap was shared, detailing milestones for Beta readiness, task ownership, and risk mitigation, before concluding with an open Q&A session.

Video Records:

- [2026-06-25-topic](https://youtu.be/WFLZdCIG85s)

### 2026/06/11

Topic:

Fluid Generic Cache Runtime: Standardized Out-of-Tree Integration and In-Place Runtime Updates

Speaker:

- @刘志强

Attendees:

- @顾荣
- @车漾
- @玖宇
- @徐之浩
- @刘志强
- @付庆午
- @闾泽军
- @徐恩
- @蒋龙
- @陈鹏奇
- @基国鼎
- @徐进
- @吴江鹏

Minutes:

This session introduced Fluid Generic Cache Runtime, covering its CRD design, runtime tuning workflow, data operations, and in-place update support. It highlighted how the out-of-tree integration framework and unified APIs reduce the cost of adapting third-party cache engines, while enabling online runtime updates without interrupting workloads.

Video Records:

- [2026-06-11-topic](https://youtu.be/XM3wgQeEtSo)

### 2026/05/29

Topic:

ModelDistribution: Unified Orchestration for Model Delivery, Distribution, and Pre-warming on ACK One with Fluid

Speaker:

- @王迪

Attendees:

- @顾荣
- @车漾
- @王迪
- @徐进
- @陈鹏奇
- @基国鼎

Minutes:

Generative AI models, often tens to hundreds of GB in size, suffer from slow cold starts, complex cross-region distribution, and version inconsistency, making elastic inference difficult. Traditional OSS-based model management lacks standardized versioning and metadata.

The ACK One Fleet team presents ModelDistribution, a solution built on Fluid that unifies model delivery, cross-region sync, and cache pre-warming into a single orchestrated pipeline. By decoupling model distribution from pod scheduling, it ensures models are pre-warmed and ready where needed, effectively resolving the “slow loading, hard distribution, version chaos” bottleneck. The session covers the architecture, a demo, and real-world adoption.

Video Records:

- [2026-05-29-topic](https://youtu.be/9H_-LVYUuiw)

### 2026/05/15

Topic:

Automated PR Workflow with OpenCode: AI-Assisted Test Migration and Bot Review Loop for Fluid

Speaker:

- @基国鼎

Attendees:

- @顾荣
- @徐之浩
- @杨许玮
- @徐进
- @成天华
- @林福涛
- @基国鼎

Minutes:

This meeting introduced an AI-driven automated PR workflow via OpenCode CLI, featuring strict phase isolation with dual agents, gated test coverage (>75%), and structured handoff contracts. An end-to-end run showcased transforming a single slash command into a reviewed Fluid PR, demonstrating how custom polling tools and a version-controlled "gotchas" ledger prevent AI hallucinations and reduce manual review churn for complex code migrations.

Video Records:

- [2026-05-15-topic](https://youtu.be/EEj7Z5v6tic)

### 2026/04/23

Topic:

Fluid CLI Evolution: AI-Assisted Cluster Diagnostics

Speaker:

- @徐之浩

Attendees:

- @车漾
- @顾荣
- @徐之浩
- @杨许玮
- @吴江鹏
- @陈鹏奇
- @徐进
- @基国鼎

Minutes:

This meeting introduced Fluid CLI's new AI-assisted diagnostic capabilities, featuring one-click resource inspection, automated data collection, and an extensible framework for LLM integration. A live demo showcased rapid fault localization in production clusters, demonstrating how the enhanced CLI lowers troubleshooting complexity for cross-domain Fluid deployments.

Video Records:

- [2026-04-23-topic](https://youtu.be/r7sf_Kd4Glk)

### 2026/04/09

Topic:

Fluid Community Sync: Updates, Roadmap, Cache Runtime & advancedStatefulSet Tech Discussion

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @徐之浩
- @杨许玮
- @吴江鹏
- @陈鹏奇
- @高梓博
- @基国鼎
- @徐进

Minutes:

Welcomed new joiners, shared community updates and FY26 roadmap, discussed extending cache runtime interface and supporting advancedStatefulSet, followed by Q&A and pending reviews.

Video Records:

- [2026-04-09-topic](https://youtu.be/0txVOY9gQd4)

### 2026/03/26

Topic:

- Welcome & Intros — New participants
- Community Update
- Open Floor — Q&A and pending reviews

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @徐之浩
- @玖宇
- @杨许玮
- @魏博锴
- @朱泽澄
- @任瑞锋
- @吴江鹏
- @徐进
- @基国鼎

Minutes:

- Welcome & Intros — New participants
- Community Updates
  - [CNCF Incubation Announcement: Fluid accepted as CNCF Incubating Project](https://www.cncf.io/blog/2026/03/24/fluid-becomes-a-cncf-incubating-project/)
  - Tech Discuss:
    - [Context optimization for Dataset reconcile](https://github.com/fluid-cloudnative/fluid/issues/5705)
    - [Distributed tracing for Runtime reconcile](https://github.com/fluid-cloudnative/fluid/issues/5706)
  - [Ecosystem: KubeStellar Console integration invitation — guided install mission with pre-flight checks & AI-assisted troubleshooting](https://github.com/fluid-cloudnative/fluid/issues/5698)
- Open Floor — Q&A and pending reviews

Video Records:

- [2026-03-26-topic](https://youtu.be/g1D4ZRiB3R0)

### 2026/03/05

Topic:

- Evolution of Tencent Cloud GooseFS Integration with Fluid: From GooseFSRuntime to Fluid ThinRuntime

Speaker:

- @jayzhenghan

Attendees:

- @jayzhenghan
- @顾荣
- @徐之浩
- @Rlax
- @Yannic
- @dingtalk
- @王晓阳
- @徐进
- @基国鼎
- @陈鹏奇

Minutes:

GooseFSRuntime was originally created for fully private deployments of GooseFS, where the GooseFS cluster ran in the user’s environment. As Tencent Cloud GooseFS has evolved to a fully managed service, GooseFSRuntime has become obsolete.

With the development of the Fluid community, ThinRuntime has been introduced and matured as a lightweight, pluggable runtime extension mechanism. It offers significant advantages in operational convenience, integration complexity, and code size. Therefore, we plan to replace the GooseFSRuntime module with ThinRuntime.

Video Records:

- [2026-03-05-topic](https://youtu.be/QSgGAn_DA30)

### 2026/02/11

Topic:

- Fluid Community Progress & Interpretation of 2026 LFX Mentorship Spring Projects

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @吴江鹏
- @徐进
- @陈鹏奇
- @基国鼎

Minutes:

This meeting focuses on the synchronization of Fluid community updates and the in-depth interpretation of 2026 LFX Mentorship spring open source internship projects. It reviews the community's versions, features and the progress of Issue/PR processing, and also elaborates on the details of three internship projects, providing an opportunity for students interested in applying to ask questions and communicate.

Video Records:

- [2026-02-11-topic](https://youtu.be/buVB0Ug7F48)

### 2026/01/20

Topic:

- Milestone Achieved: A Retrospective on Fluid's Journey to CNCF Incubation

Speaker:

- @顾荣
- @车漾

Attendees:

- @顾荣
- @车漾
- @徐之浩
- @林福涛
- @高甲
- @吴江鹏
- @徐进
- @陈鹏奇
- @基国鼎

Minutes:

Fluid has reached a key milestone on its cloud-native journey by being officially promoted to a CNCF Incubation roject, a recognition of its mature technical value in data orchestration and wide industry approval since joining the CNCF Sandbox in 2021. Its open source community will host a biweekly meeting where core founders will share the technical accumulation and community co-construction stories behind this promotion, offering a full view of Fluid’s promotion journey for contributors, users and tech enthusiasts in the cloud-native data field.

Video Records:

- [2026-01-20-topic](https://youtu.be/GRkujy6YVSs)

### 2025/12/30

Topic:

- Full Support for Cross-Namespace Data Sharing in Fluid Sidecar Mode

Speaker:

- @玖宇

Attendees:

- @玖宇
- @顾荣
- @车漾
- @徐之浩
- @闵甜
- @吴江鹏
- @徐进
- @基国鼎
- @陈鹏奇

Minutes:

Full Support for Cross-Namespace Data Sharing in Fluid Sidecar Mode: Enabling Efficient Collaboration in Serverless and Multi-Tenant Environments

Video Records:

- [2025-12-30-topic](https://youtu.be/q4UTBqShoaA)

### 2025/12/12

Topic:

- Fluid New Feature Analysis: Dynamic Update of Runtime Configuration

Speaker:

- @徐之浩

Attendees:

- @车漾
- @顾荣
- @玖宇
- @徐之浩
- @王盼盼
- @基国鼎
- @王贤就
- @徐进

Minutes:

Fluid New Feature Analysis: Dynamic Update of Runtime Configuration

Video Records:

- [2025-12-12-topic](https://youtu.be/UhlwMYQqyBc)

### 2025/11/28

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @基国鼎

Attendees:

- @车漾
- @顾荣
- @徐之浩
- @玖宇
- @徐进
- @王贤就
- @基国鼎
- @郑鑫磊
- @苗西南
- @王盼盼
- @吴江鹏
- @陈鹏奇

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-11-28-topic](https://youtu.be/5mdrm4EIr0k)

### 2025/11/07

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @张峻铭
- @徐之浩
- @milv
- @徐进
- @周盛文
- @周宇欣
- @高梓博
- @王贤就
- @基国鼎
- @王盼盼
- @吴江鹏
- @闵甜
- @陈鹏奇

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-11-07-topic](https://youtu.be/chHehLeSA0Q?si=Wo2ib-nNx26imePw)

### 2025/10/16

Topic:

- Co-optimization of 3FS and Fluid in Cloud-Native Environments for Large-Scale AI Workloads

Speaker:

- @Eliza

Attendees:

- @Eliza
- @顾荣
- @扬礼
- @徐进
- @周盛文
- @周宇欣
- @高梓博
- @王贤就
- @Wb
- @基国鼎
- @王盼盼
- @吴江鹏
- @闵甜
- @王博(wb)
- @陈鹏奇

Minutes:

Co-optimization of 3FS and Fluid in Cloud-Native Environments for Large-Scale AI Workloads

Video Records:

- [2025-10-16-topic](https://youtu.be/9jC7C2W0jC4)

### 2025/09/24

Topic:

- Final Review Meeting: KubeSphere GUI Design and Development for Fluid

Speaker:

- @林福涛

Attendees:

- @史皓天
- @顾荣
- @林福涛
- @hongming
- @WanYiJun
- @静坤
- @基国鼎

Minutes:

Final Review Meeting: KubeSphere GUI Design and Development for Fluid

Video Records:

- [2025-09-24-topic](https://youtu.be/dwqybLRyxcY)

### 2025/09/05

Topic:

- An Overview of Curvine: High-Performance Distributed Caching and How to Use its Hot Table Capability

Speaker:

- @付庆午

Attendees:

- @付庆午
- @岁希👻
- @顾荣
- @车漾
- @邢乃路
- @徐之浩
- @玖宇
- @林福涛
- @蒋龙
- @张三
- @tmp
- @徐恩
- @静坤
- @徐进
- @陈鹏奇
- @基国鼎
- @吴江鹏

Minutes:

An Overview of Curvine: High-Performance Distributed Caching and How to Use its Hot Table Capability

Video Records:

- [2025-09-05-topic](https://youtu.be/LGqV96WvrRc)

### 2025/08/20

Topic:

- Best Practices for Fluid on Large-Scale Kubernetes Clusters

Speaker:

- @玖宇

Attendees:

- @顾荣
- @车漾
- @玖宇
- @林福涛
- @dj.mei
- @zm
- @曹一凡
- @卓柯
- @Fenju
- @徐进
- @陈鹏奇
- @吴江鹏
- @基国鼎

Minutes:

Best Practices for Fluid on Large-Scale Kubernetes Clusters

Video Records:

- [2025-08-20-topic](https://youtu.be/sJLQDar8rwM)

### 2025/08/07

Topic:

- [CCF GLCC Open Source Programming Summer Camp] Mid-Term Progress Meeting on the Project "Design and Development of a Graphical Management Interface for Fluid on KubeSphere"

Speaker:

- @林福涛

Attendees:

- @顾荣
- @车漾
- @林福涛
- @史皓天
- @赵志轩
- @曾祥超
- @WanYiJun
- @hongming
- @frank
- @徐进
- @陈鹏奇
- @吴江鹏
- @基国鼎
- @徐恺睿
- @苗西南
- @周盛文

Minutes:

Fluid Open Source Community Progress Meeting

Video Records:

- [2025-08-07-topic](https://youtu.be/sHrcclGAtTU)

### 2025/07/24

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @徐之浩
- @林福涛
- @litchi
- @徐进
- @陈鹏奇
- @基国鼎
- @吴江鹏

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-07-24-topic](https://youtu.be/PdLlmhYuxqM)

### 2025/07/09

Topic:

- [CCF GLCC Open Source Programming Summer Camp] Design and Development of the KubeSphere Graphical Management Interface for Fluid

Speaker:

- @林福涛

Attendees:

- @万宏明@kubesphere
- @WanYiJun
- @林福涛
- @顾荣
- @车漾
- @徐之浩
- @顺顺
- @王雷
- @徐进
- @潘潘
- @静坤
- @周盛文
- @基国鼎
- @陈鹏奇
- @维尼
- @徐恺睿
- @吴江鹏
- @小天(史皓天)
- @云原生-巴素敏

Minutes:

The meeting focused on the collaboration between the Fluid open-source community and KubeSphere to develop a graphical management interface, covering the technical solution design, deployment strategies, and future development plans.

Video Records:

- [2025-07-09-topic](https://youtu.be/3goxjckCquc)

### 2025/06/26

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @顾荣

Attendees:

- @车漾
- @顾荣
- @郭雄锋
- @基国鼎
- @徐恺睿
- @姚仁杰
- @苗西南
- @吴韦浩
- @吴江鹏

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-06-26-topic](https://youtu.be/oy5hDcehmjk)

### 2025/06/11

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @车漾

Attendees:

- @车漾
- @徐之浩
- @顾荣
- @基国鼎
- @徐恺睿
- @苗西南
- @吴韦浩
- @徐进
- @吴江鹏
- @陈鹏奇
- @我也不知道

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-06-11-topic](https://youtu.be/t6-bnQJo2O4?si=yi1-gA_Nth2O-hVx)

### 2025/05/28

Topic:

- Fluid Open Source Community Progress Update

Speaker:

- @玖宇
- @车漾

Attendees:

- @玖宇  
- @车漾
- @徐之浩
- @张磊Steven
- @顾荣  
- @刘非凡
- @基国鼎
- @徐恺睿
- @苗西南
- @姚仁杰
- @徐进
- @吴江鹏

Minutes:

Fluid Open Source Community Progress Update

Video Records:

- [2025-05-28-topic](https://youtu.be/j18uqoR7Byk)

### 2025/03/20

Topic:

- Analysis of Fluid's FUSE Idle-Time Auto-Upgrade Feature

Speaker:

- @玖宇

Attendees:

- @玖宇  
- @刘非凡  
- @陈阳雪  
- @陈鹏奇  
- @顾荣  
- @车漾  
- @吴江鹏  
- @徐之浩  
- @徐进  
- @张文淮  
- @李寒

Minutes:

Analysis of Fluid's FUSE Idle-Time Auto-Upgrade Feature

Video Records:

- [2025-03-20-topic](https://youtu.be/MGrN2XnmgyU)

### 2025/02/24

Topic:

- Fluid collaborates with OCM to share a multi-cluster AI application distribution solution

Speaker:

- @朱健

Attendees:

- @刘非凡  
- @selamatlion  
- @朱健  
- @顾荣  
- @双红(罗小仁)  
- @徐进  
- @littleguy  
- @陈鹏奇  
- @鲍文杰  
- @半夏  
- @张晓铮  
- @王问骁  
- @陈启明  
- @吴江鹏  
- @Edward

Minutes:

Fluid collaborates with OCM to share a multi-cluster AI application distribution solution

Video Records:

- [2025-02-24-topic](https://youtu.be/Q4qRo5399Ik)

### 2025/01/22

Topic:

- Design and Discussion on the Universal CacheRuntime Mechanism of Fluid

Speaker:

- @玖宇

Attendees:

- @刘非凡
- @顾荣
- @陈鹏奇
- @基国鼎
- @王问骁
- @悟鹏
- @榕生
- @曹一凡
- @车漾
- @吴江鹏
- @徐进
- @谢佳辉
- @徐之浩

Minutes:

Design and Discussion on the Universal CacheRuntime Mechanism of Fluid

Video Records:

- [2025-01-22-topic](https://youtu.be/2Y545yER6Js)

### 2024/12/11

Topic:

- The Application Practice of Fluid on Alibaba Cloud PAI-DSW

Speaker:

- @高慧玲(玲汐)
- @鸣世

Attendees:

- @陈鹏奇
- @徐进
- @刘非凡
- @顾荣
- @吴江鹏
- @曹一凡
- @liugaosheng
- @信闲
- @车漾
- @基国鼎

Minutes:

The Application Practice of Fluid on Alibaba Cloud PAI-DSW

Video Records:

- [2024-12-11-topic](https://youtu.be/NXcz95d7MyY)

### 2024/11/19

Topic:

- Fluid Introduces Openkruise for the Practice of Caching Runtime Scaling and Shrinking

Speaker:

- @张文彬

Attendees:

- @张文彬
- @徐进
- @陈鹏奇
- @吴江鹏
- @顾荣
- @刘非凡
- @信闲
- @基国鼎
- @孙嘉森

Minutes:

Fluid Introduces Openkruise for the Practice of Caching Runtime Scaling and Shrinking

Video Records:

- [2024-11-19-topic](https://youtu.be/TDxfawQEPD0)

### 2024/11/05

Topic:

- Fluid's Practice and Discussion on Cloud Product Acceleration for Large Model Caching

Speaker:

- @范捷惟

Attendees:

- @范捷惟
- @刘非凡
- @曹一凡
- @基国鼎
- @吴世明
- @悟鹏
- @顾荣
- @陈鹏奇
- @吴江鹏
- @杨诚
- @徐进
- @尘漾
- @于淼
- @张磊Steven
- @信闲
- @谷嘉乐
- @陈开
- @竺皓

Minutes:

Fluid's Practice and Discussion on Cloud Product Acceleration for Large Model Caching

Video Records:

- [2024-11-05-topic](https://youtu.be/_v1U6HcTg-M)

### 2024/10/15

Topic:

- Application Practice of Fluid in the Quantitative Investment Research Cloud Platform of Jukuan Company

Speaker:

- @陶宇宸

Attendees:

- @刘非凡
- @陶宇宸
- @顾荣
- @陈鹏奇
- @吴江鹏
- @车漾
- @玖宇
- @东伟
- @徐之浩
- @基国鼎

Minutes:

Application Practice of Fluid in the Quantitative Investment Research Cloud Platform of Jukuan Company

Video Records:

- [2024-10-15-topic](https://youtu.be/outeVGFkdOg)

### 2024/09/24

Topic:

- Fluid Progress Report Feature Design Sharing

Speaker:

- @苗西南

Attendees:

- @苗西南
- @顾荣
- @车漾
- @刘非凡

Minutes:

Fluid Progress Report Feature Design Sharing

### 2024/08/06

Topic:

- Research and Sharing on Fluid's Dynamic Scaling Capabilities

Speaker:

- @张文彬

Attendees:

- @张文彬
- @顾荣
- @车漾
- @刘非凡
- @刘志强

Minutes:

Research and Sharing on Fluid's Dynamic Scaling Capabilities

Video Records:

- [2024-08-06-topic](https://youtu.be/yapHHi1xdn4)

### 2024/07/02

Topic:

- Fluid Collaborates with OCM to Create a Multi-Cluster AI Application Distribution Technology Solution Sharing

Speaker:

- @朱健

Attendees:

- @刘非凡
- @顾荣
- @朱健
- @刘志强
- @车漾
- @张晓铮
- @吴江鹏
- @陈鹏奇
- @田双坤
- @蔡靖
- @徐进
- @谢乘胜
- @喵算
- @庄宇
- @徐之浩
- @wawlian

Minutes:

Fluid Collaborates with OCM to Create a Multi-Cluster AI Application Distribution Technology Solution Sharing

### 2024/06/18

Topic:

- Fluid 1.1 Planning

Speaker:

- @车漾

Attendees:

- @车漾
- @顾荣
- @wtz
- @吴江鹏
- @徐进
- @刘非凡
- @陈鹏奇
- @钱磊
- @李宇航
- @徐之浩
- @曹野
- @刘志强

Minutes:

Fluid 1.1 Planning

Video Records:

- [2024-06-18-topic](https://youtu.be/fHczevWknvg)

Attachments:

- [2024-06-18](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20240618/20240618.pdf)

### 2024/06/04

Topic:

- Introduction to the new features of Fluid v1.0

Speaker:

- @顾荣

Attendees:

- @顾荣
- @车漾
- @吴江鹏
- @许之浩
- @徐进
- @刘志强
- @吴牧然
- @张晓铮
- @鲍文杰
- @王问骁
- @陈鹏奇
- @路超
- @李翰
- @李思勉
- @杨瑞璋
- @田子杰
- @陈启明
- @刘非凡
- @李宇航

Minutes:

Introduction to the new features of Fluid v1.0

Video Records:

- [2024-06-04-topic](https://youtu.be/xcWc-JfUeXk)

Attachments:

- [2024-06-04](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20240604/20240604.pdf)

### 2024/03/28

Topic:

- Practice of accelerating large model deployment based on Fluid+KServe

1) Introduction to Background
2) Introducing how to accelerate large model deployment based on Fluid+KServe

Speaker:

- @蔡礼泽

Attendees:

- @顾荣
- @车漾
- @蔡礼泽
- @许之浩
- @仇伶玮
- @普渡
- @吴牧然
- @张晓铮
- @鲍文杰
- @王问骁
- @汪序
- @Lize
- @琦彦
- @顾静
- @代镇聪
- @杨瑞璋
- @刘栗荣
- @陈启明
- @黄旭
- @李思勉
- @刘非凡
- @李宇航

Minutes:

Practice of accelerating large model deployment based on Fluid+KServe

1) Introduction to Background
2) Introducing how to accelerate large model deployment based on Fluid+KServe

Video Records:

- [2024-03-28-topic](https://youtu.be/qi6kUpclTco)

### 2024/03/14

Topic:

- How to use Fluid in Kubeflow Pipelines

1) Introduction to Background
2) Introducing how to use Fluid in Kubeflow Pipelines
3) Demo

Speaker:

- @张晓铮

Attendees:

- @顾荣
- @车漾
- @普渡
- @许之浩
- @刘志强
- @姜浩
- @张晓铮
- @鲍文杰
- @王问骁
- @汪序
- @夏志刚
- @Lee
- @姚坤
- @阿宇
- @扬礼
- @刘栗荣
- @陈启明

Minutes:

How to use Fluid in Kubeflow Pipelines

1) Introduction to Background
2) Introducing how to use Fluid in Kubeflow Pipelines
3) Demo

Video Records:

- [2024-03-14-topic](https://youtu.be/EZrzGEUcLp4)

### 2024/02/29

Topic:

- Fluid+JindoCache based practice for accelerating large model training

1) Introduction to Background
2) Introduction to the efficient cache scheduling acceleration system

Speaker:

- @求索

Attendees:

- @顾荣
- @车漾
- @求索
- @许之浩
- @姜浩
- @张晓铮
- @鲍文杰
- @王问骁
- @汪序
- @金志敏
- @fangke
- @田子杰

Minutes:

Fluid+JindoCache based practice for accelerating large model training

1) Introduction to Background
2) Introduction to the efficient cache scheduling acceleration system

Video Records:

- [2024-02-29-topic](https://youtu.be/9kmQEED37P8)

### 2024/01/18

Topic:
- 
Use vineyard to accelerate kubeflow pipelines in the fluid platform
1) Introduction to Vineyard
2) Demo

Speaker:
- @曹野

Attendees:
- @车漾
- @曹野
- @刘志强
- @许之浩
- @张晓铮
- @鲍文杰
- @王问骁
- @汪序
- @何涛
- @赵汉宇


Minutes:

Use vineyard to accelerate kubeflow pipelines in the fluid platform
1) Introduction to Vineyard
2) Demo

Video Records:
- [2024-01-18-topic](https://youtu.be/VT6FMxY3TA0)

### 2023/12/28
Topic:
- 
Fluid ThinRuntime supports GlusterFS
1) Introduction to Fluid
2) Introduction to GlusterFS
3) Demo

Speaker:
- @安培

Attendees:
- @顾荣
- @安培
- @许之浩
- @张晓铮
- @鲍文杰
- @陈启明
- @王问骁
- @李宇航
- @黄旭
- @汪序
- @王书麟
- @李思勉


Minutes:

Fluid ThinRuntime supports GlusterFS
1) Introduction to Fluid
2) Introduction to GlusterFS
3) Demo

Video Records:
- [2023-12-28-topic](https://youtu.be/3sXYhSf5zmw)

### 2023/12/14
Topic:
- 
Fluid Cache Design
1) cache replicas adaptive adjustment 
2) application soft affinity mechanism

Speaker:
- @顾荣

Attendees:
- @顾荣
- @车漾
- @刘志强
- @张晓铮
- @鲍文杰
- @陈启明
- @王问骁
- @李宇航
- @黄旭
- @汪序
- @王书麟
- @李思勉
- @代镇聪
- @吴牧然


Minutes:

Fluid Cache Design
1) cache replicas adaptive adjustment 
2) application soft affinity mechanism

Video Records:
- [2023-12-14-topic](https://youtu.be/K5v_bOqY1Xs)


### 2023/11/09
Topic:
- 
Vineyard Runtime Design
1) Background
2) Integrate with fluid

Speaker:
- @曹野

Attendees:
- @顾荣
- @车漾
- @徐之浩
- @张晓铮
- @鲍文杰
- @陈启明
- @王问骁
- @Changwei Ge
- @杨嘉奇
- @石丁
- @刘志强


Minutes:

Vineyard Runtime Design
1) Background
2) Integrate with fluid

Video Records:
- [2023-11-09-topic](https://youtu.be/0pyTo0tPyro)

Attachments:
- [2023-11-09](https://github.com/fluid-cloudnative/fluid/issues/3528)

### 2023/10/19
Topic:
- 
Application Practice of Fluid on Huawei NAIE Training Platform
1) Scene
2) Demand
3) Reason for choosing Fluid
4) NAIE Integrated Fluid Data Cache Architecture Diagram
5) NAIE tuning for large number of small file scenarios
6) Business effectiveness
7) Outlook for the future

Speaker:
- @吴世明

Attendees:
- @顾荣
- @徐之浩
- @王书麟
- @陈启明
- @张晓铮
- @王问骁
- @鲍文杰
- @杨东
- @黄旭
- @别路
- @陆地浅水鱼
- @刘克
- @高云


Minutes:

Application Practice of Fluid on Huawei NAIE Training Platform
1) Scene
2) Demand
3) Reason for choosing Fluid
4) NAIE Integrated Fluid Data Cache Architecture Diagram
5) NAIE tuning for large number of small file scenarios
6) Business effectiveness
7) Outlook for the future

### 2023/09/14
Topic:
- 
Fluid's Practice Case Sharing on Xiaomi's Machine Learning Platform
1) Background
2) Technology selection: Serverless containers in hybrid cloud
3) Technical challenges of using serverless containers in a hybrid cloud
4) Solution: ACK Fluid opens up data access in hybrid cloud
5) Procedure
6) Result benefits
7) Outlook for the future

Speaker:
- @何逸凡

Attendees:
- @顾荣
- @徐之浩
- @宋凌逸
- @李宇航
- @刘非凡
- @鲍文杰
- @陈启明
- @李翰
- @张晓铮
- @王问骁
- @echo
- @张哲宇
- @吴牧辞
- @仇伶玮
- @Little-Prince
- @lucx
- @竺皓
- @陆地浅水鱼


Minutes:

Fluid's Practice Case Sharing on Xiaomi's Machine Learning Platform
1) Background
2) Technology selection: Serverless containers in hybrid cloud
3) Technical challenges of using serverless containers in a hybrid cloud
4) Solution: ACK Fluid opens up data access in hybrid cloud
5) Procedure
6) Result benefits
7) Outlook for the future

Video Records:
- [2023-09-14-topic](https://youtu.be/tfCz_iYwTgc)

Attachments:
- [2023-09-14](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230914/20230914.pdf)

### 2023/08/31
Topic:
- 
Practical Application of Cloud Native Storage CubeFS and Fluid
1) Introduction to Fluid
2) Introduction to CubeFS
3) Demo

Speaker:
- @龚名威

Attendees:
- @顾荣
- @宋凌逸
- @李宇航
- @刘非凡
- @鲍文杰
- @陈启明
- @李翰
- @王书麟
- @张晓铮
- @王问骁
- @Freesia昼河猫
- @WilliamGong


Minutes:

Practical Application of Cloud Native Storage CubeFS and Fluid
1) Introduction to Fluid
2) Introduction to CubeFS
3) Demo

Video Records:
- [2023-08-31-topic](https://youtu.be/SVOasN-Fhgc)

Attachments:
- [2023-08-31](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230831/20230831.pdf)

### 2023/08/17
Topic:
- 
Development Process and Demo for Fluid ThinRuntime
1) Introduction
2) Write parameter parsing script
3) Create FUSE container image
4) Develop and deploy ThinRuntimeProfile for MiniIO
5) Demo

Speaker:
- @王书麟

Attendees:
- @顾荣
- @徐之浩
- @王问骁
- @张晓铮
- @鲍文杰
- @陈启明
- @吴世明


Minutes:

Development Process and Demo for Fluid ThinRuntime
1) Introduction
2) Write parameter parsing script
3) Create FUSE container image
4) Develop and deploy ThinRuntimeProfile for MiniIO
5) Demo

Video Records:
- [2023-08-17-topic](https://youtu.be/lad-CK_mJZ0)

Attachments:
- [2023-08-17](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230817/20230817.pdf)

### 2023/08/01
Topic:
- 
Work Sharing on Elastic Cache Capacity Configuration Research
1) Introduction
2) Design of Cuki
3) Concurrency Control in Cuki
4) Cache Capacity Online Tuning Using Cuki
5) Evaluation

Speaker:
- @顾荣

Attendees:
- @车漾
- @徐之浩
- @王问骁
- @张晓铮
- @刘志强
- @鲍文杰
- @陈启明
- @李先发
- @王书麟
- @王成龙

Minutes:

Work Sharing on Elastic Cache Capacity Configuration Research
1) Introduction
2) Design of Cuki
3) Concurrency Control in Cuki
4) Cache Capacity Online Tuning Using Cuki
5) Evaluation

Video Records:
- [2023-08-01-topic](https://www.youtube.com/watch?v=VGxkMJYnek4)

Attachments:
- [2023-08-01](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230801/20230801.pdf)

### 2023/07/20
Topic:
- 
Design of DataProcess operations and DataFlow
1) Overview
2) Design principles
3) API design
4) Architecture design
5) Component workflow

Speaker:
- @徐之浩

Attendees:
- @顾荣
- @wenxiaowang
- @张晓铮
- @刘志强
- @weiwei
- @车漾
- @鲍文杰
- @陈启明
- @李国玉
- @王书麟
- @顾树威
- @王兴瑞
- @胡安
- @石丁

Minutes:

Design of DataProcess operations and DataFlow
1) Overview
2) Design principles
3) API design
4) Architecture design
5) Component workflow

Video Records:
- [2023-07-20-topic](https://www.youtube.com/watch?v=YwxxG0VGpyE)

Attachments:
- [2023-07-20](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230720/20230720.pdf)

### 2023/07/06
Topic:
- 
Fluid 1.0.0 Development Plan
1) Fluid 1.0.0 Development Goals
2) Fluid 1.0.0 Development Theme
3) Fluid 1.0.0 Development Plan
4) Fluid 1.0.0 Development Requirements

Speaker:
- @车漾

Attendees:
- @顾荣
- @wenxiaowang
- @陈启明
- @张晓铮
- @刘志强
- @weiwei

Minutes:

Fluid 1.0.0 Development Plan
1) Fluid 1.0.0 Development Goals
2) Fluid 1.0.0 Development Theme
3) Fluid 1.0.0 Development Plan
4) Fluid 1.0.0 Development Requirements

Video Records:
- [2023-07-06-topic](https://www.youtube.com/watch?v=Y0PNO1YtJrw)

Attachments:
- [2023-07-06](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230706/20230706.pdf)

### 2023/06/20
Topic:
- 
An Introduction to Fluid-0.9
1) Introduction to Fluid-0.9
2) Introduction to ThinRuntime
3) Data Sharing across Namespace
4) Introduction to EFCRuntime
5) Others


Speaker:
- @顾荣

Attendees:
- @车漾
- @徐之浩
- @陈启明
- @wenxiaowang
- @鲍文杰
- @王书麟
- @张晓铮
- @刘志强
- @仇伶玮
- @竺皓

Minutes:

An Introduction to Fluid-0.9
1) Introduction to Fluid-0.9
2) Introduction to ThinRuntime
3) Data Sharing across Namespace
4) Introduction to EFCRuntime
5) Others

Video Records:
- [2023-06-20-topic](https://www.youtube.com/watch?v=tXnIZnPgUtY)

Attachments:
- [2023-06-20](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230620/20230620.pdf)

### 2023/05/25
Topic:
- 
An Introduction to Fluid EFCRuntime
1) Introduction to EFC
2) Introduction to EFCRuntime
3) How to use EFCRuntime

Speaker:
- @展逸

Attendees:
- @车漾
- @徐之浩
- @陈启明
- @wenxiaowang
- @鲍文杰
- @王书麟
- @Changwei Ge
- @薛圣杰

Minutes:

1) Introduction to EFC
2) Introduction to EFCRuntime
3) How to use EFCRuntime

Video Records:
- [2023-05-25-topic](https://www.youtube.com/watch?v=8r-cNcJQDXI)

Attachments:
- [2023-05-25](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230525/20230525.pdf)

### 2023/03/16
Topic:
- 
Take Presto as an example to introduce Fluid DataTable
1) Background Introduction
2) Conceptual Design
3) Use Example
4) Conclusion

Speaker:
- @wenxiaowang
- @顾荣

Attendees:
- @顾荣
- @Ma Hao
- @wenxiaowang
- @仇伶玮
- @鲍文杰

Minutes:

1) Background Introduction
2) Conceptual Design
3) Use Example
4) Conclusion

Video Records:
- [2023-03-16-topic](https://www.youtube.com/watch?v=jNPJaFSIjNk)

Attachments:
- [2023-03-16](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230316/20230316.pdf)

### 2023/03/02
Topic:
- 
Fluid DataMigrate Supports Data Migration Design

1) Background Introduction
2) Key design and implementation
3) Demo

Speaker:

- @weiwei

Attendees:

- @顾荣
- @cheyang
- @仇伶玮
- @weiwei
- @徐之浩
- @wenxiaowang
- @鲍文杰
- @王书麟
- @zhangxiaozheng
- @fsl
- @zhangxingji

Minutes:

1) Background Introduction
2) Key design and implementation
3) Demo

Video Records:

- [2023-03-02-topic](https://www.youtube.com/watch?v=s-wVrkYZipU)

Attachments:

- [2023-03-02](https://docs.google.com/document/d/1oA2B8Hl0FrIX-QJnGwleA30IhEZVJignMA4vJtP_is8/edit)

### 2023/02/16
Topic:
- 
The framework design of Fluid to Accelerate the big data query on the cloud
1) Background Introduction
2) Requirement Analysis
3) DataTable Design
4) Future Planning

Speaker:
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @仇伶玮
- @徐之浩
- @wenxiaowang
- @陈国旺
- @鲍文杰
- @王书麟

Minutes:

1) Background Introduction
2) Requirement Analysis
3) DataTable Design
4) Future Planning

Video Records:
- [2023-02-16-topic](https://youtu.be/rKCyJz4sPpc)

Attachments:
- [2023-02-16](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230216/20230216.pdf)

### 2023/01/12
Topic:
- 
Fluid JindoRuntime New Feature Sharing
1) JindoRuntime supports PVC mounting
2) JindoRuntime performance optimization
3) JindoFSx 5.0 Planning

Speaker:
- @frank

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @徐之浩
- @wenxiaowang
- @陈国旺
- @鲍文杰
- @Lize
- @王书麟

Minutes:

1) JindoRuntime supports PVC mounting
2) JindoRuntime performance optimization
3) JindoFSx 5.0 Planning

Video Records:
- [2023-01-12-topic](https://youtu.be/Lg99osJDw4o)

Attachments:
- [2023-01-12](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20230112/20230112.pdf)

### 2022/12/22
Topic:
- 
Alloxio 2.9 new feature Sharing
1) Background Introduction
2) Page Cache
3) Metadata Cache
4) Fuse

Speaker:
- @Shawn Sun

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @徐之浩
- @wenxiaowang
- @ZhangXiaozhen
- @仇伶玮
- @陈国旺
- @鲍文杰

Minutes:

1) Background Introduction
2) Page Cache
3) Metadata Cache
4) Fuse

Video Records:
- [2022-12-22-topic](https://www.youtube.com/watch?v=hBm2MU3up48)

Attachments:
- [2022-12-22](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20221222/20221222.pdf)


### 2022/12/08
Topic:
- 
Cross Namespace Dataset Sharing
1) Background Introduction
2) Design Principles
3) Detailed Design
4) Demo

Speaker:
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @Ma Hao
- @徐之浩
- @wenxiaowang
- @ZhangXiaozhen
- @仇伶玮
- @陈国旺
- @鲍文杰

Minutes:

1) Background Introduction
2) Design Principles
3) Detailed Design
4) Demo

Video Records:
- [2022-12-08-topic](https://www.youtube.com/watch?v=9LLZXtNEUYc)

Attachments:
- [2022-12-08](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20221208/20221208.pdf)

### 2022/11/24
Topic:
- 
Data Set Operation Reconstruction Design
1) Background Introduction
2) Existing Problems
3) Architecture Planning
4) Detailed Design

Speaker:
- @cheyang
- @顾荣
- @仇伶玮

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @frank
- @Ma Hao
- @徐之浩
- @wenxiaowang
- @ZhangXiaozhen
- @仇伶玮
- @汪序
- @陈国旺
- @鲍文杰

Minutes:

1) Background Introduction
2) Existing Problems
3) Architecture Planning
4) Detailed Design

Video Records:
- [2022-11-24-topic](https://youtu.be/atqfs9gfrmY)

Attachments:
- [2022-11-24](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20221124/20221124.pdf)

### 2022/11/10
Topic:
- 
Fluid 0.9 ThinRuntime
1) Brief Introduction
2) Design Principle
3) Demo

Speaker:
- @cheyang
- @顾荣
- @徐之浩

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @hongchen
- @suiyongxi
- @徐之浩
- @wenxiaowang
- @ZhangXiaozhen
- @仇伶玮
- @张晓铮
- @汪序
- @陈国旺
- @鲍文杰

Minutes:

1) Brief Introduction
2) Design Principle
3) Demo

Video Records:
- [2022-11-10-topic](https://www.youtube.com/watch?v=XMBVXjIiivY)

Attachments:
- [2022-11-10](https://docs.google.com/document/d/1ePSC2L2INQgPCr82ryEjGvuVD6RlGX1qHlnG8kR5Ag8/edit)

### 2022/10/20
Topic:
- 
Fluid 0.9 Roadmap
1) Brief Introduction
2) Value Judgments and Strategies
3) Theme and Plan
4) Requirements and Product Capability

Speaker:
- @cheyang
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @ChenQiming
- @hongchen
- @suiyongxi
- @徐之浩
- @wenxiaowang
- @ZhangXiaozhen
- @仇伶玮
- @李强林
- @汪序
- @陈国旺
- @鲍文杰

Minutes:

1) Brief Introduction
2) Value Judgments and Strategies
3) Theme and Plan
4) Requirements and Product Capability

Video Records:
- [2022-10-20-topic](https://www.youtube.com/watch?v=QNiprVAxgoc)

Attachments:
- [2022-10-20](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20221020/20221020.pdf)


### 2022/09/29
Topic:
- 
Fluid 0.8 Release Notes
1) Release Notes
2) Discussion

Speaker:
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @840 7028 7987
- @Joesong
- @徐之浩
- @wangshulin<br>
- @wenxiaowang
- @汪序
- @陈国旺<br> 
- @鲍文杰<br> 

Minutes:

1) Release Notes
2) Discussion

Video Records:
- [2022-09-29-topic](https://www.youtube.com/watch?v=5hCP8Dq1O30)

Attachments:
- [2022-09-29](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220929/20220929.pdf)

### 2022/09/08
Topic:
- 
Fluid in ML Model Serving
1) What is SAP AI Core
2) Challenges in ML Model Serving
3) Fluid on Model Artifact Caching
4) Result and Feedback

Speaker:
- @LIZE CAI
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @徐之浩
- @kobe<br>
- @wangshulin<br>
- @zhanghaoran<br>
- @wenxiaowang
- @ZK<br>
- @汪序
- @zyb-xcx<br>
- @杨瑞璋<br> 
- @陈国旺<br> 
- @鲍文杰<br> 

Minutes:

1) What is SAP AI Core
2) Challenges in ML Model Serving
3) Fluid on Model Artifact Caching
4) Result and Feedback

Video Records:
- [2022-09-08-topic](https://youtu.be/EALG1KcCFR8)

Attachments:
- [2022-09-08](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220908/20220908.pdf)

### 2022/08/25
Topic:
- 
Fluid accelerates Alibaba Cloud ECI
1) Alibaba Cloud Container Service Product Family
2) Background of serverless/ECI docking with fluid
3) Brief introduction of Fluid on ECI
4) Discussion

Speaker:
- @景奇
- @车漾

Attendees:
- @车漾
- @cheyang
- @徐之浩
- @dexter
- @jingcheng sha
- @Lei Li
- @wenxiaowang
- @wht13
- @汪序

Minutes:

1) Alibaba Cloud Container Service Product Family
2) Background of serverless/ECI docking with fluid
3) Brief introduction of Fluid on ECI
4) Discussion

Video Records:
- [2022-08-25-topic](https://youtu.be/CwUtlubcnkE)

Attachments:
- [2022-08-25](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220825/20220825.pdf)




### 2022/08/04
Topic:
- 
How to customize runtime in Fluid
1) How Fluid works
2) Lifecycle of dataset and runtime
3) How to customize runtime
4) Discussion

Speaker:
- @weiwei
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @徐之浩
- @laoji
- @陈国旺
- @zhenghuai
- @shugang
- @mayyingchun
- @wenxiaowang

Minutes:

1) How Fluid works
2) Lifecycle of dataset and runtime
3) How to customize runtime
4) Discussion

Video Records:
- [2022-08-04-topic](https://www.youtube.com/watch?v=ZvIALiIg6Q8)

Attachments:
- [2022-08-04](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220804/20220804.pdf)


### 2022/06/23
Topic:
- 
Fluid + JindoFSx 4.4.0 New Features Sharing
1) Introduction of JindoFSx 4.4.0
2) Fluid + JindoFSx 4.4.0
3) Discussion

Speaker:
- @扬礼
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @徐之浩
- @刘志强
- @陈国旺
- @扬礼
- @眭永熙

Minutes:

1) Introduction of JindoFSx 4.4.0
2) Fluid + JindoFSx 4.4.0
3) Discussion

Video Records:
- [2022-06-23-topic](https://www.youtube.com/watch?v=3r8SGMgBm7E)

Attachments:
- [2022-06-23](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220623/20220623.pptx)

### 2022/06/09
Topic:
- 
Fluid: Dataset Abstraction and Elastic Acceleration for Cloud-native Deep Learning Training Jobs
1) Motivation
2) Challenges
3) Fluid: Design and Mechanisms
4) Evaluation
5) Contributions and Discussions

Speaker:
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @Jackie
- @xingji
- @仇伶玮
- @陈国旺
- @徐之浩
- @扬礼

Minutes:

1) Motivation
2) Challenges
3) Fluid: Design and Mechanisms
4) Evaluation
5) Contributions and Discussions

Video Records:
- [2022-06-09-topic](https://www.youtube.com/watch?v=R31zkXNYoDs)

### 2022/05/26
Topic:
- 
A Preliminary Exploration of Fluid Accelerated Big Data Query Framework on Kubernetes
1) Background technology introduction
2) Program analysis and discussion
3) Preliminary designs
4) Future planning outlook

Speaker:
- @顾荣

Attendees:
- @顾荣
- @cheyang
- @chenqiming
- @HuayiChai
- @yilun.fyl
- @仇伶玮
- @眭永熙
- @陈国旺
- @徐之浩
- @汪序
- @王书麟

Minutes:

1) Background technology introduction
2) Program analysis and discussion
3) Preliminary designs
4) Future planning outlook

Attachments:
- [2022-05-26](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220526/20220526.pptx)

Video Records:
- [2022-05-26-topic](https://www.youtube.com/watch?v=2-aekTiuJVU)


### 2022/05/12
Topic:
- 
Fluid Support Serverless Offline Task Lifecycle Management Design and Demonstration
1) Introduction
2) Design and Implementation
3) Discussion

Speaker:
- @weiwei
- @顾荣

Attendees:
- @weiwei
- @顾荣
- @晓鹏
- @chenqiming
- @HuayiChai
- @Lize Cai
- @wenxiaowang
- @鲍文杰
- @仇伶玮
- @Haipeng Dai
- @李瀚
- @眭永熙
- @陈国旺
- @徐之浩
- @汪序
- @王书麟

Minutes:

1) Introduction
2) Design and Implementation
3) Discussion

Attachments:
- [2022-05-12](https://docs.google.com/document/d/1wVHG9Gj117aJNmLQdHYF2dC65fET2ZVntVldQdVC70Q/edit?usp=sharing)

Video Records:
- [2022-05-12-topic](https://www.youtube.com/watch?v=QpJVHM8i5eQ)


### 2022/04/28
Topic:
- 
Cache Runtime Support Container Network
1) Introduction
2) Design and Implementation
3) Discussion

Speaker:
- @Ma Hao
- @顾荣

Attendees:
- @Ma Hao
- @顾荣
- @cheyang
- @HuayiChai
- @Lize Cai
- @pangshaoliang
- @wenxiaowang
- @仇伶玮
- @眭永熙
- @陈国旺
- @徐之浩

Minutes:

1) Introduction
2) Design and Implementation
3) Discussion

Attachments:
- [2022-04-28](https://docs.google.com/document/d/1zyNPOEXQEVWjPEk_uh8jmzn4OFJEkS2olRcR2J6OIGw/edit?usp=sharing)

Video Records:
- [2022-04-28-topic](https://www.youtube.com/watch?v=gSazpXXIbrs)

### 2022/04/14
Topic:
- 
Fluid practise with OpenYurt
1) Introduction to OpenYurt
2) OpenYurt + Fluid
3) Discussion

Speaker:
- @熊峰
- @顾荣

Attendees:
- @熊峰
- @顾荣
- @Haipeng Dai
- @Chuangwei Lin
- @cqm
- @HuayiChai
- @J.Z.
- @Lize Cai
- @WDE
- @wenchao
- @Yuanshun Huang
- @Yuben Qu
- @陈国旺
- @仇伶玮
- @徐之浩
- @眭永熙
- @汪序
- @沈悦

Minutes:

1) Introduction to OpenYurt
2) OpenYurt + Fluid
3) Discussion

Attachments:
- [2022-04-14](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220414/Fluid20220414.pdf)

Video Records:
- [2022-04-14-topic](https://www.youtube.com/watch?v=xCr9Ae4t3XY)

### 2022/03/31
Topic:
- 
Fluid Practise in Bilibili
1) Bilibili EasyAI
2) Alluxio Meets EasyAI
3) Best Practise
4) Alluxio Perf

Speaker:
- @Lei Li
- @顾荣

Attendees:
- @Lei Li
- @顾荣
- @纪坤宏
- @林佳南
- @眭永熙
- @汪序
- @王琪玮
- @chenyuquan
- @cheyang
- @cqm
- @Haipeng Dai
- @liuke
- @nizifan
- @仇伶玮
- @徐之浩

Minutes:

1) Bilibili EasyAI
2) Alluxio Meets EasyAI
3) Best Practise
4) Alluxio Perf

Attachments:
- [2022-03-31](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220331/Fluid20220331.pdf)

Video Records:
- [2022-03-31-topic](https://www.youtube.com/watch?v=7fiH_CL_HPs)

### 2022/03/17
Topic:
- 
Fluid 0.8 Roadmap
1) Introduction to Fluid
2) Key capability of Fluid
3) Fluid 0.8 feature plan

Speaker:
- @车漾
- @顾荣

Attendees:
- @车漾
- @顾荣
- @Baolong Mao
- @chenyuquan
- @cqm
- @Haipeng Dai
- @Huayi Chai
- @Lei Li
- @Lize
- @Ma Hao
- @smile
- @yaolongliu
- @陈国旺
- @仇伶玮
- @徐之浩

Minutes:

1) Introduction to Fluid
2) Key capability of Fluid
3) Fluid 0.8 feature plan

Attachments:
- [2022-03-17](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220317/Fluid20220317.pdf)

Video Records:
- [2022-03-17-topic](https://www.youtube.com/watch?v=4oNl5vmwwpw)

### 2022/03/03
Topic:
- 
Fluid 0.7 Release Notes
1) Release Notes
2) Discussion

Speaker:
- @徐之浩

Attendees:
- @徐之浩
- @cheyang
- @Lei Li
- @miaojianwei
- @nizifan
- @weiwei zhu
- @陈国旺
- @仇伶玮
- @眭永熙
- @扬礼
- @yaolongliu

Minutes:

1) Release Notes
2) Discussion

Video Records:
- [2022-03-03-topic](https://www.youtube.com/watch?v=8gw-cMqrmD4)

### 2022/02/16
Topic:
- 
Recent Work on Alluxio Fuse
1) New features
2) Stability Improvements
3) Performance Improvement
4) Discussion

Speaker:
- @顾荣
- @Shawn Sun

Attendees:
- @顾荣
- @Shawn Sun
- @anderson
- @Bin fan
- @chenyuquan
- @cheyang
- @Ethan Gao
- @Lei li
- @Lize
- @Ma hao
- @nizifan
- @yaolongliu
- @zhipeng.tzp
- @柴华溢
- @陈国旺
- @戴海鹏
- @李思勉
- @吕冬冬
- @宋凌逸
- @王书麟
- @谢远东
- @仇伶玮
- @徐之浩
- @杨瑞璋
- @张晓铮

Minutes:

1) New features
2) Stability Improvements
3) Performance Improvement
4) Discussion

Attachments:
- [2022-02-16](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220216/Fluid20220216.pdf)

Video Records:
- [2022-02-16-topic](https://www.youtube.com/watch?v=AAu7NJ5h_fE)

### 2022/01/20
Topic:
- 
Design Proposal for Fuse Recovery Feature
1) Background
2) Architecture design
3) Workflow design
4) Feature Demo

Speaker:
- @顾荣
- @weiwei

Attendees:
- @顾荣
- @weiwei
- @车漾
- @glove747
- @Shuoran Liu
- @shyodx
- @xuchun li
- @yaolongliu
- @戴海鹏
- @胡炜财
- @谢远东
- @nizifan
- @张妙成
- @张星基
- @仇伶玮
- @徐之浩
- @陈国旺

Minutes:

1) Background
2) Architecture design
3) Workflow design
4) Feature Demo

Attachments:
- [2022-01-20](https://docs.google.com/document/d/1QM6va08FbLr2wE31yZ_rh9-a23yn2oRuV48_M9twaTk/edit?usp=sharing)

Video Records:
- [2022-01-20-topic](https://www.youtube.com/watch?v=0YUWjJnvbBU)

### 2022/01/06
Topic:
- 
Practise with AnalyticDB
1) Background
2) Architecture design
3) Discussion

Speaker:
- @顾荣
- @道民

Attendees:
- @顾荣
- @道民
- @车漾
- @谢远东
- @nizifan
- @wanghuilong
- @张星基
- @仇伶玮
- @徐之浩
- @陈国旺

Minutes:

1) Background
2) Architecture design
3) Discussion

Attachments:
- [2022-01-06](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20220106/Fluid20220106.pdf)

Video Records:
- [2022-01-06-topic](https://www.youtube.com/watch?v=7R7KSXlT55U)

### 2021/12/23
Topic:
- 
Discussion about Fluid Agent
1) Background and goals
2) Architecture design
3) Fluid Agent Design

Speaker:
- @顾荣
- @徐之浩

Attendees:
- @顾荣
- @徐之浩
- @戴海鹏
- @扬礼
- @黎磊
- @谢远东
- @吕东东
- @仇伶玮
- @陈国旺

Minutes:

1) Background and goals
2) Architecture design
3) Fluid Agent Design

Attachments:
- [2021-12-23](https://docs.google.com/document/d/1a75k6rD_NdSOOfX41YJEdP7UF4yp852KeIHfJq2DeeA)

Video Records:
- [2021-12-23-topic](https://www.youtube.com/watch?v=9A7HG5HuZ1w)

### 2021/12/09
Topic:
- 
Fluid practise in Weibo
1) Background and Goals
2) Best practise in Weibo

Speaker:
- @顾荣
- @wutong6

Attendees:
- @顾荣
- @wutong6
- @车漾
- @扬礼
- @仇伶玮
- @谢远东
- @徐之浩
- @陈国旺

Minutes:

1) Background and Goals
2) Best practise in Weibo

Video Records:
- [2021-12-09-topic](https://www.youtube.com/watch?v=f-YtcnmoYFg)

### 2021/11/25
Topic:
- 
Support Fluid with Serverless
1) Background and Goals
2) Design and Implementation
3) Workflow

Speaker:
- @顾荣
- @黎磊

Attendees:
- @顾荣
- @黎磊
- @车漾
- @马浩
- @扬礼
- @仇伶玮
- @谢远东
- @徐之浩
- @陈国旺
- @weiwei
- @yaolongliu
- @nizifan

Minutes:

1) Background and Goals
2) Design and Implementation
3) Workflow

Attachments:
- [2021-11-25](https://docs.google.com/document/d/1og2c33Vz5lwrRp69BPfmgte6nb762Lg4nODPpVkBUAI/edit#heading=h.11qutw29y0l3)

Video Records:
- [2021-11-25-topic](https://www.youtube.com/watch?v=25KUniwVOiE)


### 2021/11/11
Topic:
- 
Add JuiceFSRuntime Engine To Fluid Backend
1) Introduction to JuiceFS
2) Design about JuiceFSRuntime
3) Demo
4) Future Work

Speaker:
- @车漾
- @吕东东

Attendees:
- @车漾
- @吕东东
- @仇伶玮
- @马浩
- @扬礼
- @徐之浩
- @陈国旺
- @weiwei
- @davies
- @nizifan
- @Changjian Gao

Minutes:

1) Introduction to JuiceFS
2) Design about JuiceFSRuntime
3) Demo
4) Future Work

Attachments:
- [2021-11-11](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20211111/Fluid20211111.pptx)

Video Records:
- [2021-11-11-topic](https://www.youtube.com/watch?v=E1eGcejOjKo)

### 2021/10/27
Topic:
- 
Plan Discussion for BigData App Integration
1) Background
2) Issues about current implementation
3) Optimization plan

Speaker:
- @顾荣
- @仇伶玮

Attendees:
- @顾荣
- @仇伶玮
- @谢远东
- @徐之浩
- @扬礼
- @马浩
- @黎磊
- @朱唯唯
- @陈国旺
- @umialpha
- @子凡

Minutes:

1) Background
2) Issues about current implementation
3) Optimization plan

Attachments:
- [2021-10-27](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20211027/Fluid20211027.pptx)

Video Records:
- [2021-10-27-topic](https://www.youtube.com/watch?v=OUkyocpCRyQ)

### 2021/10/13
Topic:
- 
Open Discussion about Fluid

Speaker:
- @顾荣


Attendees:
- @顾荣
- @扬礼
- @马浩
- @徐之浩
- @陈国旺
- @仇伶玮

Minutes:

1) Open Discussion about Fluid

Video Records:
- [2021-10-13-topic](https://www.youtube.com/watch?v=WQv54GvWUiw)

### 2021/09/23
Topic:
- 
Introduction of Fluid JindoRuntime
1) Introduction of JindoFS
2) Implementation and the feature of Fluid JindoRuntime
3) Cases about Fluid JindoRuntime

Speaker:
- @顾荣
- @扬礼

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @扬礼
- @朱唯唯
- @吕东东
- @陈国旺

Minutes:

1) Introduction of JindoFS
2) Implementation and the feature of Fluid JindoRuntime
3) Cases about Fluid JindoRuntime

Attachments:
- [2021-09-23](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210923/Fluid20210923.pptx)

Video Records:
- [2021-09-23-topic](https://www.youtube.com/watch?v=E-SC5EoAWS0)

### 2021/09/08
Topic:
- 
Fluid v0.7.0 Overview
1) Fluid Theme
2) v0.7.0 Overview
3) Feature details and 
4) System architecture
5) Discussion

Speaker:
- @顾荣
- @车漾

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @朱唯唯
- @马浩
- @吕东东
- @陈国旺
- @李思勉

Minutes:

1) Fluid Theme
2) v0.7.0 Overview
3) Feature details and 
4) System architecture
5) Discussion

Attachments:
- [2021-09-08](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210908/Fluid20210908.pdf)

Video Records:
- [2021-09-08-topic](https://www.youtube.com/watch?v=52vYpybiqtU)

### 2021/08/25
Topic:
- 
Discussion about the design of fuse lazy start and CSI Plugin refactoring
1) Current workflow of the CSI Plugin in Fluid
2) Design of refactored workflow of the CSI Plugin
3) Discussion

Speaker:
- @顾荣
- @徐之浩

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @朱唯唯
- @马浩
- @wutong6
- @周佩洁
- @陈国旺

Minutes:

1) Current workflow of the CSI Plugin in Fluid
2) Design of refactored workflow of the CSI Plugin
3) Discussion

Attachments:
- [2021-08-25](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210825/Fluid20210825.pdf)

Video Records:

- [2021-08-25-topic](https://www.youtube.com/watch?v=TVARHor35IY)


### 2021/08/11
Topic:
- 
Introduction of the important functions in Fluid v0.6
1) Pod scheduling optimization based on data awareness
2) Enhancement of the dataset manipulation(Automatic resiliency for datasets, Dynamic update of the dataset mount point)
3) Implementation and enhancement of the cache engine(Implementation of the new dataset cache engine, High availability of the dataset cache engine)
4) Discussion

Speaker:
- @顾荣

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @吕冬冬
- @cegao
- @苏锐
- @陈国旺

Minutes:

1) Pod scheduling optimization based on data awareness
2) Enhancement of the dataset manipulation(Automatic resiliency for datasets, Dynamic update of the dataset mount point)
3) Implementation and enhancement of the cache engine(Implementation of the new dataset cache engine, High availability of the dataset cache engine)
4) Discussion

Attachments:
- [2021-08-11](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210811/Fluid20210811.pdf)

Video Records:

- [2021-08-11-topic](https://www.youtube.com/watch?v=ngmlK6-PWus)

### 2021/07/28
Topic:
- 
Optimize pod scheduling through fluid
1) The background of the topic
2) Existing problems
3) Architecture and function
4) Show a demo

Speaker:
- @顾荣
- @仇伶玮

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @吕冬冬
- @马浩
- @L-Shen
- @陈国旺
- @李思勉

Minutes:

1) The background of the topic
2) Existing problems
3) Architecture and function
4) Show a demo

Attachments:
- [2021-07-28](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210728/Fluid20210728.pptx)

Video Records:

- [2021-07-28-topic](https://www.youtube.com/watch?v=X1IOaOj0KqA)

### 2021/07/14
Topic:
- 
Fluid-Elastic Dataset for Kubernetes
1) Why Fluid
2) What's Fluid
3) Fluid Architecture
4) Roadmap

Speaker:
- @顾荣
- @车漾

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @周佩洁
- @尹文兵
- @陈国旺
- @李思勉

Minutes:

1) Why Fluid
2) What's Fluid
3) Fluid Architecture
4) Roadmap

Attachments:
- [Fluid_Roadmap](https://github.com/fluid-cloudnative/community/wiki/meeting-note/20210714/Fluid_RoadmapV0.3-new.pdf)

Video Records:

- [2021-07-14-topic](https://www.youtube.com/watch?v=hDKmIP-BpXc)
### 2021/06/30
Topic:
- 
 1) Self-introduction
 2) Add Tencent GooseFS Runtime Proposal
 3) Question and answer
 4) Show a demo

Speaker:
- @顾荣
- @谢远东

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @Changjian Gao
- @马浩
- @wei wei
- @陈国旺
- @李思勉

Minutes:
- Self-introduction 
- Add Tencent GooseFS Runtime Proposal
- Question and answer
- Show a demo

Video Records:

- [2021-06-30-topic](https://www.youtube.com/watch?v=_GI6uHdeXTI)


### 2021/06/16
Topic:
- 
 1) Self-introduction
 2) The introduction of the project background, goal, governance model, and the plan
 3) Question and answer

Speaker:
- @顾荣

Attendees:
- @顾荣
- @车漾
- @谢远东
- @徐之浩
- @仇伶玮
- @周佩洁
- @马浩
- @Ni Wang
- @刘留
- @陈国旺
- @李思勉

Minutes:
- Self-introduction 
- The introduction of the project background, goal, governance model, and the plan
- Question and answer


Video Records:

- [2021-06-16-topic](https://www.youtube.com/watch?v=2pj8lKlWPQo)
