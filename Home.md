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




