# 複数の機能をまとめたユーザスクリプトのページを新設し、CP Toolkit を掲載する

## 背景

[CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit) は、AtCoder を中心に問題文・提出・解説・コンテスト・成績・動作確認の補助機能を1本にまとめたユーザスクリプト。機能ごとにオン・オフを切り替えられる。

- 機能が `user_scripts/` の目的別ページ（解く・提出・解説・コンテスト・成績・色付け）のほぼすべてにまたがるため、既存ページの1節には収まらない。
- Chrome 拡張の AtCoder Contest Kit は UI に関する横断型であり、`chrome_extensions/improve_ui.md` の「複数の機能をまとめて導入」に置いたままとする（今回は変更しない）。
- ページ名は `chrome_extensions/improve_ui.md` の節見出しとニュアンスを揃え、「複数の機能をまとめて導入」とする。「オールインワン」「全部入り」は、Rust や Vite+ のような完成形のツールチェーンと誤解されるため避ける。
- 統合元のうち、作者自身の旧作 AtCoder Highlighter と AtCoder Markdown Copier は Greasy Fork 上で「【更新終了】CP Toolkit へ統合しました」と明記されているため、Archives に移す。
- 他者作の統合元（AtCoder Custom Default Submissions、AtCoder Listing Tasks、AtCoder Easy Test v2 など）は、元の作者が非推奨にしていないため現状維持とする（作者の意向を優先）。

### 説明文の方針

- 品質に関する評価は書かず、事実のみを記載する。
- 紹介文は1行に留め、個々の機能や分類は列挙しない（機能は今後も増減する見込みが高く、長い紹介文は古くなりやすいため）。
- 作者が掲げる機能数（「全32機能」）は記載しない。

## 変更内容

### 1. `docs/user_scripts/multi_purpose.md`（新規）

```markdown
---
title: 複数の機能をまとめて導入
---

- [CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit) - 問題文の読解・提出・解説・成績などに関連する機能をまとめて導入できる。機能単位でオン・オフを切り替え可能。

    <div align="center">
      <img loading="lazy" src="../../images/userscript/cp_toolkit.png" alt="cp toolkit">
    </div>
```

- ページタイトルと同じ文言の `##` 見出しは重複になるため置かない。掲載数が増えて分類が必要になった時点で `##` 見出しを追加する。
- スクリーンショットとして `docs/images/userscript/cp_toolkit.png` を載せる。

### 2. `mkdocs.yml`

`nav` の「ユーザスクリプト」で、`user_scripts/colors.md` と `user_scripts/rivals.md` の間に1行追加する。

```yaml
          - user_scripts/colors.md
          - user_scripts/multi_purpose.md
          - user_scripts/rivals.md
```

### 3. `docs/scripts/index.md`

「対象読者」と「目次」に1行ずつ追加する（位置は nav と同じく「ライバル」の前）。

```markdown
- Webページをより見やすくしたい
- 複数の機能をまとめて導入したい
- ライバルとなるユーザを探したい
```

```markdown
- [Webページに色付けする](../user_scripts/colors)
- [複数の機能をまとめて導入](../user_scripts/multi_purpose)
- [ライバルを探す・競う](../user_scripts/rivals)
```

### 4. Archives への移動

#### 4-1. `docs/user_scripts/colors.md`

「## 文字を強調する」>「### 問題文」から AtCoder Highlighter の項目（画像を含む）を削除する。
削除後に「### 問題文」節が空になるため、見出しも削除する。

#### 4-2. `docs/user_scripts/read_editorials.md`

「## 復習の効果をより高める」から AtCoder Markdown Copier の項目（1行、画像なし）を削除する。

#### 4-3. `docs/archived/outdated_information.md`

「## ユーザスクリプト」の該当節に、既存の書式（確認した日・理由）で追加する。

- 「### Webページに色付けする」: `AtCoder Heuristic Rating coloring` と `atcoder-tasks-dropdown-menu-colorizer` の間

```markdown
- [AtCoder Highlighter](https://greasyfork.org/ja/scripts/566471-atcoder-highlighter) - 問題文や制約の数字、数式の変数、実行時間制限・メモリ制限を強調する。配色もそれぞれ変更可能。
    - 確認した日: 2026/12/07
    - 理由: 作者が更新を終了し、[CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit)に機能を統合したため。

    <div align="center">
      <img loading = "lazy" src="../../images/userscript/atcoder_highlighter.png" alt="atcoder highlighter">
    </div>
```

- 「### 解説を読む」: `AtCoder Hide Editorial` の後ろ

```markdown
- [AtCoder Markdown Copier](https://greasyfork.org/ja/scripts/580283-atcoder-markdown-copier) - 「問題」ページの問題文をクリップボードにコピーできる。数式やコードブロックは Markdown 記法で保持される。
    - 確認した日: 2026/12/07
    - 理由: 作者が更新を終了し、[CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit)に機能を統合したため。
```

画像 `docs/images/userscript/atcoder_highlighter.png` は Archives で引き続き使うため、移動・削除しない。

#### 4-4. `docs/index.md`（「アーカイブス」タブ）

既存の運用（`34cdeae3`）に合わせ、日付と項目を今回の移動分に置き換える。

```markdown
    2026-12-07

    - AtCoder Highlighter
    - AtCoder Markdown Copier
```

日付はマージ日に合わせる。

### 5. 更新履歴（別 PR）

本 PR のマージ後、PR 番号が確定してから別 PR で更新する。

#### 5-1. `docs/changelog/latest.md`

マージ日の日付セクションに2行追加する。同じ PR 番号で複数行に分ける形は既存例（`#12716`）に合わせる。PR 番号は採番後に確定させる。

```markdown
- [#XXXXX](https://github.com/KATO-Hiro/AtCoderClans/pull/XXXXX) - 「[Scripts](../../scripts)」に「[複数の機能をまとめて導入](../../user_scripts/multi_purpose)」ページを新設し、以下のユーザスクリプトを追加。
    - [CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit)
- [#XXXXX](https://github.com/KATO-Hiro/AtCoderClans/pull/XXXXX) - (破壊的な変更) 更新が終了したユーザスクリプトを「[Archives](../../archived)」ページに移動。
    - AtCoder Highlighter
    - AtCoder Markdown Copier
```

#### 5-2. `docs/index.md`（「ユーザスクリプト」タブ）

先頭（現在の `2026-12-05` の前）に追加する。画像は新規ページと同じ `cp_toolkit.png` を載せる。

```markdown
    2026-12-07

    - 「[複数の機能をまとめて導入](user_scripts/multi_purpose)」ページ
        - [CP Toolkit](https://greasyfork.org/ja/scripts/603262-cp-toolkit)

    <div align="center">
      <img loading="lazy" src="images/userscript/cp_toolkit.png" alt="cp toolkit">
    </div>
```

日付はマージ日に合わせる。

## PR とコミットの分け方

ブランチ `#12974` で1つの PR にまとめ、コミットは既存の命名規則に従って分ける。
更新履歴は本 PR に含めず、マージ後に別 PR とする。

| # | コミットメッセージ | 対象ファイル |
|---|---|---|
| 1 | `docs: Add dev-note (#12974)` | 本ファイル |
| 2 | `feat: Add a page for userscripts with multiple features (#12974)` | `docs/user_scripts/multi_purpose.md`, `mkdocs.yml`, `docs/scripts/index.md` |
| 3 | `breaking: Move userscripts merged into a successor to archives (#12974)` | `docs/user_scripts/colors.md`, `docs/user_scripts/read_editorials.md`, `docs/archived/outdated_information.md`, `docs/index.md`（アーカイブス） |
| 4 | `feat: Update description and add image for a userscript (#12974)` | `docs/user_scripts/multi_purpose.md`, `docs/images/userscript/cp_toolkit.png` |
| 5 | `docs: Update dev-note (#12974)` | 本ファイル |
| 別 PR | `docs: Update CHANGELOG (#YYYYY)` | `docs/changelog/latest.md`, `docs/index.md`（ユーザスクリプト） |

`workflow.md` の規約に従い、changelog 本文・コミットメッセージ・PR タイトルには作者名を記載しない。

## 変更しないもの

- `docs/chrome_extensions/improve_ui.md`（AtCoder Contest Kit は UI に関する横断型として意図どおり）
- 他者作の統合元（AtCoder Custom Default Submissions、AtCoder Listing Tasks、AtCoder Easy Test v2）
- 他の目的別ページからの相互リンク（ノイズになるため）
- Local Runner の `docs/cli/` への掲載（今回は見送り）
- `docs/index.md` の古い項目の削除（今回の変更では不要）
- `.claude/rules/architecture.md`（user_scripts のページ一覧を記述していないため更新不要）
- `docs/en/`（未追跡の作業中ファイルのため対象外）
- `monthly_changelog/`（直近の運用では更新されていないため踏襲）

## 決定事項（2026-12-07）

1. ファイル名は `multi_purpose.md`、ページタイトルは「複数の機能をまとめて導入」。
2. nav の位置は「Webページに色付けする」と「ライバルを探す・競う」の間。
3. スクリーンショット（`cp_toolkit.png`）を新規ページと `docs/index.md` の「ユーザスクリプト」タブに載せる（当初は見送る予定だったが、2026-12-08 に変更）。紹介文も短く書き直した。
4. Local Runner の掲載は見送る。
5. 新規掲載と Archives への移動は1つの PR にまとめ、コミットは分ける。本 plan も同じ PR に別コミットで含める。
6. 更新履歴（`docs/changelog/latest.md` と `docs/index.md` の「ユーザスクリプト」タブ）は別 PR とする。
