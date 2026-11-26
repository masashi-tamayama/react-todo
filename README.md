# React TODO アプリ

React の学習として作成したシンプルな TODO アプリです。

## 機能

- TODO の追加
- 未完了リストから「完了」へ移動
- 完了リストから「戻す」で未完了へ戻す
- TODO の削除
- 未完了の TODO が 5 個に達すると、入力欄と追加ボタンを無効化して警告を表示

## 使用技術

- React 19
- Vite
- oxlint

## 構成

```
src/
├── main.jsx                   エントリーポイント
├── Todo.jsx                   state と各処理を持つ親コンポーネント
├── style.css
└── components/
    ├── InputTodo.jsx          入力欄と追加ボタン
    ├── IncompleteTodos.jsx    未完了リスト
    └── CompleteTodos.jsx      完了リスト
```

## 使い方

```bash
npm install
npm run dev
```

ブラウザで `http://localhost:5173/` を開きます。

その他のコマンド:

```bash
npm run build    # 本番用ビルド
npm run lint     # oxlint で静的解析
```
