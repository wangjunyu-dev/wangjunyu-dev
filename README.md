# 王俊宇

软件工程 2025 级（大二），豫章师范学院。校创新创业中心信息化部部长。

说实话，我起步很晚。大一上才第一次打开 Visual Studio，装环境装了三个小时，`scanf` 少个 `&` 查了一晚上。现在也谈不上多厉害，写的东西里有一半回头看都想重写。

但我坐得住。认准一件事能坐一天，这是高三练出来的。

这里放的是我真写过的东西，包括写得烂的。按时间排，从大一到现在。

---

## 一、创新创业中心管理系统

**2026.11 – 现在 · Spring Boot + MyBatis + MySQL**

当上部长之后才发现，部门的报名、成员、活动全靠微信群和 Excel，一个人问三个群，问三遍还不一定对得上。

先做的不是代码，是页面。手写了四期 HTML 原型，一版一版往上加字段：一期只有成员名单和活动登记两张表，二期加侧边导航和卡片，三期开始做数据看板、筛选、状态标签，四期才把仪表盘/成员/活动/报名/统计这套信息架构定下来。四期原型拿去跟几个部门对字段名，对了两周，改掉一批叫法不一样的东西。

后端是 Spring Boot + MyBatis + MySQL。权限按角色分（部长/干事/普通成员），数据库单独拆了一个权限库出来，用触发器和存储过程管状态流转。

卡得最狠的地方是权限。第一版判断写在每个 Controller 里，改一条规则要动十几个文件，还漏。后来抽到拦截器才消停。分页全是手写 `limit`，翻到后面 `count` 慢得离谱，这个到现在也没换成分页插件。

线上还在跑。

仓库：[cxcy-center-system](https://github.com/wangjunyu-dev/cxcy-center-system)（脱敏展示版）· 原型：[cxcy-ui-prototypes](https://github.com/wangjunyu-dev/cxcy-ui-prototypes) · [线上演示](http://124.222.69.201/api/index.html)

## 二、数字分身（本地 RAG）

**2026.06 – 12 · Python + Ollama + 向量检索**

我的东西散在五六个平台上：微信、QQ、抖音、豆包、DeepSeek、相册。想搜一句"我去年这时候怎么想的"，搜不到。

所以做了这个。Python 采集完统一归一成 JSONL，分块、打标签（来源/时间/类型），embedding 用本机 Ollama 跑，检索 top-k 拼进 prompt 给本地模型回答。索引做成增量的——每天只补新块，不然全量重建要跑很久。

卡在两处。一是分块，按字数硬切，把一段完整的话切成两半，检索出来前言不搭后语；二是没有重排，召回的东西经常不对，只能人工看结果一个个调参数。

现在语料 2400 多块、66 万字。所有数据不出本机，这点我从一开始就没让过步。

仓库：[digital-twin-local-rag](https://github.com/wangjunyu-dev/digital-twin-local-rag)（只有管线代码，语料是别人的聊天记录，不公开）

## 三、数据结构课设三套

**2026.06 · Python + Tkinter / PySide6 + 本地模型**

课设要求三套，我没按"三套同一个东西换皮"糊过去。

第一套是学生数据查询系统：Tkinter 加 CSV 当数据源，做了高分屏 DPI 适配（不然界面糊），最后 PyInstaller 打包成 exe。

第二套是报告评语批量生成：读一个文件夹里的 docx 实验报告，调本地 Ollama（qwen2:1.5b）批量生成评语，再写回文档。那是我第一次把大模型接进自己的程序里，之前只是当聊天工具用。

第三套是个简易 Python IDE：PySide6 写的，左边文件树，中间编辑器带语法高亮（自己写的 QSyntaxHighlighter），下面终端用 QProcess 跑代码，内置了一个 embed 版 Python 免装环境，右边还挂了个 AI 问答面板。

三套都是一个人写完的，那两周基本没睡好。现在回头看，第二套和第三套里的东西比第一套有意思得多——第一套只能证明我会用 Tkinter。

这三套的代码在私有仓库里（里面有学号、姓名、交上去的实验报告原件），技术和踩坑记在 [private-projects.md](https://github.com/wangjunyu-dev/learning-journey/blob/main/private-projects.md)。

## 四、雷霆战机

**2026.06.24 · 单文件 HTML + Canvas，2922 行**

写课设写到烦的那天晚上，想做个能玩的东西。

一个 HTML 文件，没有框架没有构建，双击就能玩。玩家飞机、三种敌机、子弹、爆炸、血条、暂停、本地最高分。全部手写，包括碰撞检测和帧循环。

问题也很明显：子弹每帧 `new` 一个对象，玩到后面帧率掉到十几；碰撞是最粗的矩形重叠，边角会误判。

后来没改。但那是第一次做出"能玩"的东西，跟我之前写的所有控制台程序都不一样。

仓库：[thunder-fighter](https://github.com/wangjunyu-dev/thunder-fighter)

## 五、Qt CSV 阅读器

**2026.05 · C++ + Qt6 + CMake**

第一次从黑框跳到窗口。`QObject`、信号槽、`CMakeLists.txt` 全是现学的，`connect` 写错不会报错，只会没反应——查了一晚上才知道是参数类型没对上。

功能很简单：打开 CSV，按行列塞进 `QTableWidget`，处理引号和转义。

用 `QTableWidget` 直接塞数据，几千行就开始卡。正经做法是 `QAbstractTableModel` 加视图，这个我后来才知道。

仓库：[qt-csv-viewer](https://github.com/wangjunyu-dev/qt-csv-viewer)

## 六、校园身份权限库

**2026.11 – 12 · MySQL**

中心系统的权限越写越乱，干脆把库设计单独拉出来重做一遍。

用户/角色/权限/资源四张主表加关联表，触发器管状态流转，存储过程做批量授权，另外写了十几个典型查询（查某人有什么权限、查某个资源谁能看）。

第一版索引只建了主键和外键，一慢才发现问题：索引得按查询模式建，不是按"看起来该有的字段"建。外键还指错过主表。

仓库：[campus-iam-db](https://github.com/wangjunyu-dev/campus-iam-db)

## 七、员工管理系统

**2026.秋 · Java Swing + JDBC + MySQL**

Java 课的进阶作业，照着"能真用"的标准写的：三级权限（管理员/人事/普通员工）、分页加多条件组合查询、TXT 批量导入导出、22 项冒烟测试。界面是 Swing 手拖的，没有布局框架，改一个字段就得挪一排控件——这也是我后来不太想碰 Swing 的原因。

仓库：[employee-management-system](https://github.com/wangjunyu-dev/employee-management-system)

## 八、期末刷题页

**2026.12 · HTML + 原生 JS**

期末前给自己和同学做的。计算机组成、数据库、Java 三套，题目按考点分组，每题能点开看讲解和易错点，手机上也能刷。

题库是直接写在 HTML 里的，这是偷懒。正确做法是抽成 JSON 再加渲染层，改一道题不用动三个文件。

仓库：[exam-review](https://github.com/wangjunyu-dev/exam-review)

---

## 看不见的那部分

作业仓库（C 语言、数据结构、Java 课）都设成私有了。原因很实在：文件名和文档正文里有学号和真实姓名，实验报告是交给学校的原件，公开对招聘方也没增量信息。

但"代码不公开"和"说不清自己干了什么"是两回事。所以单独写了一页，逐个说明这些项目做了什么、卡在哪、怎么解决的：

→ [私有项目的技术说明](https://github.com/wangjunyu-dev/learning-journey/blob/main/private-projects.md)
→ [编程成长轨迹](https://github.com/wangjunyu-dev/learning-journey)（按时间排的六个阶段，附文件时间戳证据）

## 技术栈

用得比较顺的：C、Python、Java、MySQL、HTML/CSS/JS（原生）、Git

能做东西但不吹的：Spring Boot + MyBatis、Qt/C++、Tkinter、PySide6

在学的：向量检索与 RAG（自己在搭）、数据库设计

## 现在

- 在补数据库和计组的漏洞，期末前把两门的基础题过一遍
- 报了 CMC 数学竞赛（非数学 A 类），八周计划，每周 12–15 小时，目标省三
- 英语是硬伤，在补

## 一点实话

身高体重不理想、第一学历是普通本科、英语不行，这几件改不了。能改的是代码和项目，所以这一年半基本都花在这上面。

我做的事没什么天赋成分，就是坐得住、肯把一个问题拆到能动手为止。

## 找到我

GitHub：[@wangjunyu-dev](https://github.com/wangjunyu-dev) · Gitee：[@qwer4126](https://gitee.com/qwer4126)

两个平台内容一致，随便哪个都能看。有问题开 issue，我会回。
