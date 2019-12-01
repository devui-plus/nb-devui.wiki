# 开发流程
默认分支是`develop`，`master`和`develop`两个分支是受保护的分支，不能直接在这两个分支上开发，在这两个分支上开发的代码将无法 push 到远程仓库。建议每位开发者遵循以下开发流程，方便协作开发：

## 将远程仓库代码拷贝到本地
`git clone https://github.com/devui-complementary/nb-devui.git`

## 进入项目根目录
`cd nb-devui`
此时应该在默认分支`develop`

## 拉取特性分支
`git checkout -b kagol/feature-1`
分支命名规则：
`名字`+`/`+`特性`
特性如果有多个单词用`-`分隔

## 安装依赖
`npm i`

## 启动项目
`npm start`

## 本地开发
coding

## 将修改放到暂存区
`git add .`

## 将修改提交到本地仓库
`git commit -m "feat(color-picker): "add component color-picker"`
提交信息需遵循`代码提交规范`
基本规范：
<type>(<scope>): <subject>
详细规范见下一章节

## 将分支代码push到远程仓库
`git push origin kagol/feature-1`

## 提交PR
在 Github 仓库顶部导航栏种的 Pull requests 中提交 PR 即可

## Code Reviewer 对代码进行评审
reviewing

## 评审通过则合入`develop`分支

## 定期将经过测试的完整的功能合入主干分支

## 发布
将组件发布到 NPM

## 打`tag`
每完成一个稳定版本就设置一个里程碑
`git tag -a tagName -m "版本特性说明"`

## 将`tag`推送到远程仓库
`git push origin tagName`

## 循环上述开发流程
定期更新迭代，给开发者惊喜

# 代码提交规范
## 代码提交最佳实践
### 细粒度提交
每一次提交只包含一个特性，或者只修复一个缺陷，可以用一句话完整地描述清楚`本次提交我改了什么`，没有遗漏。
### 遵循提交规范
提交的格式遵循统一的规范，并在`commit`的时候执行规范检查，不符合规范将无法提交成功，并提示不符合规范的原因。

## 基本提交格式
`<type>(<scope>): <subject>`

`type`是提交的类型，是一个规定的枚举列表，比如增加一个特性叫`feat`，修复一个缺陷叫`fix`等。
`scope`是修改的范围或者组件，比如修改的是颜色选择组件，就填`color-picker`。
`subject`是修改的主题，本次修改了什么，描述清楚，比如加了最近颜色面板，可以填`add recent color panel`。

## 详细提交格式
```
<type>(<scope>): <subject>
// 空一行
<body>
```
可以在`body`部分更详细地描述本次提交的信息。

## `type`分类
```
feat：新功能（feature）
fix：修补bug
docs：文档（documentation）
style： 格式（不影响代码运行的变动）
refactor：重构（即不是新增功能，也不是修改bug的代码变动）
test：增加测试
build：构建过程或辅助工具的变动
revert: 代码回退
```



