# 01. セットアップ（はじめての人向け・丁寧版）

ターミナルを触ったことがなくても進められるよう、1ステップずつ説明します。
詰まったら [04-troubleshooting-faq.md](04-troubleshooting-faq.md) を見てください。

---

## ステップ0. 「ターミナル」を開く

- **Mac**: 「アプリケーション」→「ユーティリティ」→「ターミナル」を開く。
  （またはランチャーで「ターミナル」と検索）
- **Windows**: スタートメニューで「コマンドプロンプト」または「PowerShell」を開く。
  - もしくはフォルダを開いた状態で、アドレスバーに `cmd` と入力して Enter すると、
    そのフォルダでコマンドプロンプトが開きます。

ターミナルは「文字でパソコンに指示を出す画面」です。怖くありません。

---

## ステップ1. Node.js が入っているか確認する

Claude Code は Node.js という土台の上で動きます。まず入っているか確認します。

ターミナルに次を打って Enter:

```bash
node -v
```

- `v18.0.0` のように**数字が表示されたらOK**（18以上が望ましい）。
- `command not found` などと出たら未インストール。
  → [nodejs.org](https://nodejs.org) を開き、「LTS」版をダウンロードして入れてから、
    ターミナルを開き直してもう一度 `node -v`。

---

## ステップ2. Claude Code をインストールする

次を打って Enter:

```bash
npm install -g @anthropic-ai/claude-code
```

> ⚠️ 元記事には `@anthropic-ai/claude-code-company` というパッケージや
> `claude-company` というコマンドが出てきますが、**これらは実在しません**。
> 公式パッケージは上の `@anthropic-ai/claude-code` だけです。
> 詳しくは [05-original-vs-real.md](05-original-vs-real.md)。

インストールが終わったら、次で起動できるか確認:

```bash
claude
```

初回はログイン（ブラウザが開いてサインイン）を求められます。指示に従ってください。
チャット画面が出れば成功です。いったん `Ctrl + C` を2回、または `/exit` で抜けます。

> Claude Code を使うには Anthropic のアカウントと、Claude Pro/Max などの
> 対応プランまたは API クレジットが必要です。料金プランは画面の案内に従ってください。

---

## ステップ3. このキットを作業フォルダにする

このキットの `company/` フォルダが、あなたの「note会社」の本体です。
好きな場所にコピーします。デスクトップに `note-company` という名前で置く例:

**Mac:**
```bash
cp -R /パス/to/note-ai-company-kit/company ~/Desktop/note-company
cd ~/Desktop/note-company
```

**Windows (PowerShell):**
```powershell
Copy-Item -Recurse "C:\パス\to\note-ai-company-kit\company" "$HOME\Desktop\note-company"
cd "$HOME\Desktop\note-company"
```

> `cd` は「そのフォルダに移動する」コマンドです。
> 以降の作業は必ずこの `note-company` フォルダの中で行います。

---

## ステップ4. 起動して中身が読まれているか確認

フォルダの中で起動:

```bash
claude
```

起動したら、こう聞いてみてください:

```
このフォルダの CLAUDE.md を読んで、どんな組織か3行で説明して。
あと、使える部隊（サブエージェント）の一覧も教えて。
```

- CLAUDE.md の内容を要約してくれて、`buzz-post / engagement / free-note / paid-note`
  の4部隊が挙がれば、**フォルダ・CLAUDE.md・サブエージェントが正しく認識されています**。
- 部隊が出てこない場合は、`.claude/agents/` フォルダが正しい場所にあるか確認
  （[04-troubleshooting-faq.md](04-troubleshooting-faq.md) Q3）。

---

## ステップ5. CLAUDE.md を自分用に書き換える

`CLAUDE.md` をエディタ（メモ帳・VS Code など）で開き、`{{ }}` の箇所を埋めます。
**特に「発信者のキャラクター設定」は最重要**。ここがブレると全部隊の出力がブレます。

最低限、次の3つだけでも埋めれば動き始めます:
1. 一人称・語尾（例: 「僕」「です・ます」）
2. 読者は誰か（例: 副業を始めたい会社員）
3. NGワード（例: 「誰でも」「絶対稼げる」）

完璧を目指さなくてOK。**動かしながら直す**のが正解です。

---

## ステップ6. 1部隊だけ動かしてみる（最初の成功体験）

`materials/today.example.txt` を参考に、`materials/today.txt` を作って今日のテーマを書きます。
そして Claude にこう頼みます:

```
buzz-post で、今日のバズ投稿3案と記事投稿2案を作って。素材は materials/today.txt。
```

投稿案が出てきたら成功です。気に入ったら:

```
1案目を outputs に保存して。
```

---

ここまでできたら、次は [02-running-the-team.md](02-running-the-team.md) で
**4部隊をまとめて・並列で動かす方法**に進みます。
