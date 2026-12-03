# 図書館の貸出のコマンドデータモデル

利用者と窓口の職員が貸出の経過を確かめられるよう、借りた人と返却の約束、その貸出で起きた出来事を残す。業務上の判断は、貸出の業務知識が定める。 [図書館の貸出の業務知識](business-knowledge.example.md)

## 貸出と、貸出で起きた出来事

![一件の貸出に、その貸出で起きた出来事が一件以上つながる](.assets/library-loan-er.drawio.svg)

| 関係元 | 関係先 | 多重度 | 意味 |
|---|---|---|---|
| `loans` | `loan_base_events` | 1対1以上 | 貸出で起きたこと |

## 残す事実

一回の貸出に、その回に決まった返却期限を残す。貸出・延滞・返却の各事実は、起きた時点と貸出内の順番を保存する。

| 系列 | 性質 | 論理テーブル | 保存表現 | 根拠 |
|---|---|---|---|---|
| リソース系 | 業務 | `loans` | 現在状態 | 返却期限 |
| イベント系 | 業務 | `loan_base_events` | イベント列 | 貸出の経過を後から説明できる |

## テーブル定義

### `loans`（貸出）

一行は一回の貸出を表す。その回で決まった返却期限を保持する。

| 列 | 型 | キー | 意味 |
|---|---|---|---|
| `loan_id` | id | PK | 貸出 |
| `user_number` | text | | 借りた利用者 |
| `book_number` | text | | 借りた本 |
| `due_on` | date | | 返却期限 |

#### 業務制約: 一冊の未返却貸出は一件

貸出または延滞の出来事までが記録され、返却が記録されていない貸出は、一冊の本につき一件までである。

### `loan_base_events`（貸出に起きたこと）

一行は一回の出来事を表す。出現した順番と時点を保持し、出来事の列からその貸出の状態を求める。

| 列 | 型 | キー | 意味 |
|---|---|---|---|
| `event_id` | id | PK | イベント |
| `loan_id` | id | FK | 貸出 |
| `event_type` | text | | lent / returned / marked_overdue |
| `version` | integer | | 貸出内の順序 |
| `occurred_at` | timestamp | | 起きた時点 |

#### 業務制約: 貸出の経過を後から説明できる

各貸出の出来事の順序は貸出内で一意とし、返却後も貸出とすべての出来事を残す。

## 操作で残る事実

本を貸したときは、貸出と貸した出来事を一緒に残す。延滞と返却では、それぞれの出来事を一件加える。拒まれた行いでは、貸出も出来事も変わらない。

## 並行実行で必要な保証

同じ本を同時に貸そうとした場合も、同じ本に未返却の貸出が重ならない。競合の範囲は一冊の本に対するすべての貸出である。 [業務知識の制約「一冊の未返却貸出は一件」](business-knowledge.example.md#一冊の未返却貸出は一件)

## 業務知識のBDDとの対応

| 業務知識のBDD | この資料のBDD |
|---|---|
| BDD-001 | BDD-101 |
| BDD-002 | BDD-102 |
| BDD-003 | BDD-103 |
| BDD-004 | BDD-104 |
| BDD-005 | BDD-105 |

## BDD

### [BDD-101] 新しい貸出と、貸した事実が一緒に残る

```gherkin
Given: 本 B-1001 は貸出前で、利用者 U-0001 は貸出を受けられる
When: 窓口の職員が2026年10月1日に利用者 U-0001 に本 B-1001 を貸す
Then: 返却期限が2026年10月15日の貸出と、本を貸した事実が残る
```

#### データの状態

**Before**

**`loans`**

| loan_id | user_number | book_number | due_on |
|---|---|---|---|
| （行なし） | | | |

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| （行なし） | | | | |

**After**

**`loans`**

| loan_id | user_number | book_number | due_on |
|---|---|---|---|
| **L-001** | **U-0001** | **B-1001** | **2026年10月15日** |

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| **E-001** | **L-001** | **lent** | **1** | **2026年10月1日 10:00** |

### [BDD-102] 同じ本の貸出を断ると、新しい貸出が残らない

```gherkin
Given: 利用者 U-0001 の本 B-1001 の貸出は延滞である
When: 窓口の職員が利用者 U-0002 に本 B-1001 を貸そうとする
Then: 本を貸せず、利用者 U-0001 の貸出とその経過だけが残る
  NOTE: Rule: 一冊の未返却貸出は一件
    Reason: 本 B-1001 は利用者 U-0001 からまだ返っていない
```

#### データの状態

**Before**

**`loans`**

| loan_id | user_number | book_number | due_on |
|---|---|---|---|
| L-001 | U-0001 | B-1001 | 2026年10月15日 |

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |

**After**

**`loans`**

| loan_id | user_number | book_number | due_on |
|---|---|---|---|
| L-001 | U-0001 | B-1001 | 2026年10月15日 |

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |

### [BDD-103] 延滞になった事実が貸した事実の次に残る

```gherkin
Given: 利用者 U-0001 の本 B-1001 の返却期限は2026年10月15日で、その日が終わっても本は返っていない
When: 2026年10月16日になる
Then: 貸した事実に続いて延滞になった事実が残る
```

#### データの状態

**Before**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |

**After**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| **E-002** | **L-001** | **marked_overdue** | **2** | **2026年10月16日 00:00** |

### [BDD-104] 延滞の貸出を返すと、元の経過に返却の事実が加わる

```gherkin
Given: 利用者 U-0001 の本 B-1001 の貸出は延滞である
When: 利用者 U-0001 が本 B-1001 を2026年10月20日に返す
Then: 貸出は返却済みになり、貸したこと、延滞になったこと、返したことを順に確かめられる
```

#### データの状態

**Before**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |

**After**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |
| **E-003** | **L-001** | **returned** | **3** | **2026年10月20日 11:00** |

### [BDD-105] 本人以外の返却を断ると、返した事実が残らない

```gherkin
Given: 利用者 U-0001 の本 B-1001 の貸出は延滞である
When: 利用者 U-0002 が本 B-1001 を返そうとする
Then: 本を返せず、貸したことと延滞になったことだけが残る
  NOTE: Rule: 本を返せるのは借りた本人
    Reason: 本 B-1001 を借りたのは利用者 U-0001 である
```

#### データの状態

**Before**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |

**After**

**`loan_base_events`**

| event_id | loan_id | event_type | version | occurred_at |
|---|---|---|---|---|
| E-001 | L-001 | lent | 1 | 2026年10月1日 10:00 |
| E-002 | L-001 | marked_overdue | 2 | 2026年10月16日 00:00 |
