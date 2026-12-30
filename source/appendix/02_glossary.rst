术语表
======

本书涉及的术语按英文字母顺序排列。Git 的 "tag" 与 GitHub 的 "label" 中文都叫"标签"，实际含义不同，条目中分别说明。

.. glossary::
   :sorted:

   Action
      GitHub Actions 中的可复用操作单元，在 step 里通过 ``uses`` 调用，例如 ``actions/checkout``。

   Artifact
      工作流运行结束后保留下来的文件，如构建产物、测试报告，用 ``actions/upload-artifact`` 上传、``gh run download`` 取回。

   Blame
      逐行追溯文件每个部分的最后修改者与提交。排查历史问题时常用：``git blame 文件名``。

   Blob
      Git 内部对象之一，表示文件内容本身。Git 用 blob、tree、commit 三类对象组成整个版本历史。

   Branch
      分支，独立的开发线。分支在 Git 里只是一个指向某个提交的可移动指针，创建分支的开销接近零。

   Cherry-pick
      把某个提交单独拣选到当前分支：``git cherry-pick <SHA>``。常用于把修复从开发分支搬到发布分支。

   Checkout
      检出，切换分支或恢复文件到某个版本。``git switch`` 是 Git 2.23 之后切换分支的推荐命令。

   CI/CD
      持续集成与持续部署。CI 在每次改动后自动构建和测试，CD 在通过检查后自动交付或部署。

   Clone
      克隆，把远程仓库完整复制到本地，包含全部历史：``git clone <URL>``。

   CODEOWNERS
      仓库根目录或 ``.github/`` 下的配置文件，按路径指定审查者。只负责自动请求审查，是否强制审批由分支保护或 Rulesets 决定。

   Commit
      提交，一次代码变更的快照。每个提交包含作者、时间、说明、父提交引用与文件树。

   Commit SHA
      提交的唯一哈希值，SHA-1 或 SHA-256，如 ``a1b2c3d``。前七位通常够用，全仓库唯一。

   Dependabot
      GitHub 的依赖更新机器人，自动发起 PR 升级存在漏洞或过旧的依赖。

   Deploy Key
      部署密钥，绑定到单个仓库的 SSH 密钥，通常用于服务器拉取代码，权限只限该仓库。

   Discussions
      讨论区，适合开放话题、问答与公告。与 Issue 的区别是它没有"待处理/已解决"的状态语义。

   Draft Pull Request
      草稿 PR，标记为未完成，不触发审查请求，也不能合并。适合提前展示思路、收集早期反馈。

   Environment
      Actions 中的部署环境，可绑定保护规则（如必须人工批准）与专属 secret，常用于生产发布。

   Fast-forward
      快进合并。当目标分支没有新提交时，合并只是把指针前移，不产生新的合并提交。

   Fetch
      抓取，把远程更新下载到本地但不改动工作区：``git fetch``。它比 ``git pull`` 安全，因为不会自动合并。

   Fork
      复制别人的仓库到自己的账户。开源贡献的标准起点，写权限只在自己的副本上。

   Gist
      GitHub 的轻量代码片段服务，适合贴日志、配置、单文件示例。支持私有与公开两种。

   HEAD
      当前所在提交的指针。``HEAD~1`` 表示上一个提交，``HEAD^`` 同样含义。

   Index
      暂存区，``git add`` 把改动放进来，``git commit`` 才把暂存区写成一个提交。Git 的三区模型（工作区、暂存区、仓库）由此而来。

   Issue
      问题单，用于跟踪 Bug、功能建议与任务。可打标签、指派、加入里程碑、关联 PR。

   Job
      Actions 中的作业，由多个 step 组成，默认与其他 job 并行执行，通过 ``needs`` 声明依赖。

   Label
      GitHub 的标签，贴在 Issue 与 PR 上做分类。与 Git 的 tag 是两回事。

   LFS
      Large File Storage，Git 的大文件扩展。把大文件存到独立服务器，仓库里只保留指针。

   Main
      当前 GitHub 默认分支的通用名称，取代了早期的 ``master``。

   Merge
      合并，把一条分支的提交并入另一条。默认产生合并提交，可用 ``--ff-only`` 或 ``--squash`` 改变行为。

   Merge Conflict
      合并冲突。两个分支修改了同一处代码时 Git 无法自动决定保留哪个，需要人工编辑后重新提交。

   Milestone
      里程碑，把 Issue 按阶段目标归组，显示完成百分比与截止日期。

   OIDC
      OpenID Connect。Actions 用它换取云平台的临时凭证，替代长期保存在 secret 里的静态密钥。

   Organization
      组织，多个仓库与成员的统一管理单元，支持团队分组、统一计费和细粒度权限。

   Origin
      克隆时自动创建的默认远程名，指向你克隆的那个仓库。

   PAT
      个人访问令牌（Personal Access Token）。用令牌代替密码做 API 与 Git 认证，可限定权限范围与有效期。

   Pull Request
      拉取请求，请求把某条分支的改动合并进目标分支。集成了审查、讨论、CI 检查与合并控制。

   Rebase
      变基，把一串提交重新应用到另一个基点之上，得到线性历史。改写提交历史，不要对已推送的公共分支使用。

   Reflog
      引用日志，记录 HEAD 与分支指针的每一次移动：``git reflog``。误删分支或 reset 之后，靠它找回提交。

   Release
      发布，绑定到一个 Git tag，附带说明与可下载的附件，是面向使用者的版本分发入口。

   Remote
      远程仓库的别名，如 ``origin``、``upstream``。``git remote -v`` 可查看全部。

   Repository
      仓库，存储项目代码与完整版本历史的地方。GitHub 上的仓库还附带 Issue、Actions、权限等平台能力。

   Ruleset
      规则集，GitHub 现行分支与标签保护机制，可作用于多个分支、支持绕过名单，取代了旧的分支保护设置。

   Runner
      运行器，执行 Actions 作业的机器。GitHub 托管运行器按分钟计费，也可自托管。

   Secret
      Actions 与仓库设置中的加密变量，日志中自动脱敏。用于存放令牌、密钥等敏感信息。

   Squash
      压缩合并，把 PR 里的多个提交压成一个再合入目标分支，适合希望主分支历史整洁的团队。

   Stash
      贮藏，临时收起未提交的改动：``git stash``。切换分支前清理工作区的常用手段。

   Step
      Actions 中的步骤，job 的最小执行单元，可以是运行命令（``run``）或调用 Action（``uses``）。

   Tag
      Git 的标签，指向某个提交的固定引用，如 ``v1.0.0``。与 GitHub 的 label 不同，tag 属于 Git 本身。

   Team
      团队，组织内的一组成员，可整体授予仓库权限，支持嵌套继承。

   Upstream
      上游仓库。Fork 工作流里，``upstream`` 指原始仓库，``origin`` 指自己的 Fork。

   Workflow
      工作流，由 ``.github/workflows/`` 下的 YAML 文件定义的一整套自动化流程，包含触发条件与若干 job。

   Working Tree
      工作区，磁盘上你正在编辑的文件。三者关系是：工作区 → ``git add`` → 暂存区 → ``git commit`` → 仓库。
