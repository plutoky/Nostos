# Git / GitHub 团队协作说明


## 1. 仓库里分别放什么

- `design/`：策划文档、剧情、任务、词库、关卡设计
- `client/`：客户端代码、界面、场景、玩法脚本
- `ai/`：AI 提示词、数据集、评测、模型配置
- `server/`：后端接口、数据库、迁移脚本、服务代码
- `art/`：原画、角色、场景、UI、动画、特效、音频
- `shared/`：公共配置、共享数据、统一格式
- `tools/`：工具脚本

如果不确定放哪，先放对应职责目录下，再在群里问负责人。

## 2. 每个人怎么上传内容

### 策划

- 文档放 `design/`
- 建议按子目录细分：
- `design/narrative/`：世界观、剧情、多线叙事
- `design/puzzles/`：语义解谜规则
- `design/vocabulary/`：词库、题库、语法点
- `design/dialogue/`：对白、任务文本
- `design/levels/`：关卡流程
- `design/localization/`：本地化文案

### 客户端

- 代码和资源放 `client/`
- 建议按子目录细分：
- `client/scenes/`：场景
- `client/scripts/`：逻辑代码
- `client/ui/`：界面
- `client/systems/`：系统模块
- `client/assets/`：客户端资源

### AI

- 提示词、评测、数据放 `ai/`
- 建议按子目录细分：
- `ai/prompts/`
- `ai/datasets/`
- `ai/models/`
- `ai/eval/`
- `ai/pipelines/`

### 后端 / 数据库

- 代码和数据库设计放 `server/`
- 建议按子目录细分：
- `server/api/`
- `server/db/`
- `server/migrations/`
- `server/services/`

### 美术

- 资源放 `art/`
- 建议按子目录细分：
- `art/concept/`
- `art/characters/`
- `art/environments/`
- `art/ui/`
- `art/animation/`
- `art/effects/`
- `art/sound/`

## 3. 上传内容的标准流程

1. 先从 GitHub 把仓库拉到本地
2. 新建自己的分支
3. 在对应目录里放文件
4. 本地检查无误后提交
5. 推送到远端
6. 发 Pull Request
7. 等审核通过后再合并

示例：

```bash
git checkout -b feature/dialogue-update
git add .
git commit -m "docs(design): update dialogue draft"
git push -u origin feature/dialogue-update
```

## 4. 如果你用 GitHub Desktop

1. 打开仓库
2. 选择 `Current Branch` 新建分支
3. 把文件复制到对应目录
4. 填写提交说明
5. 点击 `Commit to ...`
6. 点击 `Push origin`
7. 去 GitHub 网页发 PR

## 5. 提交信息怎么写

建议格式：

```text
type(scope): summary
```

常用 `type`：

- `feat`：新功能
- `fix`：修复问题
- `docs`：文档
- `refactor`：重构
- `test`：测试
- `chore`：杂项

示例：

- `docs(design): add puzzle draft`
- `feat(client): add dialogue panel`
- `fix(server): patch login api`

## 6. 上传前要注意什么

- 不要把最终文件乱放在根目录
- 不要把同一份内容传多个地方
- 不要直接往 `main` 分支上传
- 不要上传无关临时文件
- 不要上传超大原始文件，能压缩先压缩
- 不要覆盖别人的正在修改内容

## 7. 文件命名建议

- 用英文、数字、下划线或短横线
- 尽量别用空格和特殊符号
- 一个文件名只表达一个内容

示例：

- `dialogue_chapter1_v1.md`
- `vocab_list_level03.xlsx`
- `character_concept_anna.png`

## 8. 冲突怎么处理

如果两个人改了同一个文件：

1. 先拉最新代码
2. 打开冲突文件
3. 保留正确内容
4. 删除冲突标记
5. 再提交

如果不确定，先问负责人，不要硬合并。

## 9. 大文件注意事项

- 图片、音频、视频尽量压缩后再传
- 原始大文件不要直接塞进仓库
- 特别大的素材建议用 Git LFS，或用网盘链接配合说明

## 10. 最后统一要求

- 先放对目录，再上传
- 先建分支，再改内容
- 先提交到自己的分支，再发 PR
- 先确认不会覆盖别人内容，再合并

