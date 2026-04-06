# Google カレンダー連携 — 実装案

## 1. 目的と前提

| 項目 | 方針 |
|------|------|
| **タスク** | 未完了時は Google にも反映できる。**完了したら Google 上の該当イベントは削除**し、**履歴・記録はアプリ（Supabase）のみ**に残す。 |
| **スケジュール** | **通常のカレンダー連携**（作成・更新・削除を Google と同期。詳細は「同期モード」で調整）。 |
| **編集** | **タスクもスケジュールも**、タイトル・説明・**日時・所要時間**などをアプリから編集でき、可能な範囲で Google に反映する。 |

**現状（本リポジトリ）**: `tasks` は `due_date` 等を持つが、Google Calendar 連携・OAuth・イベント ID の保持は**未実装**。本書は新規実装の設計メモである。

---

## 2. 概念モデル（タスク vs スケジュール）

実装を分かりやすくするため、アプリ内で次のどちらか（または両方）を区別する。

- **タスク連動（Task 同期）**  
  - 1 タスク ↔ Google の **1 イベント**（または「終日 + 説明」など）として扱う。  
  - **完了時**: `events.delete` で Google から削除。**DB の `tasks` 行は `status=done` のまま保持**（削除しない）。

- **スケジュール連動（Schedule / 固定予定）**  
  - 会議・予定ブロックなど。**完了概念を持たない**か、完了しても「予定としての記録」を残したい場合は **Google にも残す**運用が自然。  
  - ユーザー要件が「スケジュールは普通に連携」の場合、**双方向または「アプリ主・Google 反映」**のいずれかを設定で選べるとよい（後述）。

「タスク完了で Google から消す」は **タスク同期種別にのみ適用**し、スケジュール行には適用しないのが明確。

---

## 3. データベース案（Supabase）

### 3.1 拡張フィールドまたはマッピングテーブル

**案 A（シンプル）**: `tasks` に列を追加

- `google_calendar_id`（ユーザーが連携したカレンダー ID。省略時は primary）
- `google_event_id`（TEXT, nullable）— 未同期なら NULL
- `sync_kind`（`none` | `task_block` | …）— 完了時に削除対象か判定

**案 B（柔軟）**: 別テーブル `calendar_event_links`

- `id`, `user_id`, `entity_type`（`task` | `schedule`）, `entity_id`（UUID）  
- `google_event_id`, `calendar_id`, `etag`, `last_synced_at`, `sync_direction`  
- 1 エンティティに複数イベント（繰り返し等）が要る場合に拡張しやすい。

**推奨**: まずは **案 A で MVP**、スケジュールを別エンティティにするなら **案 B** に寄せる。

### 3.2 スケジュール用エンティティ（新規）

要件が「タスクとスケジュールで挙動が違う」なら、**`schedules`（仮）テーブル**を用意する。

- `id`, `user_id`, `goal_id`（任意）, `title`, `description`, `start_at`, `end_at`, `timezone`, `google_event_id`, `created_at`, `updated_at`
- **完了フラグを持たない**、または `cancelled` のみ（キャンセル時は Google からも削除）

タスクとスケジュールで UI・同期ルートを分離できる。

---

## 4. 認証・バックエンド

| 方式 | 内容 |
|------|------|
| **OAuth 2.0** | Google Calendar API 用 scope（例: `https://www.googleapis.com/auth/calendar.events`）。 |
| **トークン保管** | **リフレッシュトークンはクライアントに置かず**、Supabase の `user_secrets` 相当、または **Edge Function + Vault/暗号化カラム**に保存。 |
| **API 呼び出し** | モバイルから直接 Google に叩かせず、**Edge Function** 経由で `insert/update/delete` すると、シークレット漏洩と CORS を抑えやすい。 |

---

## 5. 同期ロジック（要点）

### 5.1 タスク — 未完了 → Google に出す

1. ユーザーが「カレンダーに表示」を ON、またはデフォルト ON。  
2. `tasks` 作成/更新時に、**due_date + 所要**からイベント `start`/`end` を決定（終日のみ、などポリシーを固定）。  
3. `events.insert` または `events.update`、返却 `id` を `google_event_id` に保存。

### 5.2 タスク — 完了 → Google から削除・アプリのみ記録

1. 既存の `toggle_task_done`（または同等 RPC）の**成功後**に、非同期ジョブまたは同一リクエスト内で:  
   - `google_event_id` が非 NULL なら `events.delete(calendarId, eventId)`  
   - 成功後に `google_event_id = NULL`（または「削除済み」を示すフラグのみ残す）  
2. **タスク行自体は削除しない**（`status=done`, `done_at` 保持）。  
3. **Google 削除失敗**（ネットワーク、権限、既に手動削除済み）:  
   - リトライキューに積む、または `google_event_id` をクリアして「ローカル整合のみ」にフォールバック（要ログ）。

### 5.3 スケジュール — 通常連携

- **双方向**にする場合: Periodic または Webhook（Push 通知チャネル）で Google の変更を取り込む。実装コストは高め。  
- **MVP**: **アプリ → Google 一方向** + 設定画面で「Google で編集した内容は次回同期で上書きされうる」旨を表示。  
- 後から **incremental sync** または「読み取り専用ミラー」を追加。

### 5.4 編集（時間・内容）

- **タスク**: 既存の `updateTask` + 同期フラグ ON なら `events.patch`（`google_event_id` あり）。  
- **スケジュール**: `start_at`/`end_at`/タイトル変更 → 同様に `patch`。  
- **繰り返しイベント**は MVP では非対応または「単発のみ」と割り切る。

---

## 6. クライアント（Expo）UI 案

- **設定**: Google 連携、デフォルトカレンダー、タスクを「いつ」のブロックとして出すか（例: due 日の 9:00–10:00）。  
- **目標詳細 / タスク行**: 日時編集、説明編集、**「カレンダーに反映」トグル**。  
- **スケジュール画面**（新規）: 週/日ビューは後回しでも、**フォームで開始・終了・タイトル**を編集し保存時に同期。  
- **完了操作**: 既存の完了トグルをそのまま利用。完了後はカレンダー上には出ないことを説明文で明示。

---

## 7. 競合・エッジケース

| ケース | 対応案 |
|--------|--------|
| ユーザーが Google 側でイベントを手動削除 | 次回アプリからの更新で `404` → `google_event_id` をクリアし再作成、または再リンク UI。 |
| オフラインで完了 | ローカルキューに「完了 + Google 削除」を積み、オンライン復帰時に実行。 |
| 同一タスクの二重イベント | `google_event_id` を一意に保ち、更新は常に patch。 |
| タイムゾーン | DB は **UTC + IANA tz** を保持し、Google API は RFC3339 で送る。 |

---

## 8. 実装フェーズ（推奨順）

1. **OAuth + Edge Function** でイベント 1 件の create/delete を検証。  
2. **`tasks` に `google_event_id` + 完了時 delete** を接続。  
3. **タスク編集時の patch** と設定 UI。  
4. **`schedules` テーブル + 通常連携**（タスクと分離）。  
5. （任意）双方向同期・繰り返し・複数カレンダー。

---

## 9. 参考 API（Google Calendar）

- Events: `insert`, `get`, `patch`, `delete` — [Calendar API v3 Events](https://developers.google.com/calendar/api/v3/reference/events)

---

## 10. まとめ

- **タスク完了 = Google イベント削除 + アプリ DB に完了記録を残す** を同期レイヤの中心ルールにする。  
- **スケジュールは別エンティティまたは `sync_kind` で区別**し、「普通の連携」として update を継続。  
- **トークンはサーバ側**、**イベント ID は DB にマッピング**、**編集は patch で一貫**させると、時間調整・内容変更の要件を満たしやすい。
