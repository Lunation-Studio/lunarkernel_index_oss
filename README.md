<div align="center">

# LunarKernel

### Index · 索引

**The moon is lovely tonight, and the wind is gentle.**<br>
<sub>今夜月色真美，风也温柔</sub>

![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-7aa2f7?style=flat-square&labelColor=2b2d42)
![Status: in development](https://img.shields.io/badge/status-in%20development-e0af68?style=flat-square&labelColor=2b2d42)
![lunar: index](https://img.shields.io/badge/lunar-index-9ece6a?style=flat-square&labelColor=2b2d42)

[Bilingual · 双语](README.md) | [English](docs/en/README.md) | [简体中文](docs/zh-CN/README.md)

</div>

## About · 简介

The official index of lunar, the LunarKernel build tool: the vendors it knows and the commit of each of their releases. Every project reads it, with no setting, when it runs `lunar vendor search`, `lunar vendor info` or `lunar vendor add`.<br>
<sub>LunarKernel 构建工具 lunar 的官方索引：记着它认识哪些 vendor，以及每个发布对应的提交。项目不用配置，跑 `lunar vendor search`、`lunar vendor info`、`lunar vendor add` 时就会读它。</sub>

The index is data only. What a project trusts and what a plugin may do are read from the locked commits themselves, never from here.<br>
<sub>索引只是数据。项目信任什么、插件能做什么，都从锁定的提交里读，不看这里。</sub>

The format and the checks are described in [the index specification](https://github.com/Lunation-Studio/lunarkernel_build_oss/blob/main/docs/en/spec/index.md).<br>
<sub>格式和检查规则见[索引规格](https://github.com/Lunation-Studio/lunarkernel_build_oss/blob/main/docs/zh-CN/spec/index.md)。</sub>

## Layout · 布局

| Path<br><sub>路径</sub> | What it is<br><sub>说明</sub> |
| --- | --- |
| `index.toml` | The hosts that entries may use, and the reserved IDs<br><sub>条目可用的主机和保留的 ID</sub> |
| `vendors/<id>.toml` | One entry per vendor, written by people: URL, owners, release tags<br><sub>每个 vendor 一个条目，人写：URL、负责人、发布 tag</sub> |
| `derived/<id>.toml` | What each release declares, written by `lunar index bless`; do not edit<br><sub>每个发布声明的内容，由 `lunar index bless` 写，不要手改</sub> |
| `.github/workflows/check.yml` | Runs `lunar index check` on every pull request<br><sub>每个 PR 上跑 `lunar index check`</sub> |

## Add a vendor or a release · 收录 vendor 或新发布

1. Tag a commit on `main` of the vendor's repository. Its root `vendor.toml` must have `visibility = "public"`.<br>
   <sub>在 vendor 仓 `main` 上的提交打 tag。根 `vendor.toml` 要写 `visibility = "public"`。</sub>
2. Add `vendors/<id>.toml`, or append `{ tag = "<tag>" }` to `releases` of the existing entry.<br>
   <sub>新建 `vendors/<id>.toml`，或者在已有条目的 `releases` 末尾加一行 `{ tag = "<tag>" }`。</sub>
3. Run `lunar index bless <id>` here. It reads the new tag and writes its row in `derived/<id>.toml`.<br>
   <sub>在本仓跑 `lunar index bless <id>`，它读新 tag，把那一行写进 `derived/<id>.toml`。</sub>
4. Run `lunar index check --base origin/main`, then open a pull request with both files.<br>
   <sub>跑 `lunar index check --base origin/main`，然后带着这两个文件开 PR。</sub>

The check runs on the pull request, and a maintainer reviews it before it merges. The IDs `lunar` and `lunar-*` are kept for repositories of Lunation-Studio.<br>
<sub>PR 上会跑检查，维护者看过才合。`lunar` 和 `lunar-*` 这些 ID 留给 Lunation-Studio 的仓库。</sub>

## What stays · 合并后不能改

An entry, its URL, its releases and their order, and every row of `derived/` stay as they were merged. To withdraw a release, add `yanked = "<reason>"` to it; the release stays listed. A repository that moved is a new entry. `owners` and `yanked` can change at any time.<br>
<sub>合并之后，条目、URL、发布和它们的顺序，以及 `derived/` 里的每一行都不能再改。要撤回一个发布，给它加 `yanked = "<理由>"`，发布照样留在列表里。仓库搬家就新建一个条目。`owners` 和 `yanked` 随时可以改。</sub>

## License · 许可证

Apache-2.0 ([LICENSE](LICENSE)).
