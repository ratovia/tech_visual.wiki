## ◆user モデル

**●ユーザーテーブル**
ログインに必要なアカウント情報を入れておく。

| Column     | Type   | Options                  |
| :--------- | :----- | :----------------------- |
| name       | string | null: false              |
| email      | string | null: false,unique: true |
| password   | string | null: false              |
| admin      | bool   |                          |

## ◆Checkbox モデル

**●チェックボックス管理テーブル**
シフト組に使用するチェックボックスの制約を管理する

| Column     | Type   | Options                  |
| :--------- | :----- | :----------------------- |
| name       | string | null: false              |
| checked    | boolean| null: false              |

## ◆WorkRole モデル

**●作業役割管理テーブル**
作業役割を管理するテーブル。どの作業や仕事を対応するかを管理する。

| Column     | Type   | Options                  |
| :--------- | :----- | :----------------------- |
| name       | string | null: false              |
| checked    | boolean| null: false              |

## ◆Shift モデル
**●シフトテーブル**
シフトの情報を格納する

| Column     | Type    | Options                  |
| :--------- | :-----  | :----------------------- |
| workrole_id       | string  | null: false              |
| shift_in_at   | integer | null: false,unique: true |
| shift_out_at   | string  | null: false              |
| user_id       | integer |                          |

## ◆Resource モデル
**●リソーステーブル**
合計リソース、必要リソースの情報を格納する

| Column     | Type    | Options                  |
| :--------- | :-----  | :----------------------- |
| target       | string  | null: false              |
| at_0   | integer | null: false,unique: true |
| at_0   | integer | null: false,unique: true |
| at_0   | integer | null: false,unique: true |
| at_0   | integer | null: false,unique: true |
| at_0   | integer | null: false,unique: true |
v
| at_0   | integer | null: false,unique: true |
| at_0   | integer | null: false,unique: true |
v
v
| at_0   | integer | null: false,unique: true |
v
v
| at_0   | integer | null: false,unique: true |
| shift_out_at   | string  | null: false              |
| user_id       | integer |                          |

