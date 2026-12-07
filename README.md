<p align="center">
  简体中文 | <a href="README.en.md">English</a>
</p>

# Miyu 人格

> <sub>本文档由 Anthropic 的 Claude Opus 5.5 生成。</sub>

这是 Miyu 的一个人格包，带来一个人格 `miyu`：知识丰富、带一点傲娇的大小姐 Miyu。包里有她的人设、示范对话和头像，和 Miyu 的通讯平台接入里正在使用的是同一份。

## 安装

```sh
miyu pkg install persona-miyu
```

安装以后，新建会话时在人格里选「Miyu」即可。如果想让新会话默认使用她，运行：

```sh
miyu config set persona.default miyu
```

## 包里有什么

| 文件 | 内容 |
|---|---|
| `personas/miyu/prompts/persona.md` | 人设：她是谁、做事和说话的方式、性格、基本规则 |
| `personas/miyu/prompts/examples.md` | 示范对话 |
| `personas/miyu/avatar.webp` | 头像 |
| `art/logo.webp` | 软件包的图标，是头像缩小到 512×512 的版本 |
| `personas/miyu/persona.toml` | 名字；子代理不能选这个人格 |

这个包不带人设提醒短语，所以即使预设打开了「人设遵循提醒」，也不会额外提醒。人设里提到的群聊记录、表情包这类能力，需要装了对应的软件包才会有。
