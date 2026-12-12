<!-- Generated from the root README.md. Edit that file instead. -->

<div align="center">

# LunarKernel

### 索引

**今夜月色真美，风也温柔**

![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-7aa2f7?style=flat-square&labelColor=2b2d42)
![Status: in development](https://img.shields.io/badge/status-in%20development-e0af68?style=flat-square&labelColor=2b2d42)
![lunar: index](https://img.shields.io/badge/lunar-index-9ece6a?style=flat-square&labelColor=2b2d42)

[Bilingual · 双语](../../README.md) | [English](../en/README.md) | [简体中文](README.md)

</div>

## 简介

LunarKernel 构建工具 lunar 的官方索引：记着它认识哪些 vendor，以及每个发布对应的提交。项目不用配置，跑 `lunar vendor search`、`lunar vendor info`、`lunar vendor add` 时就会读它。

索引只是数据。项目信任什么、插件能做什么，都从锁定的提交里读，不看这里。

格式和检查规则见[索引规格](https://github.com/Lunation-Studio/lunarkernel_build_oss/blob/main/docs/zh-CN/spec/index.md)。

## 布局

| 路径 | 说明 |
| --- | --- |
| `index.toml` | 条目可用的主机和保留的 ID |
| `vendors/<id>.toml` | 每个 vendor 一个条目，人写：URL、负责人、发布 tag |
| `derived/<id>.toml` | 每个发布声明的内容，由 `lunar index bless` 写，不要手改 |
| `.github/workflows/check.yml` | 每个 PR 上跑 `lunar index check` |

## 收录 vendor 或新发布

1. 在 vendor 仓 `main` 上的提交打 tag。根 `vendor.toml` 要写 `visibility = "public"`。
2. 新建 `vendors/<id>.toml`，或者在已有条目的 `releases` 末尾加一行 `{ tag = "<tag>" }`。
3. 在本仓跑 `lunar index bless <id>`，它读新 tag，把那一行写进 `derived/<id>.toml`。
4. 跑 `lunar index check --base origin/main`，然后带着这两个文件开 PR。

PR 上会跑检查，维护者看过才合。`lunar` 和 `lunar-*` 这些 ID 留给 Lunation-Studio 的仓库。

## 合并后不能改

合并之后，条目、URL、发布和它们的顺序，以及 `derived/` 里的每一行都不能再改。要撤回一个发布，给它加 `yanked = "<理由>"`，发布照样留在列表里。仓库搬家就新建一个条目。`owners` 和 `yanked` 随时可以改。

## 许可证

Apache-2.0 ([LICENSE](../../LICENSE)).
