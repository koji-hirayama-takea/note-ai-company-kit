# 「note会社」再現キット — Claude Codeで作るnote発信のAI組織

X集客・無料note・有料noteの3ラインを、Claude Code の **CLAUDE.md ＋ サブエージェント** で
半自動運用するための「丸ごとコピーして使える」キットです。

> このキットは、ある note 記事で紹介されていた「4部隊のAI組織」という考え方を、
> **実際に Claude Code で動く形に直して**まとめ直したものです。
> 記事には実在しないツール（`claude-code-company` など）が出てきますが、ここでは
> 本物の Claude Code 機能だけで同じことを実現します。違いは [docs/05-original-vs-real.md](docs/05-original-vs-real.md) に整理しています。

---

## 0. これは何をするものか（30秒で）

発信を続けるうえで一番つらい「毎日ゼロから手を動かす」を、4つの役割（部隊）に分けて
Claude Code に肩代わりさせます。あなたは **確認と判断だけ** をします。

```
X集客  →  無料note(信頼構築)  →  有料note(収益化)
 ↑              ↑                    ↑
Xバズ/X交流隊   無料note隊          有料note隊
```

| 部隊 | 役割 | 担当する動線 |
|---|---|---|
| Xバズポスト隊 | バズ投稿・記事投稿でXに流入を作る | 集客 |
| X交流隊 | いいね・リプ・引用で拡散力を上げる | 集客 |
| 無料note隊 | 教育コンテンツで信頼を作る | 信頼構築 |
| 有料note隊 | 構成・本文・販売ページで収益化 | 収益化 |

---

## 1. キットの中身

```
note-ai-company-kit/
├── README.md                         ← いま読んでいるファイル（全体の入口）
├── company/                          ← ★これを丸ごとコピーして作業フォルダにする
│   ├── CLAUDE.md                     ← 会社全体の方針（記入式テンプレ）
│   ├── .claude/
│   │   ├── agents/                   ← 4部隊 = Claude Codeのサブエージェント
│   │   │   ├── buzz-post.md
│   │   │   ├── engagement.md
│   │   │   ├── free-note.md
│   │   │   └── paid-note.md
│   │   └── commands/                 ← よく使う指示をスラッシュコマンド化
│   │       ├── morning.md            ← /morning  朝の一括起動
│   │       └── weekly.md             ← /weekly   週次の振り返り
│   ├── outputs/                      ← 各部隊の出力置き場
│   └── materials/                    ← 素材・参考情報置き場
└── docs/                             ← 詳しい手順・運用・トラブル対応
    ├── 01-setup-detailed.md          ← インストール〜起動（非エンジニア向けに丁寧）
    ├── 02-running-the-team.md        ← 部隊の動かし方・並列実行の“本当の方法”
    ├── 03-daily-runbook.md           ← 1日/週次の運用 runbook
    ├── 04-troubleshooting-faq.md     ← つまずきポイント・FAQ
    └── 05-original-vs-real.md        ← 元記事の記述 vs 実際に動く方法（訂正一覧）
```

---

## 2. クイックスタート（5分・要点だけ）

> 詳しい説明・画面付きの手順は [docs/01-setup-detailed.md](docs/01-setup-detailed.md) を見てください。

### 手順

```bash
# 1) Node.js が入っているか確認（v18以上推奨）
node -v

# 2) Claude Code をインストール（公式パッケージ）
npm install -g @anthropic-ai/claude-code

# 3) このキットの company/ を作業フォルダとしてコピー
#    例: デスクトップに note-company という名前で置く
cp -R company ~/Desktop/note-company
cd ~/Desktop/note-company

# 4) Claude Code を起動（このフォルダの CLAUDE.md と .claude/ を自動で読む）
claude
```

### 最初にやること（起動後）

1. `CLAUDE.md` を開いて、`{{ }}` の箇所（発信者キャラ・テーマ・禁止事項）を自分用に埋める。
2. Claude に試しにこう頼む:
   ```
   buzz-post サブエージェントで、今日のバズ投稿と記事投稿の案を作って。
   テーマは materials/today.txt にあります。
   ```
3. 出てきた案を確認 → 良ければ `outputs/` に保存させる → X に予約投稿。

これで「1部隊だけ動く」状態になります。慣れたら4部隊に広げてください。

---

## 3. 4部隊の使い方（1行ずつ）

Claude Code の起動中に、日本語で頼むだけで対応する部隊（サブエージェント）に振り分けられます。

```
# Xバズ投稿
buzz-post で今日の投稿案を作って。素材は materials/today.txt。

# X交流（対象ポストのURLを渡す）
engagement で、このポストへのリプ案と引用案を作って。対象: https://x.com/...

# 無料note
free-note で「{{今回のテーマ}}」の無料note構成と本文を作って。参考は materials/ref.txt。

# 有料note
paid-note で「{{テーマ}}」の有料note構成・本文・販売ページを作って。
```

並列で一気に回す方法（複数部隊を同時に動かす本当のやり方）は
[docs/02-running-the-team.md](docs/02-running-the-team.md) を参照。

---

## 4. 1日の流れ（社長 = あなたの作業）

| いつ | 時間 | やること |
|---|---|---|
| 朝 | 15〜20分 | `/morning` で各部隊を起動 → 出力を3点チェック（方向性/禁止事項/素材の歪み） |
| 昼〜夜 | 10〜15分 | `outputs/` の投稿案を確認 → 予約投稿。手直しは1投稿2〜3分 |
| 週1 | 30〜45分 | `/weekly` で振り返り → 次週素材を `materials/` に投入 → `CLAUDE.md` を更新 |

合計 **週4〜5時間前後**。詳細は [docs/03-daily-runbook.md](docs/03-daily-runbook.md)。

---

## 5. 精度を上げる唯一のコツ

**出力のたびに `CLAUDE.md` と各部隊ファイルを少しずつ更新し続ける。**

- 出力がズレたら → 定義を直す
- 禁止事項が効いていなければ → もっと具体的に書く
- 良い出力が出たら → その条件をファイルに追記する

完璧な定義を待つ必要はありません。**まず1部隊動かして、回しながら直す**のが正解の順番です。

---

## 6. 大事な前提（誇張なし）

- これは「必ず稼げる」方法ではありません。元記事にある月100万・2000万などの数字は**発信者の主張**であり、
  **再現性は保証されません**。出力品質は CLAUDE.md の設計・素材の質・確認の丁寧さで大きく変わります。
- 有料noteを作る部隊には、**「再現性を断言しない」「景品表示法に触れる表現を使わない」**を
  禁止事項として必ず入れています（[paid-note.md](company/.claude/agents/paid-note.md)）。
- X / note の各プラットフォーム規約・自動化ポリシーを守って運用してください
  （特に「いいね・リプの自動化」は規約に触れる場合があります。詳細は
  [docs/04-troubleshooting-faq.md](docs/04-troubleshooting-faq.md)）。

---

## 次に読む

- はじめての人 → [docs/01-setup-detailed.md](docs/01-setup-detailed.md)
- 並列で回したい → [docs/02-running-the-team.md](docs/02-running-the-team.md)
- 毎日の運用 → [docs/03-daily-runbook.md](docs/03-daily-runbook.md)
- 困ったら → [docs/04-troubleshooting-faq.md](docs/04-troubleshooting-faq.md)
- 元記事との違いを知りたい → [docs/05-original-vs-real.md](docs/05-original-vs-real.md)
