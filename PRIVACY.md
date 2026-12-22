# プライバシーポリシー / Privacy Policy

**探索者検索 for いあきゃら（非公式）**（Chrome 拡張機能）

最終更新日 / Last updated: 2026-12-22

---

## 日本語

### 概要

この拡張機能は、[いあきゃら](https://iachara.com/)のマイページに表示される、あなた自身のキャラクターデータを使って、探索者を検索・絞り込むためのものです。**取得したデータは、お使いのブラウザの中だけで使われ、開発者や第三者のサーバーには送信されません。**

### 取得・利用するデータ

- **キャラクターデータ**: いあきゃらのマイページが読み込む、あなたのキャラクター一覧（名前、フリガナ、能力値、技能、画像のURL、キャラクターID など）。マイページを開いたときに、拡張機能が、そのページの通信内容から読み取ります。
- 読み取ったデータのうち、検索に使う項目だけを残し、残りは破棄します。

### データの保存

| 保存先 | 内容 | 消えるタイミング |
|---|---|---|
| `chrome.storage.session`（ブラウザのメモリ上の一時領域） | キャラクターデータ、検索画面のタブID | **ブラウザを閉じたとき** |
| `localStorage`（拡張機能のページ内） | 表示テーマ（ライト/ダーク）と、選択中の版（6版/7版）の設定のみ | 拡張機能を削除したとき |

キャラクターデータは、ディスクには保存されません。

### 外部への通信

この拡張機能は、データを送信するための通信を、**一切行いません**。開発者のサーバーも、解析ツール（アナリティクス）も、広告も、ありません。

ただし、検索画面の表示のために、ブラウザが、次の通信を行います。

- **Google Fonts**（`fonts.googleapis.com` / `fonts.gstatic.com`）: 画面のフォントの読み込み。この通信により、お使いのIPアドレスなどが、Googleに届きます。
- **キャラクター画像**: キャラクターに設定された画像のURL（いあきゃらや、画像の配信元）から、画像を読み込みます。

### 第三者への提供・販売

取得したデータを、第三者に提供・販売・共有することは、ありません。

### 権限について

| 権限 | 使い道 |
|---|---|
| `storage` | マイページのタブから、検索画面のタブへ、キャラクターデータを一時的に受け渡すため |
| `https://iachara.com/*` へのアクセス | マイページ上でボタンを表示し、キャラクター一覧の通信内容を読み取るため |

### お問い合わせ

不具合や、ご質問は、X（旧Twitter）の [@ac8_e9](https://x.com/ac8_e9) までご連絡ください。

### 改定

このポリシーを変更する場合は、このページを更新し、上記の「最終更新日」を書き換えます。

---

## English

### Overview

**探索者検索 for いあきゃら（非公式）** ("Tansakusha Search for Iachara (Unofficial)") lets you search and filter your own characters shown on the My Page of [iachara.com](https://iachara.com/). It is an unofficial tool, not affiliated with iachara.com. **The data is used only inside your browser and is never sent to the developer or any third-party server.**

### Data accessed

- **Character data**: the list of your characters that the My Page itself loads (names, readings, abilities, skills, image URLs, character IDs, etc.). The extension reads it from the page's own network response.
- Only the fields needed for searching are kept; the rest is discarded.

### Data storage

| Where | What | When it is cleared |
|---|---|---|
| `chrome.storage.session` (in-memory, temporary) | Character data, the search page's tab ID | **When the browser is closed** |
| `localStorage` (extension page) | Display theme (light/dark) and selected edition only | When the extension is removed |

Character data is not written to disk.

### Network requests

The extension makes **no requests to send data anywhere**. There are no developer servers, analytics, or ads.

However, to display the search page, the browser itself loads:

- **Google Fonts** (`fonts.googleapis.com` / `fonts.gstatic.com`) for web fonts. This reveals your IP address to Google.
- **Character images** from the image URLs set on your characters (iachara.com or the image host).

### Sharing and selling

We do not share, sell, or transfer the data to third parties.

### Permissions

| Permission | Purpose |
|---|---|
| `storage` | Temporarily pass the character data from the My Page tab to the search page tab |
| Access to `https://iachara.com/*` | Show the button on My Page and read the character-list network response |

### Contact

For questions or bug reports, contact [@ac8_e9](https://x.com/ac8_e9) on X (Twitter).
