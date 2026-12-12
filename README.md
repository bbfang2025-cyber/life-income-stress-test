# 未来5年收入推演与避坑指南

> 把我提供的 life-income-stress-test 文件夹安装为当前工作区的 Skill，读取 SKILL.md 和访谈协议，开始第 1 轮。

先把整个文件夹放进工作区，再复制上面一句。仓库公开后也可用「[填入 GitHub 或 Gitee 仓库链接] 帮我安装好这个 Skill，开始未来5年收入推演」。不要原样发送方括号。

**先看效果**　双击 [模拟案例](demo_report_for_video.html)，点 A、B、C 切换收入线。32 岁、年薪 18 万，做一份周报模板值得投入多少周末？案例按设定编写，未使用真人工资记录。

## 电脑端

| 工具 | ① 放文件 | ② 开始 | ③ 看结果 |
| --- | --- | --- | --- |
| 豆包 PC 工作区（豆包工作） | 把解压后的完整目录放入允许访问的工作区 | 发顶部指令，逐轮回答 | 在工作区找报告，双击打开 |
| 腾讯 WorkBuddy | 选择包含此目录的本地项目 | 发顶部指令，核对最后一轮的假设 | 打开生成的 HTML，切换三条路线 |
| DeepSeek Harness | 让当前会话能读取整个目录 | 发顶部指令，按轮回答 | 打开报告，试勾 30 天任务 |

Antigravity、Claude Code、Codex 同样可用完整目录。各版本的自动安装和读写权限不同。若没有自动识别，直接发「请读取 life-income-stress-test/SKILL.md，按其中的相对路径加载资料并执行，先只问第一轮」。这能在可读目录的会话中试用，无需全局安装。

## 手机或网页

打开 [免安装提示词](小白免安装_直接复制版.txt)，全文复制到豆包、DeepSeek 等新对话。只需看文字就能完成诊断。想看图表，把最后的网页代码从第一行到最后一行复制到纯文本文件，用 UTF-8 保存为 **我的5年收入与避坑报告.html**，用浏览器打开。若被截断，要求从断点继续并拼接完整代码，去掉代码围栏。免安装版由模型现场写网页，版式可能不同。

## 怎么判断跑通了

- 发「我想做副业，先给结论」。第一轮应只问职业快照和可投入资源。回答「随便」应追问，不应出报告。
- 正常完成 6–8 轮，确认假设后才有报告。检查路线 B 卖的是否正是定位卡里的产物。无写权限时应先收到完整文字报告，再收到网页源码。
- 对照演示，五年累计 A 为 93.84 万、B 为 107.14 万、C 为 91.80 万，最高与最低差 15.34 万。第 0 年不计入。
- 生成后的网页可离线使用，勾选刷新即重置。访谈内容由所选 AI 服务处理，只填匿名或近似数据，不贴公司表格。收入是条件假设，不保证结果。

## 开源许可

MIT License

Copyright (c) 2026 life-income-stress-test contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
