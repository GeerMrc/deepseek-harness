# Agent Note: 解析器 importer 诊断容忍重建的只读 stack

Status: implemented

[English](2026-09-24-readonly-stack-rewrite-guard.md) | 中文

## Problem

运行时拦截会改写路由解析器失败信息的 message 与 stack，使 ESM 诊断报告原始 importer 而非内部声明锚点（[profile resolution](../architecture/2026-09-09-profile-resolution-generations.zh.md)）。在 Node 22 上注册异步 ESM loader hooks 的启动形态——[tsx 源码启动](../architecture/2026-07-29-dsh-source-launch-tsx-esm.zh.md)使用 `module.register` worker 线程——收到的 `resolveSync` 失败由 Node 内部 `error_serdes` 重建：序列化后的 `stack` accessor 描述符丢失 `writable` 标志，重建错误因此携带只读的自有 `stack`，而 `message` 仍可写。该改写中的 stack 赋值随即抛出 `TypeError: Cannot assign to read only property 'stack'`，顶替了原始错误。插件元信息探测按 `code` 分类"资源缺失"，而 `TypeError` 没有 code，于是所有未导出 `./locale/*.json` 资源的插件包——experimental 目录之外的全部包——都显示 `Plugin metadata for <pkg>: TypeError: …`，而不是静默的元信息缺失。

## Decision

- 两处 importer 改写（ESM 的 `throwWithImporter`、CommonJS 的 `throwWithoutCjsAnchor`）的 stack 对齐统一走 `alignStackWithMessage` 辅助函数。stack 赋值包在 `try`/`catch` 中，且只吞下只读 stack 赋值失败这一种情形；重建 stack 保持原样，因为已改写的 message 已携带 importer 诊断。
- message 赋值不加守卫：`error_serdes` 将 `message` 重建为可写的自有属性，不加守卫使改写与外围基于原地变更的设计保持对称。
- 原始错误对象始终以原身份、原 `code` 传播，下游"缺失分类"因此继续生效。CommonJS 侧的守卫是对称的前瞻防护；当前 Node 的 `require` 解析不跨异步 loader hooks。

## Alternatives considered

**删除 stack 改写、只保留 message 改写。** 纯 Node 启动下解析器错误的 stack 可写，删除改写会让其 stack 在 message 指认原始 importer 之后仍引用内部路由锚点。守卫方案在可写场合保留诊断一致性。

**用 `Object.defineProperty` 强制写入。** 重建 stack 是 configurable 的，今天重定义会成功，但遇到非 configurable 的 stack 仍会抛错、仍需同样的守卫。额外机制相比容忍只读情形没有收益。

**让元信息缺失分类识别这个 `TypeError`。** 那是在治症状：分类逻辑本就不该见到顶替错误，改写存在的意义是注解原始失败，不是替换它。

## Consequences

异步 loader hooks 启动形态下，stack 可能保留改写前的 message 文本，而 message 指认原始 importer；两种文本仅在该形态下不一致，stack 引用的模块路径仍然正确。纯 Node 启动保持完全一致的改写。插件清单与插件管理界面恢复为"未导出的 locale 资源按元信息缺失处理"。

## Testing

回归测试伪造重建错误形态——只读自有 `stack`、可写 `message`、保留 `code`——经已安装拦截从被捕获的原始解析器抛出，并断言同一错误对象带改写后 message 逃逸，ESM 与 CommonJS 路径各一例。服务层测试固定：经已安装 resolution，无 locale 导出的包由 `metaOf` 回退到 package 展示字段。
