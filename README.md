
# testing-app-practice

## 概要
COACHTECH 教材 Tutorial 10-5 「テスト ハンズオン演習」で作成した成果物です。
Laravelのテスト機能を使って、ユーザー作成テスト、メールアドレス重複テストの2つのテストを作成しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- PHPUnit(テスト)
- Eloquent/Factory

## 学んだこと
- `Feature`と`Unit`のテストファイルの作成方法
- `RefreshDatabase`の設定方法
- `User::factory()`を使ったテストユーザーの作成方法

## 動作確認
1. テストクラスを作成
2. `RefreshDatabase`の設定
3. ユーザー作成テストとメールアドレス重複テストの実装
4. `sail artisan test`でテストを実行
