# CLAUDE.md

AIエージェント(Claude Code / Codex など)がこのリポジトリで作業するときの指示書です。AGENTS.md はこのファイルへのリンクです。
共通の規約は https://github.com/aikuwahara/.github/blob/main/CONVENTIONS.md が正本です。作業の前に読んでください。ここには、このリポジトリ固有のことだけを書きます。

## 概要

GitHub のプロフィール(https://github.com/aikuwahara)の上に表示される自己紹介の README を置くリポジトリ。

## 検証コマンド(完了条件)

コードはないので、検証コマンドはない。PRの規約チェック(`conventions / check`)だけが CI で動く。

## 構成

```
README.md                              … プロフィールに表示される自己紹介
assets/                                … 紹介用の画像（明暗別の PNG とロゴの GIF）
.github/workflows/pr-conventions.yml   … PRの規約チェック(aikuwahara/.github の再利用ワークフローを @v1 で呼ぶ)
.github/dependabot.yml                 … GitHub Actions の更新
```

## 作業ルール

- **PRのマージは、オーナーの明示の指示があるまで行わない。** PRを作るところまでが作業
- マージを指示されたときの方法: スクワッシュ(規約 §3)
- main へ直接pushしない。作業ブランチ → PR
- ブランチ名は `<型>/<短い説明>`。`claude/…` や `codex/…` の自動名は、push する前に `git branch -m` で変える
- PRのタイトルは `<型>: <日本語の件名>`(60字以内、末尾に句点なし)。本文は既定のテンプレート https://github.com/aikuwahara/.github/blob/main/pull_request_template.md を写して埋め、`gh pr create --body-file` で出す
- AIが作ったコミットには `Co-Authored-By:` の行を付け、PR本文の末尾に使ったツールを1行で書く
- force push と、push 済みの履歴の書き換えはしない
- APIキー・トークン・パスワード・個人情報を、コード・ログ・PR・issue・コミットに書かない。見つけたら作業を止めて報告する
- 公開のPR・issue・コミットに、private リポジトリの名前や中身、ローカルのパス・ユーザー名・マシン名を書かない

## このリポジトリ固有の決まり

- 画像を更新するときは、明暗両方と代替テキストを確認する。ロゴは先頭コマだけでも読めるようにし、本文とリンクは画像がなくても読める形で残す
- README には、オーナーが確かめた事実だけを書く。経歴や実績を推測で足さない。オーナーが決めていない項目(学校名・団体名・連絡先など)は載せない
- 「つくったもの」には、公開済みのリポジトリだけを載せる(リンク切れを作らない)
- 勤務先や顧客の名前・案件の情報は書かない
