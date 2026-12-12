<!-- Generated from the root README.md. Edit that file instead. -->

<div align="center">

# LunarKernel

### Index

**The moon is lovely tonight, and the wind is gentle.**

![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-7aa2f7?style=flat-square&labelColor=2b2d42)
![Status: in development](https://img.shields.io/badge/status-in%20development-e0af68?style=flat-square&labelColor=2b2d42)
![lunar: index](https://img.shields.io/badge/lunar-index-9ece6a?style=flat-square&labelColor=2b2d42)

[Bilingual · 双语](../../README.md) | [English](README.md) | [简体中文](../zh-CN/README.md)

</div>

## About

The official index of lunar, the LunarKernel build tool: the vendors it knows and the commit of each of their releases. Every project reads it, with no setting, when it runs `lunar vendor search`, `lunar vendor info` or `lunar vendor add`.

The index is data only. What a project trusts and what a plugin may do are read from the locked commits themselves, never from here.

The format and the checks are described in [the index specification](https://github.com/Lunation-Studio/lunarkernel_build_oss/blob/main/docs/en/spec/index.md).

## Layout

| Path | What it is |
| --- | --- |
| `index.toml` | The hosts that entries may use, and the reserved IDs |
| `vendors/<id>.toml` | One entry per vendor, written by people: URL, owners, release tags |
| `derived/<id>.toml` | What each release declares, written by `lunar index bless`; do not edit |
| `.github/workflows/check.yml` | Runs `lunar index check` on every pull request |

## Add a vendor or a release

1. Tag a commit on `main` of the vendor's repository. Its root `vendor.toml` must have `visibility = "public"`.
2. Add `vendors/<id>.toml`, or append `{ tag = "<tag>" }` to `releases` of the existing entry.
3. Run `lunar index bless <id>` here. It reads the new tag and writes its row in `derived/<id>.toml`.
4. Run `lunar index check --base origin/main`, then open a pull request with both files.

The check runs on the pull request, and a maintainer reviews it before it merges. The IDs `lunar` and `lunar-*` are kept for repositories of Lunation-Studio.

## What stays

An entry, its URL, its releases and their order, and every row of `derived/` stay as they were merged. To withdraw a release, add `yanked = "<reason>"` to it; the release stays listed. A repository that moved is a new entry. `owners` and `yanked` can change at any time.

## License

Apache-2.0 ([LICENSE](../../LICENSE)).
