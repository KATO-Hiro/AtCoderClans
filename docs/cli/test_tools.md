---
title: ソースコードにバグがないか確認
---

類似した機能を持つツールが多いため、対応言語ごとに分類しています。

!!! warning "注意"
    サブカテゴリで部門名(アルゴリズム・ヒューリスティック)が明記されていない場合は、アルゴリズム部門を対象としたサービスを表しています。

## コマンドラインツールの利用制限

2025年3月にAtCoderの認証方法が変更されました（Cloudflare CAPCHAの導入）。これにより、以下の操作が制限されます。自動テストは、これまで通り実行可能です

- **ログイン**：ブラウザから手動で実施が必須
- **提出**：コンテスト開催期間中はコマンドから実行可能。終了後はブラウザから手動で実行

### 引き続き利用したい場合

- [aclogin](https://github.com/key-moon/aclogin) ![GitHub stars](https://img.shields.io/github/stars/key-moon/aclogin?style=plastic) - ブラウザで認証後、ログイン状態を保存してコマンドラインツールで利用するための暫定的な対処方法。

    !!! info "対応ツール"

        2025年6月時点では、[Online Judge Tools](https://github.com/online-judge-tools/oj) ![GitHub stars](https://img.shields.io/github/stars/online-judge-tools/oj?style=plastic)と[Tatamo/atcoder-cli](https://github.com/Tatamo/atcoder-cli) ![GitHub stars](https://img.shields.io/github/stars/Tatamo/atcoder-cli?style=plastic)に対応。

### ブラウザから実行したい場合

以下のページをご参照ください。

- [ユーザスクリプト](../../user_scripts/submit_codes/#_3)
- [Google Chromeの拡張機能](../../chrome_extensions/submit_codes/#_2)
- [Firefoxの拡張機能](../../firefox_extensions/solve_problems)

## 任意の言語

### アルゴリズム部門

- [Tatamo/atcoder-cli](https://github.com/Tatamo/atcoder-cli) ![GitHub stars](https://img.shields.io/github/stars/Tatamo/atcoder-cli?style=plastic) - AtCoderでの利用に特化しているのが特徴。一部の機能は、後述の[Online Judge Tools](https://github.com/online-judge-tools/oj)に依存しており、導入が必要。日本語・英語ともにドキュメントが充実している。
- [AtCoderStudyBooster](https://github.com/yuta6/AtCoderStudyBooster) ![GitHub stars](https://img.shields.io/github/stars/yuta6/AtCoderStudyBooster?style=plastic) - 問題文・入出力例のダウンロード、ログイン、ローカルテスト、コード提出などをコマンドで実行できる。
- [AtCoder Tools](https://github.com/kyuridenamida/atcoder-tools) ![GitHub stars](https://img.shields.io/github/stars/kyuridenamida/atcoder-tools?style=plastic) - サンプルケースのダウンロードが便利になる。ログイン、サンプルのローカルテスト、コード提出、テンプレートからのコード自動生成機能などを備えている。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/atcoder_tools.gif" alt="atcoder tools">
    </div>

- [Competitive Programming CLI](https://sevenc7c.com/competitive-programming-cli/ja/) ![GitHub stars](https://img.shields.io/github/stars/sevenc-nanashi/competitive-programming-cli?style=plastic) - サンプルケースのダウンロード、テスト、提出、提出結果の確認ができる。
    - 複数のコンテストサイトで利用可能。詳細は、[一覧](https://sevenc7c.com/competitive-programming-cli/ja/workspaces/index.html)を参照されたい。
    - 後述するOnline Judge Toolsからの[移行ガイド](https://sevenc7c.com/competitive-programming-cli/ja/cpg-vs-oj/index.html)が用意されている。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/cpg.gif" alt="Competitive Programming CLI (cpg) のデモ">
    </div>

- [hina-kura49/acrun](https://hina-kura49.github.io/acrun/) ![GitHub stars](https://img.shields.io/github/stars/hina-kura49/acrun?style=plastic) - サンプルケースのダウンロード、テスト、提出（ユーザがソースコードをコピー・ペーストで実行）ができる。Neovim からも利用可能。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/acrun.gif" alt="acrun">
    </div>

- [Online Judge API Client](https://github.com/online-judge-tools/api-client) ![GitHub stars](https://img.shields.io/github/stars/online-judge-tools/api-client?style=plastic) - 後述する[Online Judge Tools](https://github.com/online-judge-tools/oj)における`oj` commandのbackendライブラリとして使われている。サンプルケースやコンテスト情報などを出力できる。
- [Online Judge Tools](https://github.com/online-judge-tools/oj) ![GitHub stars](https://img.shields.io/github/stars/online-judge-tools/oj?style=plastic) - サンプルケースのダウンロード、テスト、提出ができる。
    - [WSL への online-judge-tools (oj) 導入メモ 2025年5月時点](https://qiita.com/hamamu/items/243e2d82fe6316fef6c3) - Windows Subsystem for Linux (WSL)で利用するときに、筆者が遭遇したエラーとトラブルシューティングがまとめられている。
    - 複数のコンテストサイトで利用可能。詳細は、[対応表](https://github.com/online-judge-tools/api-client#supported-websites)を参照されたい。
    - 関連するツール・派生ツールが充実している。ランダムケースを出力するテンプレートを生成する[Online Judge Template Generator](https://github.com/online-judge-tools/template-generator)などがある。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/oj.gif" alt="oj">
    </div>

- [yoniha428/atcommand](https://github.com/yoniha428/atcommand) ![GitHub stars](https://img.shields.io/github/stars/yoniha428/atcommand?style=plastic) - 入出力例のダウンロード、テスト、提出（コンテスト開催中のみ）ができる。

### ヒューリスティック部門

- [pahcer](https://github.com/terry-u16/pahcer) ![GitHub Repo stars](https://img.shields.io/github/stars/terry-u16/pahcer?style=plastic) - ローカル環境でのテストの並列実行・実行結果の出力・相対スコアの表示・Optunaとの連携などができる。
    - [AHCテストケース実行ツールpahcerの使い方](https://www.terry-u16.net/entry/how-to-use-pahcer) - 作者がイントール方法や使い方（基本・応用・マニアック）を紹介している。
    - [pahcer-studio](https://github.com/yunix-kyopro/pahcer-studio) ![GitHub Repo stars](https://img.shields.io/github/stars/yunix-kyopro/pahcer-studio?style=plastic) - テスト実行と履歴管理に特化したデスクトップアプリ。過去のテスト結果との比較や分析機能もある。

      <div align="center">
        <img loading="lazy" src="../../images/cli/pahcer_studio.png" alt="pahcer studio">
      </div>

    - [AHC-Plaza](https://github.com/taigatappuri/AHC-Plaza) ![GitHub Repo stars](https://img.shields.io/github/stars/taigatappuri/AHC-Plaza?style=plastic) - ブラウザでテストを実行・確認するためのGUIツール。公式ジェネレータを使った入力ケースの生成やパラメータのチューニングなども可能。

      <div align="center">
        <img loading="lazy" src="../../images/cli/ahc_plaza.png" alt="ahc plaza">
      </div>

    - [pahcer-web](https://github.com/y-i/pahcer-web) ![GitHub Repo stars](https://img.shields.io/github/stars/y-i/pahcer-web?style=plastic) - ブラウザでテストを実行・分析するためのツール。

      <div align="center">
        <img loading="lazy" src="../../images/cli/pahcer_web.png" alt="pahcer web">
      </div>

- [psytester](https://github.com/FakePsyho/psytester) ![GitHub Repo stars](https://img.shields.io/github/stars/FakePsyho/psytester?style=plastic) - マルチスレッドを利用したテストの実行、スコアボードの表示、ユーザ定義のメタデータによるグループ化・フィルタリング、メトリクスに基づいた検索などができる。

## 複数の言語

- [ppdx999/atcoder-cli](https://github.com/ppdx999/atcoder-cli) ![GitHub stars](https://img.shields.io/github/stars/ppdx999/atcoder-cli?style=plastic) - サンプルのダウンロードとテスト、提出（一部手動を含む）ができる。C、C++、Python、Java、Haskell、Go、Rust、Zigに対応。

    !!! warning "注意"

        - (READMEの補足) 初めて利用するときは、[GHCup](https://www.haskell.org/ghcup/#)で Haskell の実行環境を準備し、`install.sh` や `build.sh` を実行する必要があると思われる。
        - [Tatamo/atcoder-cli](https://github.com/Tatamo/atcoder-cli)とサービス名は同じだが、導入方法・使い方・対応言語などが異なる。

- [toppoun/atc-rs](https://github.com/toppoun/atc-rs) ![GitHub stars](https://img.shields.io/github/stars/toppoun/atc-rs?style=plastic) - コンテスト単位でのソースコードの用意、入出力例のダウンロード、テスト、提出（コンテスト開催中のみ）ができる。C++、Python に対応している。
    - [作者による解説記事](https://qiita.com/toppoun/items/e720a5358f46d24667b7)

    <div align="center">
      <img loading="lazy" src="../../images/cli/atc_rs.gif" alt="atc rs">
    </div>

- [AtCoderFriends](https://github.com/nejiko96/at_coder_friends) ![GitHub stars](https://img.shields.io/github/stars/nejiko96/at_coder_friends?style=plastic) - サンプルのテスト・提出が[36言語](https://github.com/nejiko96/at_coder_friends/blob/master/docs/CONFIGURATION.md)に対応している。また、テンプレートコードの生成機能もある（RubyとC++、C#はデフォルトで対応しており、他の言語もプラグインで追加できる）。
- [Snowchains](https://github.com/qryxip/snowchains) ![GitHub stars](https://img.shields.io/github/stars/qryxip/snowchains?style=plastic) - サンプルケースのテスト、解答コードの提出に加えて、システムテストの取得もできる。C++とRustが利用可能。また、一部の機能を除いて、[Codeforces](https://codeforces.com/)、[yukicoder](https://yukicoder.me/)にも対応している。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/snowchains.gif" alt="snowchains">
    </div>

## Ruby

利用するときは、Rubyのパッケージ管理システムであるGemが必要。

- [GreenDay](https://github.com/QWYNG/green_day) ![GitHub stars](https://img.shields.io/github/stars/QWYNG/green_day?style=plastic) - サンプルケースのテスト、提出ができる。
    - [作者による紹介記事](https://qiita.com/QWYNG/items/0e2e6b72bd1969d0d751)

## Rust

利用するときは、RustとRustのビルドシステム・パッケージマネージャであるCargoが必要。

- [cargo-atcoder](https://github.com/tanakh/cargo-atcoder) ![GitHub stars](https://img.shields.io/github/stars/tanakh/cargo-atcoder?style=plastic) - サンプルケースのダウンロード、テスト、提出ができる。使い方が日本語で丁寧に説明されている。
    - [cargo-atcoder-vscode](https://github.com/himkt/cargo-atcoder-vscode) ![GitHub Repo stars](https://img.shields.io/github/stars/himkt/cargo-atcoder-vscode?style=plastic) - [Visual Studio Code](https://code.visualstudio.com/)のコマンドパレットから、コードのテスト・提出、タスクの実行ができる拡張機能。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/cargo_atcoder.gif" alt="cargo atcoder">
    </div>

- [cargo-compete](https://github.com/qryxip/cargo-compete) ![GitHub stars](https://img.shields.io/github/stars/qryxip/cargo-compete?style=plastic) - コンテストへの参加登録・サンプルケースの取得およびテスト、提出ができる。日本語のドキュメントも充実している(併せて、[作者による解説記事](https://qiita.com/qryxip/items/bff57848ac9310d27f1a)も参照されたい)。また、[Codeforces](https://codeforces.com/)や[yukicoder](https://yukicoder.me/)にも対応している。

    <div align="center">
      <img loading = "lazy" src="../../images/cli/cargo_compete.gif" alt="cargo compete">
    </div>
