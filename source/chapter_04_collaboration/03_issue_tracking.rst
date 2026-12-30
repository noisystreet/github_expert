Issue 跟踪
==========

上一节我们学习了 Fork 工作流——如何向开源项目贡献代码。但开源参与不止于提交代码。Issue 是另一种重要参与方式：报告 Bug、提出建议、参与讨论。

Issue 不仅是问题跟踪工具，更是项目的沟通中心。理解如何创建有效的 Issue、如何管理 Issue，能提高协作效率。

Issue 的本质
------------

Issue 是 GitHub 的问题跟踪系统。它记录项目中的问题、任务、讨论，让团队和社区协作。

Issue 可以用于：

- **Bug 报告**：发现问题，报告给维护者
- **功能建议**：提出新功能想法
- **任务分配**：分配开发任务给团队成员
- **技术讨论**：讨论设计方案、实现方法
- **问答交流**：用户提问，维护者解答

Issue 与邮件的区别：

- Issue 是公开的，所有人可见
- Issue 可关联代码、PR、其他 Issue
- Issue 有状态（Open/Closed），追踪进度
- Issue 可添加标签、里程碑，分类管理

一个有效的 Issue 能节省维护者的时间，加速问题解决。一个无效的 Issue 会浪费时间，可能被忽略或关闭。

创建有效的 Issue
----------------

**Bug 报告的要素**

报告 Bug 时，Issue 应该包含：

- **标题**：简洁描述问题，如 "Login fails when password contains special characters"
- **描述**：详细说明问题现象
- **复现步骤**：如何触发 Bug（最关键）
- **预期行为**：应该发生什么
- **实际行为**：实际发生了什么
- **环境信息**：操作系统、浏览器、版本号
- **截图或日志**：辅助说明问题

一个 Bug 报告示例：

::

   ## Bug 描述
   
   登录时密码包含特殊字符（如 `!@#$`）会失败，提示 "Invalid credentials"。
   
   ## 复现步骤
   
   1. 打开登录页面 https://example.com/login
   2. 输入用户名：testuser
   3. 输入密码：test!@#$
   4. 点击登录按钮
   
   ## 预期行为
   
   登录成功，跳转到主页。
   
   ## 实际行为
   
   登录失败，提示 "Invalid credentials"。
   
   ## 环境
   
   - 操作系统：macOS 12.0
   - 浏览器：Chrome 108
   - 应用版本：v2.1.0
   
   ## 日志
   
   ```
   ERROR: Password validation failed
   Reason: Invalid character at position 5
   ```

这个 Issue 清晰地描述了问题，维护者可以按步骤复现，定位 Bug。

**功能建议的要素**

提出功能建议时，Issue 应该包含：

- **标题**：简洁描述功能，如 "Add dark mode support"
- **背景**：为什么需要这个功能
- **建议方案**：具体如何实现（可选）
- **替代方案**：其他可能的实现（可选）
- **影响范围**：会影响哪些现有功能

一个功能建议示例：

::

   ## 功能建议
   
   添加深色模式（Dark Mode）支持。
   
   ## 背景
   
   很多用户在夜间使用应用，白色背景刺眼。主流应用（如 Slack、VS Code）都已支持深色模式。
   
   ## 建议方案
   
   在设置页面添加主题切换选项：
   - Light（默认）
   - Dark
   - System（跟随系统）
   
   使用 CSS 变量实现主题切换，避免重复样式。
   
   ## 影响范围
   
   需要更新所有页面的样式，工作量较大。

这个 Issue 不仅提出了需求，还提供了实现建议，维护者更容易评估。

**Issue 模板**

GitHub 支持 Issue 模板，规范化 Issue 内容。在仓库创建 ``.github/ISSUE_TEMPLATE/`` 目录，添加模板文件：

- ``bug_report.md``：Bug 报告模板
- ``feature_request.md``：功能建议模板
- ``custom.md``：自定义模板

创建 Issue 时，GitHub 会提示选择模板，模板内容自动填充到 Issue 描述框。

一个 Bug 报告模板示例：

::

   ---
   name: Bug report
   about: Report a bug
   ---
   
   ## Bug 描述
   
   [简要描述问题]
   
   ## 复现步骤
   
   1. [步骤 1]
   2. [步骤 2]
   3. [步骤 3]
   
   ## 预期行为
   
   [应该发生什么]
   
   ## 实际行为
   
   [实际发生了什么]
   
   ## 环境
   
   - 操作系统：[如 macOS 12.0]
   - 浏览器：[如 Chrome 108]
   - 版本：[如 v2.1.0]
   
   ## 日志/截图
   
   [如有]

使用模板确保每个 Issue 都包含必要信息，减少无效 Issue。

front matter 里的四行元信息各有用途，最容易被漏掉：``name`` 决定模板在列表里的显示名，``about`` 是它下面的一行说明，``title`` 预填标题前缀，``labels`` 会在创建时自动打上标签、``assignees`` 自动指派。少写 ``labels``，模板就只是个空壳，分类还得人工补一遍。

**Issue 表单：比 Markdown 模板更硬的办法**

Markdown 模板有个绕不过去的缺陷：用户可以把必填项删掉、可以写"同上"、可以贴一整屏日志，模板约束不了任何人。GitHub 后来推出 Issue Forms，用 YAML 描述字段，渲染成真正的表单控件，必填项不填就无法提交。

.. code-block:: yaml

   # .github/ISSUE_TEMPLATE/bug_report.yml
   name: Bug 报告
   description: 报告一个可以复现的问题
   title: "[Bug] "
   labels: ["bug", "needs-triage"]
   body:
     - type: markdown
       attributes:
         value: |
           提交前请先搜索已有 Issue，重复报告会被关闭。

     - type: textarea
       id: steps
       attributes:
         label: 复现步骤
         description: 请写出能让维护者复现问题的完整步骤
         placeholder: |
           1. 打开设置页
           2. 点击导出
           3. 页面白屏
       validations:
         required: true

     - type: textarea
       id: expected
       attributes:
         label: 预期行为
       validations:
         required: true

     - type: input
       id: version
       attributes:
         label: 应用版本
         placeholder: v2.1.0
       validations:
         required: true

     - type: dropdown
       id: os
       attributes:
         label: 操作系统
         options:
           - macOS
           - Windows
           - Linux
       validations:
         required: true

     - type: checkboxes
       id: precheck
       attributes:
         label: 提交前确认
         options:
           - label: 我已搜索过现有 Issue
             required: true

字段类型怎么选，直接决定表单收集到的信息质量：

.. list-table:: Issue Forms 常用字段类型
   :widths: 18 82
   :header-rows: 1

   * - 类型
     - 适用场景
   * - ``markdown``
     - 静态说明文字，不收集输入，用来写提交须知
   * - ``input``
     - 单行文本，适合版本号、链接
   * - ``textarea``
     - 多行文本，适合复现步骤与日志；配合 ``render`` 参数还能给内容加语法高亮
   * - ``dropdown``
     - 从固定选项里单选，适合操作系统、严重程度
   * - ``checkboxes``
     - 多选确认项，适合"我已阅读贡献指南"这类前置条件

``validations: required: true`` 是表单与 Markdown 模板的本质差异：前者在提交入口就把不完整的报告拦下来，后者只是礼貌地提醒。

**模板选择页本身的配置**

``.github/ISSUE_TEMPLATE/config.yml`` 控制的是"选择模板"这个页面，而不是某个模板：

.. code-block:: yaml

   blank_issues_enabled: false
   contact_links:
     - name: 使用问题请到 Discussions
       url: https://github.com/acme-inc/web-app/discussions
       about: 本仓库只处理可复现的 Bug 与功能建议

``blank_issues_enabled: false`` 会关掉 "Open a blank issue" 这个入口。这一行看似不起眼，实际能过滤掉大量没头没尾的提问——用户必须走表单，至少得把必填项填完。

Issue 的管理
------------

项目可能有大量 Issue，需要有效管理。

**标签分类**

标签帮助分类 Issue。GitHub 默认提供一些标签：

- ``bug``：Bug 报告
- ``documentation``：文档相关
- ``enhancement``：功能增强
- ``good first issue``：适合新手
- ``help wanted``：需要帮助

可以根据项目需求创建自定义标签：

- 类型：feature、bug、refactor、docs
- 优先级：priority-high、priority-medium、priority-low
- 状态：in-progress、blocked、ready-for-review
- 范围：frontend、backend、testing、security

标签使用原则：

- 每个 Issue 至少一个标签
- 标签名称清晰，颜色区分明显
- 标签数量适中，太多会难以选择

**里程碑追踪**

里程碑标记阶段性目标。比如 "v1.0 Release"、"Q1 Tasks"。

创建里程碑：Issue 页面 → "Milestones" → "New milestone"。填写标题、描述、截止日期。

把 Issue 添加到里程碑：Issue 页面右侧 "Milestone" 选择框。

里程碑的作用：

- 规划目标：把 v1.0 要完成的 Issue 添加到里程碑
- 追踪进度：里程碑显示完成百分比
- 激励团队：明确的截止日期增加紧迫感

**Issue 分配**

Issue 可以分配给团队成员。Issue 页面右侧 "Assignees" 选择框。

分配原则：

- Bug 报告分配给相关模块的负责人
- 功能建议分配给负责开发的成员
- 不确定的 Issue 先不分配，讨论后再分配

**用命令行管理 Issue**

单个 Issue 在网页里处理最方便，成批操作交给 ``gh`` 快得多：

.. code-block:: bash

   # 只看带 bug 标签、还没人认领的 Issue
   gh issue list --search "is:open label:bug no:assignee"

   # 用搜索语法筛选：所有无人负责、按创建时间正序排列的 open Issue
   gh issue list --search "is:open no:assignee sort:created-asc"

   # 批量给前 10 个 bug Issue 加上 needs-triage 标签
   gh issue list --search "is:open label:bug" --limit 10 \
     --json number --jq '.[].number' \
     | xargs -I{} gh issue edit {} --add-label needs-triage

``--search`` 用的是 GitHub 的搜索语法，比一堆 ``--label``、``--author`` 参数组合起来灵活得多。比如要找出"一周内没人动过的 open Issue"：

.. code-block:: bash

   gh issue list --search "is:open updated:<$(date -d '7 days ago' +%Y-%m-%d)"

这句在 Linux 的 GNU date 下有效，macOS 的 BSD date 得写成 ``date -v-7d``。跨平台脚本里最好把日期先算进变量，省得两边语法打架。

**Issue 关闭**

Issue 有两种状态：Open（待处理）和 Closed（已处理），中间还会经历讨论、打标签、指派等环节。把整个流转画出来，就能看清哪些操作是可逆的：

.. mermaid::

   stateDiagram-v2
       [*] --> Open: 创建 Issue
       Open --> Open: 讨论 / 打标签 / 指派 / 加入里程碑
       Open --> Closed: 修复完成（completed）
       Open --> Closed: 不予处理（not planned）
       Closed --> Open: 重新打开
       Closed --> [*]

关闭 Issue 的情况：

- Bug 已修复（提交 PR 时写 "Fixes #123"，PR 合并后 Issue 自动关闭）
- 功能已实现
- Issue 无效（重复报告、无法复现）
- 功能建议被拒绝

关闭时 GitHub 要求选一个原因：**completed** 或 **not planned**。前者表示"做完了"，后者表示"不打算做"。这个区分不是装饰——它会影响仓库的 Issue 完成率统计，也会影响用 ``is:unplanned`` 搜索时能否筛出被搁置的需求。

关闭 Issue 时可以添加评论，说明关闭原因。哪怕结论是"不做"，也值得写一句为什么，下一个人遇到同样问题时就不用重新提案一遍。

注意 Closed 不是终点。Issue 可以随时重新打开，也可以被转移到另一个仓库（Transfer）。这一点和 PR 不同：PR 一旦关闭再打开，审查记录会变得混乱，而 Issue 的讨论记录完整保留。

Issue 与代码的关联
------------------

Issue 可以关联 PR、提交、其他 Issue。

**自动关闭 Issue**

PR 描述里写一行关键字，合并后 Issue 就会自动关闭：

.. code-block:: text

   Fixes #123

可用的关键字不止一个。GitHub 识别下面任意一种写法加编号：

.. list-table::
   :widths: 38 62
   :header-rows: 1

   * - 写法
     - 效果
   * - ``Fixes #123``
     - 合并后关闭 Issue #123
   * - ``Closes #123``
     - 同上，最常用
   * - ``Resolves #123``
     - 同上
   * - ``Fixes owner/repo#123``
     - 关闭其他仓库的 Issue，需要相应权限
   * - ``Related to #123``
     - 只建立引用关系，不关闭

关键字不区分大小写，但必须和编号同时出现。写在 PR 描述或 commit message 里都有效，写在 PR 标题里则无效——这一条只有试过的人才知道。

**Issue 引用**

在 Issue 或 PR 中引用其他 Issue：

::

   Related to #456, we need to handle the case when...

点击 Issue 编号（如 #123）会跳转到对应 Issue。这方便跨 Issue 讨论。

**代码链接**

在 Issue 中引用代码片段：

::

   This bug is caused by the code at:
   
   https://github.com/owner/project/blob/main/src/auth.py#L45

GitHub 会显示代码片段，帮助定位问题。

Issue 的讨论
------------

Issue 不只是问题记录，也是讨论平台。

**评论交流**

Issue 页面下方有评论框，可以发表意见：

- 维护者可以回应问题
- 用户可以补充信息
- 开发者可以讨论方案

评论会通知相关人员，形成对话。

**投票功能**

GitHub 支持 Issue 投票（使用表情反应）：

- 👍：支持这个功能建议
- 👎：反对这个功能建议
- 🎉：庆祝 Issue 解决

投票帮助维护者判断 Issue 的重要性。功能建议收到很多 👍，说明用户需求强烈。

**避免无效讨论**

Issue 讨论应该聚焦问题，避免：

- 偏离主题的讨论（另开 Issue）
- 情绪化争论（保持友善）
- 重复信息（精简表达）

如果讨论过长，维护者可以总结结论，关闭讨论。

**把讨论升级或迁移**

Issue 热到一定程度，往往需要更进一步的处理。GitHub 提供了几个动作，各有适用场景：

- **Convert to discussion**：把 Issue 转成 Discussions 里的讨论帖。适合既不构成 Bug、也不是具体功能需求，而是开放式话题的情况。转换后原 Issue 关闭，评论完整迁移，但链接会变成新的讨论地址。
- **Transfer issue**：转移到更合适的仓库。跨仓库的项目经常遇到用户报错了地方，转移比让他重开一个省事得多。
- **Pin issue**：置顶到 Issue 列表顶部。适合"常见问题""已知问题汇总"这类需要长期可见的条目。
- **Lock conversation**：锁定评论。只在讨论已经失控时使用——锁了之后任何人都不能再回复，包括你自己。

这几个动作要么不可逆、要么会让链接失效，动手前先想想有没有更轻的替代方案，比如加个标签、改个标题、或者写一条总结性评论。

Issue 的最佳实践
----------------

**先搜索再创建**

创建 Issue 前先搜索是否已有类似 Issue：

- 搜索关键词
- 查看标签分类
- 检查 Closed Issue

如果已有相同 Issue，不要重复创建。可以在已有 Issue 下补充信息。

**标题简洁明确**

标题应该概括 Issue 内容：

- 差："登录有问题"
- 好："登录失败，密码包含特殊字符时报错"

好的标题让人一眼了解问题。

**描述详细但不冗余**

描述应该包含必要信息，但不啰嗦：

- Bug 报告：复现步骤最重要
- 功能建议：背景和建议最重要

不要写无关信息（如个人故事）。

**及时回应**

创建 Issue 后，关注维护者的回应：

- 维护者可能要求更多信息，及时补充
- 维护者可能提出方案，参与讨论

长时间不回应的 Issue 可能被关闭。

**尊重维护者**

维护者可能拒绝你的 Issue。不要抱怨：

- Bug 无法复现：可能需要更多信息
- 功能建议被拒绝：可能不符合项目方向

感谢维护者的时间，继续寻找其他贡献机会。

用 Issue 驱动项目进展
---------------------

Issue 不仅是问题记录，还可以驱动项目进展。

**Issue 作为任务清单**

团队可以把 Issue 作为任务清单：

- 每个开发任务创建 Issue
- Issue 分配给开发者
- 完成任务后关闭 Issue

这种方式让任务透明，进度可见。

**Issue 作为规划工具**

里程碑和标签帮助规划：

- 把 v1.0 的 Issue 添加到 "v1.0 Release" 里程碑
- 高优先级 Issue 标记 "priority-high"
- 新手任务标记 "good first issue"

Issue 成了项目规划的载体。

**Issue 作为沟通中心**

Issue 讨论功能让团队协作：

- 讨论设计方案
- 分享技术问题
- 协调开发进度

公开的 Issue 让所有人参与，透明协作。

总结
----

本章我们学习了协作开发的三个方面：

1. 团队管理：组织协作、权限分配、项目管理工具
2. Fork 与贡献：开源贡献流程、Fork 同步、合并冲突
3. Issue 跟踪：有效 Issue、Issue 管理、Issue 与代码关联

这三者构成完整的协作体系：内部团队管理、外部开源贡献、问题跟踪讨论。

下一章我们会学习高级技巧——GitHub CLI、GitHub API、安全最佳实践，让协作更高效。