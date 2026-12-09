# Kiro Native for OMP — 日本語

[English](../../README.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-CN.md)

Kiro Native for OMPは、KiroのストリーミングAPIをOh My Piに接続するTypeScript製プロバイダー拡張です。AWS Builder IDのデバイスログインと、モデル一覧の取得に対応します。

> このページは概要と導入案内であり、README全体の翻訳ではありません。詳しい手順と最新の制約は元の文書を参照してください。

このリポジトリは [dbc-hbin/kiro-native-omp](https://github.com/dbc-hbin/kiro-native-omp) のフォークです。原作者・貢献者・ライセンスの表示は元の文書に従います。

## できること

- index.tsがkiro-nativeプロバイダーをOMPに登録します。
- AWS eventstreamのGenerateAssistantResponseを利用するストリーミング。
- 同梱モデル一覧と、ログイン後に取得・キャッシュするモデル一覧。

## 始め方

1. OMPを利用できる環境でこのリポジトリを取得し、[導入手順](../../README.md#install)を確認します。
2. READMEの `bun install` と拡張ディレクトリへの登録手順を実施するか、 `omp -e "$PWD/index.ts"` で拡張を指定します。
3. `omp login kiro-native` で認証し、`omp models refresh kiro-native` で利用可能なモデルを更新します。

## 環境と制約

単独のコーディングエージェントではなく、OMP側の拡張機構が必要です。モデルや認証の利用範囲はKiroアカウントに依存します。

Kiroはクレジットを報告しますが、出力トークンはローカル推定です。入力・キャッシュトークンは0のままで、キャッシュヒット率の厳密な指標にはなりません。現在のスナップショットにはLICENSEファイルがありません。

## よくある質問

### 別のコア実装をチェックアウトする必要がありますか？

READMEでは拡張自体は自己完結し、index.tsが登録を行うと説明されています。ただし実行ホストとしてOMPが必要です。

### 利用量のトークン表示は実測ですか？

いいえ。出力トークンはOMPのトークナイザーによる推定で、入力・キャッシュトークンは報告されません。

## 関連資料

- [英語の導入・認証手順](../../README.md)
- [プロバイダー登録](../../index.ts)
- [開発依存関係](../../package.json)
