# testing-app-practice

## 概要
COACHTECH 教材 Tutorial 10-5「テスト ハンズオン演習」で作成した成果物です。
Laravelのテスト機能を使ってユーザー作成機能を作成した

## 使用技術
- PHP 8.x
- Laravel 10.x
- PHPUnit（テスト）
- Eloquent / Factory


## 学んだこと
- assertDatabaseHas() や expectException() の使い方
- 何故か｛｝の個数がおかしかったため発見するのが大変だった
- チェックマークとしてテスト結果が出力されることを知った

## 動作確認
sail artisan test --filter UserTest　を実行して確認した
