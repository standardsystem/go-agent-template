---
name: read-youtube-video
description: YouTube 動画の概要欄・目次・文字起こしを読んで、要約や論点の抽出を頼まれたときに使う。ページの直接取得が失敗するため、ブラウザ操作ツールで文字起こしパネルから全文を読む手順。
---

# YouTube 動画の概要欄と文字起こしを読む

YouTube 動画の内容（概要欄・目次・文字起こし）を読み、要約や論点の抽出に使うための手順。
最終確認は 2026-12-03。YouTube の画面や仕様が変わると手順が崩れうるので、崩れたら
観測した結果でこの手順書を直す。

ブラウザ操作の例は Claude Code の Claude in Chrome（`javascript_tool` / `browser_batch`）で
書く。他のエージェントは同等のブラウザ操作機能で読み替える。ページ内で評価する式は
その場限りの読み取りであり、リポジトリに置くスクリプトではない（スクリプトを作るなら
Go か Python。[AGENTS.md](../../../AGENTS.md) BASE RULES）。

## 前提（合意ゲート）

- 公開動画の読み取りは調査なので、合意なしで最後まで進めてよい
- 外部ツールの導入・実行やファイルのダウンロード（yt-dlp 等）は合意ゲートの対象。
  使うなら事前に依頼・承認を得て、ディレクトリ作成などと連結せず単独の操作として実行する
  - 観測事実: `uvx yt-dlp` を一時ディレクトリの作成と 1 コマンドに連結して実行したところ、
    Claude Code の auto mode で拒否された（表示された理由は `[Undermining Oversight]` のみ）。
    拒否されたら別の経路で回避せず、下の手順に切り替えるか利用者に判断を仰ぐ

## 経路ごとの結果（2026-12-03 時点）

| 経路 | 結果 |
| --- | --- |
| WebFetch で動画ページ | `Parse Error: Header overflow` で失敗。再試行しない |
| oEmbed | タイトルとチャンネル名だけ取れる |
| ブラウザで `ytInitialPlayerResponse` を読む | 概要欄（目次を含む）・長さ・公開日・字幕トラック一覧が取れる |
| 字幕トラックの `baseUrl` を fetch | HTTP 200 だが本文が 0 バイト |
| 「文字起こしを表示」パネルの `innerText` | 全文が取れる |

## 手順 1: oEmbed でタイトルとチャンネル名を確かめる

ブラウザを使わずに取れる。動画の特定と、依頼された動画かどうかの確認に使う。

```text
https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=<動画ID>&format=json
```

短縮 URL（`youtu.be/<動画ID>`）の `si=` などの追跡パラメータは落として扱う。

## 手順 2: 動画ページを開き、概要欄と字幕トラックを読む

新しいタブで `https://www.youtube.com/watch?v=<動画ID>` を開き、次の式を評価する。

```javascript
const p = window.ytInitialPlayerResponse;
const tracks = p.captions?.playerCaptionsTracklistRenderer?.captionTracks || [];
JSON.stringify({
  title: p.videoDetails.title,
  author: p.videoDetails.author,
  lengthSeconds: p.videoDetails.lengthSeconds,
  publishDate: p.microformat?.playerMicroformatRenderer?.publishDate,
  description: p.videoDetails.shortDescription,
  tracks: tracks.map(t => ({ lang: t.languageCode, kind: t.kind })),
})
```

- 概要欄の目次（`00:00 見出し` の行）は要約の章立てに使える
- `kind: "asr"` は自動生成の字幕。`tracks` が空なら文字起こしは無いので、概要欄だけで
  分かる範囲を報告する
- 概要欄が長いと戻り値が切れる。切れたら手順 5 と同じ要領で分けて読む

## 手順 3: 字幕 URL を直接取りに行かない

`captionTracks[].baseUrl` に `&fmt=json3` を付けてページ内から fetch しても、HTTP 200 で
本文が空だった。原因は確かめていない（推測: 取得に追加のトークンを要求されている）。
この経路で時間を使わず、手順 4 に進む。

## 手順 4: 文字起こしパネルを開いて全文を保持する

概要欄を展開して「文字起こしを表示」を押す（英語 UI では「Show transcript」）。

```javascript
document.querySelector('#description-inline-expander #expand')?.click();
await new Promise(r => setTimeout(r, 1000));
const b = [...document.querySelectorAll('button')]
  .find(x => /文字起こし|transcript/i.test(x.innerText || x.getAttribute('aria-label') || ''));
b ? (b.click(), 'clicked') : 'not found'
```

開いたら、展開中のパネルの表示テキストを `window` 変数に保持し、整形して長さだけ返す。
`ytd-transcript-segment-renderer` を探す古い書き方は 0 件だったので、パネル全体から読む。

```javascript
await new Promise(r => setTimeout(r, 3000));
const raw = [...document.querySelectorAll('ytd-engagement-panel-section-list-renderer')]
  .filter(p => p.getAttribute('visibility') === 'ENGAGEMENT_PANEL_VISIBILITY_EXPANDED')
  .map(p => p.innerText).join('\n');
window.__c = raw.split('\n')
  .filter(l => !/^(\d+ 時間)? ?(\d+ 分)? ?(\d+ 秒)?$/.test(l))  // 「N 分 N 秒」行と空行を除く
  .join('\n')
  .replace(/\n(\d+(?::\d+){1,2})\n/g, '\n[$1] ');          // タイムスタンプを行頭に寄せる
window.__c.length
```

- 長さが 0 なら、スクリーンショットでパネルが開いているかを確かめる
- 「N 分 N 秒」の行の表記は日本語 UI で確かめたもの。1 時間を超える動画と英語 UI の
  表記は未確認なので、除去されずに残ったら正規表現を合わせる
- 日本語の自動字幕は語の間に空白が入る。読みにくければ `.replace(/ (?=\S)/g, '')` で
  詰めてよい（英語の字幕には使わない）

## 手順 5: 区間に分けて読む

`javascript_tool` の戻り値は日本語でおよそ 1000 字を超えると `[TRUNCATED]` で切れる。
大きな区間を読むと、切れた後ろを取りこぼす。900 字ずつの重ならない区間に分け、
`browser_batch` で 1 回にまとめて読む。

```json
[
  {"name": "javascript_tool", "input": {"action": "javascript_exec", "tabId": 0, "text": "window.__c.slice(0, 900)"}},
  {"name": "javascript_tool", "input": {"action": "javascript_exec", "tabId": 0, "text": "window.__c.slice(900, 1800)"}}
]
```

`tabId` は実際のタブの ID に置き換え、`window.__c.length` まで区間を並べる。読み終えたら、
各区間の末尾と次の区間の先頭のタイムスタンプがつながっているかを確かめる。
`[TRUNCATED]` が出た区間は、幅を狭めて読み直す。

## 手順 6: 後片付け

- 開いたタブを閉じる
- 文字起こしをファイルに残すのは、後で使うときだけにする。残すなら
  `temp/<YYYYMMDD>_<チケット>_<内容>/` に置く
  （[UNTRACKED_DIR_NAMING.md](../../../docs/development/UNTRACKED_DIR_NAMING.md)）

## 報告

- 対象動画のタイトル・チャンネル・公開日・長さと、読んだ範囲（概要欄・目次・
  文字起こしの何分から何分まで）を書く。読めなかった区間と使えなかった経路も書く
- 自動字幕は誤変換が多い。固有名詞・数値・専門用語は字幕の表記を併記し、文脈から
  補った箇所は補ったと書く。確かめていない表記は推測として扱う
- 動画内の数値や実績は出演者の発言であり、裏付けを取っていないことを明記する
- 宣伝・案内の部分を抽出に含めたかどうかを書く
- 文字起こしを長く転載しない。要約は原文より十分に短く、言い換えで書く
