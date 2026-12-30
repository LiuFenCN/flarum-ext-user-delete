# 删除用户入口（liufencn/flarum-user-delete）

给 Flarum 2.x 后台补回「**删除用户**」按钮。
Restores the **Delete User** button in the Flarum 2.x admin panel.

Flarum 2.0 重写了后台用户管理，「编辑用户」弹窗（`EditUserModal`）里**没有删除按钮**了——但后端能力一直都在：`DELETE /api/users/{id}` 端点、`UserPolicy::can('delete')`、序列化的 `canDelete` 字段全都还在。本扩展只做一件事：在编辑弹窗底部注入一个**两步确认**的删除按钮，把前端入口补回来。

Flarum 2.0 rewrote admin user management — the *Edit User* modal (`EditUserModal`) no longer ships a delete button, but the backend is fully intact: the `DELETE /api/users/{id}` endpoint, `UserPolicy::can('delete')` and the serialized `canDelete` field are all still there. This extension does exactly one thing: inject a **two-step confirm** delete button at the bottom of the edit modal, bringing the frontend entry back.

**零依赖、零配置**——纯前端扩展，不碰任何 PHP 类、不改 Flarum 核心与 vendor 文件。

**Zero dependencies, zero configuration** — a pure frontend extension: no PHP classes, no changes to Flarum core or vendor files.

![删除按钮效果](docs/screenshot-edit-user-modal.png)

## 为什么需要这个扩展 · Why this extension

升级到 Flarum 2.0 后，后台「用户」页点开任何一个用户的编辑弹窗，只有「保存」，找不到删除。想删用户只能：

- 翻到用户个人页一个个点（前台没有删除入口），或
- 直接操作数据库。

而这个功能在 1.x 后台是有的。本扩展把它加回来，并加上防误删的两步确认。

After upgrading to Flarum 2.0, opening any user's edit modal from the admin *Users* page shows only *Save* — no delete. Removing a user meant either clicking through their profile one by one (the frontend has no delete entry) or editing the database directly. This feature existed in the 1.x admin panel; this extension brings it back, guarded by a two-step confirmation against accidental deletions.

## 功能特性 · Features

- **两步确认**：第一次点击按钮进入「确认删除？此操作不可撤销」的 armed 态（红色高亮，5 秒无操作自动收起）；第二次点击才真正发出 `DELETE` 请求。不会手滑删人。
- **请求期 loading**：删除请求发出后按钮进入 loading 禁用态，防止重复提交。
- **成功即刷新**：删除成功后关闭弹窗并重载用户列表页（列表是分页快照，重载最稳，计数不会错）。
- **失败走标准错误展示**：请求失败复用核心 `FormModal.onerror`，错误信息与其它后台操作一致。
- **中英双语**：内置 `zh-Hans` / `en` 语言包。

- **Two-step confirmation**: the first click arms the button ("Confirm delete? This cannot be undone", red highlight, auto-collapses after 5 s); only the second click actually sends the `DELETE` request. No accidental deletions.
- **Loading state**: the button is disabled while the request is in flight, preventing duplicate submissions.
- **Refresh on success**: on success the modal closes and the user list reloads (the list is a paginated snapshot, so a reload is the safest way to keep counts correct).
- **Standard error handling**: failures reuse the core `FormModal.onerror`, so error messages look like every other admin action.
- **Bilingual**: ships `zh-Hans` / `en` language packs.

## 安全闸（三道，缺一不可） · Safety gates (all three required)

按钮是否出现由三层判断决定，**后端始终有最终把关**：

Whether the button shows is decided by three checks — and the backend always has the final say:

| 条件 Condition | 行为 Behaviour | 原因 Reason |
|---|---|---|
| `id === 1`（root admin） | 不显示 Hidden | `User` 模型 boot 里对 root 有 `DomainException` 硬拒，显示了也删不掉 — the `User` model hard-rejects the root admin with a `DomainException`, so showing the button would achieve nothing |
| 当前登录用户自己 The current user | 不显示 Hidden | 防止管理员删掉自己导致后台失控 — prevents an admin from deleting themselves and losing control of the panel |
| `canDelete() === false` | 不显示 Hidden | 尊重后端序列化结果（如目标用户是其他管理员等场景） — respects the serialized backend result (e.g. the target is another admin) |

## 安装 · Installation

```bash
composer require liufencn/flarum-user-delete
php flarum extension:enable liufencn-user-delete
php flarum cache:clear
```

也可以手动部署：把本仓库放到 `extensions/liufencn-user-delete/`，再在后台启用。扩展 id 为 `liufencn-user-delete`。

Manual deployment also works: place this repository at `extensions/liufencn-user-delete/` and enable it in the admin panel. The extension id is `liufencn-user-delete`.

启用后打开「后台 → 用户」，点任意用户进入编辑弹窗，底部即可看到红色「删除用户」按钮（对 root、对自己、对无权限目标不出现）。

After enabling, open *Admin → Users*, open any user's edit modal, and the red *Delete User* button appears at the bottom (it stays hidden for the root admin, for yourself, and for targets you may not delete).

## 实现说明 · Implementation notes

- **纯 JS 扩展**：无 PHP 类，不声明 autoload；`extend.php` 只注册语言包和 admin 前端资源，`js/dist/admin.js` 为手写 IIFE（不走 webpack 构建）。
- **override `EditUserModal.fields()`**：在表单项 `ItemList` 末尾（`priority = -20`）追加一个 `Button--danger` 按钮。
- Flarum 2.0 前端扩展 API 要点（源码注释里有完整说明）：dist 末尾必须有 `module.exports = { extend: [] }`（否则污染模块注册表中断整站 JS）、`override()` 字符串路径必须带 `flarum/` 前缀、必须在 `app.initializers.add()` 内调用、懒加载 chunk 经 `reg.onLoad` 自动打补丁。

- **Pure JS extension**: no PHP classes, no autoload declaration; `extend.php` only registers the language pack and the admin frontend, and `js/dist/admin.js` is a hand-written IIFE (no webpack build).
- **Overrides `EditUserModal.fields()`**: appends a `Button--danger` at the end of the form items `ItemList` (`priority = -20`).
- Flarum 2.0 frontend extension API essentials (fully documented in the source comments): the dist must end with `module.exports = { extend: [] }` (otherwise it pollutes the module registry and breaks site-wide JS), `override()` string paths must carry the `flarum/` prefix, everything must happen inside `app.initializers.add()`, and lazy-loaded chunks are patched automatically via `reg.onLoad`.

## 测试情况 · Testing

已在生产站点（bbs.cathi.cn，Flarum 2.0.0 GA）无头浏览器端到端验证：按钮渲染 → armed 确认态 → 二次点击 → `DELETE` 200 → 弹窗关闭 → 列表刷新；数据库复核用户已删除；root 与当前用户弹窗不出现按钮；站点无新增 JS 错误。

Verified end-to-end with a headless browser on a production site (bbs.cathi.cn, Flarum 2.0.0 GA): button render → armed state → second click → `DELETE` 200 → modal closed → list refreshed; the database confirms the user is gone; no button for the root admin or the current user; no new JS errors on the site.

## 致谢 · Credits

- [Flarum](https://flarum.org) — MIT

## License · 许可证

本扩展采用 **LiuFenCN NonCommercial Attribution License 1.0**：非商业用途免费，但必须保留并在产品界面 / 关于页展示仓库、作者与联系方式；商业用途需事先取得作者书面授权。完整条款见 [LICENSE](LICENSE)，版权声明见 [NOTICE](NOTICE)，商业授权见 [COMMERCIAL.md](COMMERCIAL.md)。

This extension is licensed under the **LiuFenCN NonCommercial Attribution License 1.0**. Noncommercial use is free of charge, provided that the repository, author and contact information are displayed in the product UI / About page; commercial use requires prior written authorization from the author. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [COMMERCIAL.md](COMMERCIAL.md).

- Repository: <https://github.com/LiuFenCN/flarum-ext-user-delete>
- Author: LiuFenCN（六六）
- Contact: 792818521@qq.com

Versions released before 2026-12-30 remain under GNU AGPL-3.0; see [LICENSE-CHANGE.md](LICENSE-CHANGE.md).


## 联系作者 / Contact

| 渠道 Channel | 地址 Address |
|---|---|
| 🏝️ 论坛（CatIsland） | https://bbs.cathi.cn |
| 💬 QQ 交流群 | 369748859 |
| 📮 邮箱 | 792818521@qq.com |

## 使用限制补充 / Use restrictions

- 不向 Anthropic, PBC 及其关联方、继承方，以及为其工作的员工、承包商、代理人，和为其利益运行的系统（包括 Claude、Claude Code 等）授予任何许可；详见 [LICENSE](LICENSE) 第 6 条。
- 不得用于宣扬、支持、美化、辩解或传播军国主义、日本军国主义、侵略战争、战争罪、反人类罪、恐怖主义等目的；详见 [LICENSE](LICENSE) 第 7 条。
- No license is granted to Anthropic, PBC and its affiliates, successors, agents, or systems (including Claude and Claude Code); see LICENSE Section 6. The Software may not be used for prohibited uses including militarism, Japanese militarism, wars of aggression, war crimes, crimes against humanity, or terrorism; see LICENSE Section 7.
