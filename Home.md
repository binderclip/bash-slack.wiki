## Usage

### Step 1 创建 incoming webhook

https://my.slack.com/services/new/incoming-webhook

根据自己的需要选择 channel。
创建之后可以取到 URL，之后还能再进行更多的设置。

### Step 2 部署脚本

- 把 `post-to-slack` 和 `tell-slack-done` 放在需要的位置
- 替换 `tell-slack-done` 中的 `post-to-slack` 为绝对路径
- 把 `tell-slack-done` 软连接到便于访问的位置
