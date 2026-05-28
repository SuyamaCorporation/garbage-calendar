# ゴミ出しカレンダー

- rank: 92
- slug: garbage-calendar
- category: B-lifestyle
- bucket: practical
- date: 2026-05-29

## 機能
- 月-日 × ゴミ種別（可燃/不燃/プラ/紙/缶瓶/粗大）の曜日別設定
- 今日と明日のゴミをカード表示で強調
- 月カレンダーに色付きドット表示（前月/次月切替）
- 今日のセルにグリーン枠でハイライト
- 設定は即時 localStorage 保存

## 永続化
- localStorage キー: `garbage-calendar:settings` — 曜日(0=日〜6=土) × ゴミ種別配列

## 倫理ガード
- 商標を含まず（自治体名・サービス名は使用しない）
- 外部 API/外部フォント不使用、Tailwind CDN のみ
- 設定はローカル保存のみで外部送信なし
