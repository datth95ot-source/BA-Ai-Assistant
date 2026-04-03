# Basic Design Spec — Course Management (コース管理)
**Project:** Tools System (Independent)
**Version:** 1.0
**Date:** 2026-04-03
**Author:** Senior BA AI Assistant
**Status:** Draft for Review

---

## 1. Change Overview

| Item | Detail |
|---|---|
| **CR Type** | New Feature + System Refactoring |
| **Background** | Fully decouple the Tools system from Admint |
| **Key Changes** | Add Course Management / Remove Admint integration / Remove mode selection |

### Impact Summary

| Screen | Change Type | Detail |
|---|---|---|
| Tenant Management | 🔧 Modify | Remove `単独利用 / admintTV連携利用` radio buttons |
| Q&A Edit | 🔧 Modify | Remove `入力オプション` section entirely |
| **Course Management** | 🆕 New | Course list, create, and edit screens |
| Auth (Login) | ✅ Clone | No longer depends on Admint — uses Tools-native authentication |

---

## 2. User Role Matrix

| Feature | System Admin (DCI) | Tenant User |
|---|---|---|
| Tenant Company CRUD | ✅ | ❌ |
| Tenant User CRUD | ✅ | ❌ |
| Course Management | ❌ | ✅ |
| Survey / Q&A / Live Survey | ❌ | ✅ |
| Portal Access | ❌ | ❌ |
| **Portal (Anonymous)** | — | — |

---

## 3. Overall Screen Flow

```mermaid
flowchart TD
    subgraph SA["🔵 SYSTEM ADMIN CONSOLE"]
        SA1[Login] --> SA2[Tenant Company List]
        SA2 -->|新規 / 編集| SA3[Tenant Create / Edit]
        SA2 -->|ユーザー管理| SA4[Tenant User List]
        SA4 -->|新規登録| SA5[Tenant User Create]
        SA3 -.->|Removed: 単独利用/admintTV連携ラジオ| SA3X[🗑️ REMOVED]
    end

    subgraph TC["🟢 TENANT CONSOLE"]
        TC1[Login] --> TC2[Dashboard]
        TC2 --> TC3[Course List]
        TC3 -->|新規登録| TC4[Course Create]
        TC3 -->|編集| TC5[Course Edit]
        TC3 -->|Publish toggle| TC6{Confirm}
        TC6 -->|公開 ON| TC7[Generate Portal URL]
        TC6 -->|公開 OFF| TC8[Invalidate Portal URL]
        TC3 -->|Delete| TC9{Confirm Delete}
        TC9 -->|OK| TC3
        TC2 --> TC10[Survey Management]
        TC2 --> TC11[Q&A Management]
        TC2 --> TC12[Live Survey Management]
        TC10 & TC11 & TC12 -.->|Content ID linked to Course| TC3
    end

    subgraph PO["🟠 PORTAL — Anonymous"]
        PO1["Access URL\nhttps://portal.tools.com/course/{course_id}"]
        PO1 --> PO2{Course 公開?}
        PO2 -->|NO| PO3[Error: コースが見つかりません]
        PO2 -->|YES| PO4[Nickname Input Screen]
        PO4 --> PO5{Content Type}
        PO5 -->|Survey| PO6[Survey Component]
        PO5 -->|Q&A| PO7[Q&A Component]
        PO5 -->|Live Survey| PO8[Live Survey Component]
    end
```

---

## 4. Sequence Diagrams

### 4-1. System Admin — Tenant & User Creation Flow

```mermaid
sequenceDiagram
    actor SA as System Admin
    participant UI as Admin Console UI
    participant API as Tools API
    participant DB as Tools DB

    SA->>UI: Login (subdomain + username + password)
    UI->>API: POST /auth/login
    API->>DB: Verify credentials
    DB-->>API: User record
    API-->>UI: JWT Token
    UI-->>SA: Dashboard displayed

    SA->>UI: Tenant List → 新規作成
    UI-->>SA: Tenant Create Form displayed
    SA->>UI: Fill in (会社名, 住所, サブドメイン, 担当者, TEL, Mail)
    UI->>API: POST /tenants
    API->>DB: INSERT tenant (auto-generate tenant_id)
    DB-->>API: tenant_id = T-001
    API-->>UI: 201 Created
    UI-->>SA: Row added to list + success message

    SA->>UI: Tenant detail → 利用者登録
    UI-->>SA: User Create Form (テナント field pre-filled, read-only)
    SA->>UI: Fill in (姓名, username, password, mail)
    UI->>API: POST /tenants/{tenant_id}/users
    API->>DB: INSERT tenant_user
    DB-->>API: OK
    API-->>UI: 201 Created
    UI-->>SA: Success message displayed
```

---

### 4-2. Tenant Console — Course Create & Publish Flow

```mermaid
sequenceDiagram
    actor TU as Tenant User
    participant UI as Tenant Console UI
    participant API as Tools API
    participant DB as Tools DB

    TU->>UI: Login (username + password)
    UI->>API: POST /auth/tenant/login
    API->>DB: Verify tenant_user credentials
    DB-->>API: user record + tenant_id
    API-->>UI: JWT Token (scoped to tenant_id)
    UI-->>TU: Dashboard displayed

    Note over TU,DB: Create new Course
    TU->>UI: Course List → 新規登録
    UI-->>TU: Course Create Form displayed
    TU->>UI: Enter Course Name
    TU->>UI: Select Content Type (Survey / Q&A / Live Survey)
    UI->>API: GET /tenants/{tenant_id}/surveys (or /qa / /live-surveys)
    API->>DB: SELECT content list by tenant
    DB-->>API: Content list
    API-->>UI: Populate dropdown options
    TU->>UI: Select Content from dropdown
    TU->>UI: Click 保存
    UI->>API: POST /tenants/{tenant_id}/courses
    API->>DB: INSERT course (auto-generate course_id, status = 非公開)
    DB-->>API: course_id = C-0001
    API-->>UI: 201 Created
    UI-->>TU: Return to list + success message

    Note over TU,DB: Publish Course
    TU->>UI: Course List → toggle 公開 ON
    UI-->>TU: Confirm Dialog: 「このコースを公開しますか？」
    TU->>UI: Click OK
    UI->>API: PATCH /courses/{course_id}/publish
    API->>DB: UPDATE course SET status = '公開'
    API->>API: Generate Portal URL = https://portal.tools.com/course/{course_id}
    DB-->>API: OK
    API-->>UI: { portal_url: "https://portal.tools.com/course/C-0001" }
    UI-->>TU: Portal URL displayed + 📋 copy button

    Note over TU,DB: Unpublish Course
    TU->>UI: Toggle 公開 OFF
    UI-->>TU: Confirm Dialog: 「非公開にするとURLが無効になります。よろしいですか？」
    TU->>UI: Click OK
    UI->>API: PATCH /courses/{course_id}/unpublish
    API->>DB: UPDATE course SET status = '非公開'
    DB-->>API: OK
    API-->>UI: Success
    UI-->>TU: Portal URL column changes to「—」
```

---

### 4-3. Portal — Anonymous User Access Flow

```mermaid
sequenceDiagram
    actor U as Anonymous User
    participant BR as Browser
    participant API as Tools API
    participant DB as Tools DB

    U->>BR: Navigate to https://portal.tools.com/course/{course_id}
    BR->>API: GET /portal/courses/{course_id}
    API->>DB: SELECT course WHERE course_id AND status = '公開'

    alt Course not found or 非公開
        DB-->>API: Not found
        API-->>BR: 404
        BR-->>U: Error screen: 「コースが見つかりません」
    else Course is 公開
        DB-->>API: course + content_type + content_id
        API-->>BR: 200 { content_type, content_id, course_name }
        BR-->>U: Nickname input screen displayed

        U->>BR: Enter nickname → click 入力
        BR->>API: POST /portal/courses/{course_id}/join { nickname }
        API->>DB: INSERT session (nickname, course_id, joined_at)
        DB-->>API: session_token
        API-->>BR: { session_token, content_type, content_data }

        alt content_type = Survey
            BR-->>U: Survey component displayed
            U->>BR: Fill in answers → submit
            BR->>API: POST /portal/surveys/{survey_id}/answers { session_token, answers[] }
            API->>DB: INSERT survey_answers
            DB-->>API: OK
            API-->>BR: Completion message displayed

        else content_type = Q&A
            BR-->>U: Q&A component displayed
            U->>BR: Type question → submit
            BR->>API: POST /portal/qa/{qa_id}/questions { session_token, nickname, question }
            API->>DB: INSERT qa_question
            DB-->>API: OK
            API-->>BR: Submission confirmed
            Note over BR,DB: Tenant User monitors questions in Console in real-time,<br/>marks 採用, and sends replies

        else content_type = Live Survey
            BR-->>U: Live Survey component displayed
            Note over BR,DB: Tenant User opens questions one by one from Console
            BR->>API: GET /portal/live-surveys/{ls_id}/current-question (polling or WebSocket)
            API-->>BR: Currently active question
            U->>BR: Select answer → submit
            BR->>API: POST /portal/live-surveys/{ls_id}/answers { session_token, question_id, answer }
            API->>DB: INSERT live_survey_answer
            DB-->>API: OK
            Note over BR,DB: Tenant Console shows aggregated results and advances to next question
        end
    end
```

---

## 5. Screen Definition — Course Management

### 5-1. B-01 Course List (コース一覧)

#### Screen Overview

| Item | Detail |
|---|---|
| Screen ID | B-01 |
| Screen Name | コース一覧 |
| Target User | Tenant User |
| URL | /console/courses |
| Access | Via left navigation menu after login |

#### Search Filter Area

| No | Label | Control | DataType | Note |
|---|---|---|---|---|
| 1 | コースID | Text Input | VARCHAR(20) | Partial match |
| 2 | コース名 | Text Input | VARCHAR(100) | Partial match |
| 3 | コンテンツ種別 | Dropdown | ENUM | 全て / アンケート / ライブQ&A / ライブアンケート |
| 4 | 公開状態 | Dropdown | ENUM | 全て / 公開 / 非公開 |

#### List Table Definition

| Column | Content | Sortable |
|---|---|---|
| コースID | Auto-generated (e.g. C-0001) | ✅ |
| コース名 | Registered course name | ✅ |
| コンテンツ種別 | アンケート / ライブQ&A / ライブアンケート | ✅ |
| コンテンツタイトル | Title of the linked content | — |
| 公開状態 | 公開 / 非公開 (toggle switch) | ✅ |
| Portal URL | When 公開: URL + 📋 copy button / When 非公開: — | — |
| 操作 | ✏️ Edit / 🗑️ Delete | — |

#### Button Definitions

| Button | Action | Condition |
|---|---|---|
| 新規登録 | Navigate to B-02 (create mode) | Always visible |
| 公開 toggle ON | Show Confirm dialog → call PATCH publish API | Only when status = 非公開 |
| 公開 toggle OFF | Show Confirm dialog → call PATCH unpublish API | Only when status = 公開 |
| ✏️ Edit | Navigate to B-02 (edit mode) | Always visible |
| 🗑️ Delete | Show Confirm dialog → call DELETE API | Only when status = 非公開 |

#### Business Rules

| Rule ID | Content |
|---|---|
| BR-C01 | Course ID is auto-incremented per Tenant (C-0001, C-0002, ...) |
| BR-C02 | A 公開 course cannot be deleted. Error message must be displayed |
| BR-C03 | Switching to 非公開 immediately invalidates the Portal URL |
| BR-C04 | A course without linked content cannot be published |

#### Message Matrix

| Code | Type | Message |
|---|---|---|
| MSG-C001 | INFO | コースを登録しました |
| MSG-C002 | INFO | コースを更新しました |
| MSG-C003 | INFO | コースを削除しました |
| MSG-C004 | INFO | コースを公開しました。Portal URLを確認してください |
| MSG-C005 | INFO | コースを非公開にしました。Portal URLは無効になりました |
| MSG-C006 | ERROR | 公開中のコースは削除できません |
| MSG-C007 | ERROR | コンテンツが設定されていないため公開できません |
| MSG-C008 | WARN | 非公開にすると現在のPortal URLが無効になります。よろしいですか？ |

---

### 5-2. B-02 Course Create / Edit (コース登録・編集)

#### Screen Overview

| Item | Detail |
|---|---|
| Screen ID | B-02 |
| Screen Name | コース登録・編集 |
| Target User | Tenant User |
| URL (Create) | /console/courses/new |
| URL (Edit) | /console/courses/{course_id}/edit |

#### Control Definitions

| No | Label | Control | DataType | MaxLen | Required | Default | Validation |
|---|---|---|---|---|---|---|---|
| 1 | コースID | Text (Read-only) | VARCHAR(20) | 20 | — | Auto-generated | Display only |
| 2 | コース名 | Text Input | VARCHAR(100) | 100 | ✅ | — | Required check |
| 3 | コンテンツ種別 | Radio Button | ENUM | — | ✅ | — | Required check |
| 4 | コンテンツ | Dropdown | VARCHAR(20) | — | ✅ | — | Enabled after Content Type is selected |

**コンテンツ種別 Radio Options:**

| Value | Dropdown Source |
|---|---|
| アンケート | Loads from Survey list of current Tenant |
| ライブQ&A | Loads from Q&A list of current Tenant |
| ライブアンケート | Loads from Live Survey list of current Tenant |

#### Button Definitions

| Button | Action | Display Condition |
|---|---|---|
| 保存 | Run validation → POST / PUT API → return to list | Always visible |
| 戻る | Return to list (show unsaved-changes warning if modified) | Always visible |
| 削除 | Show Confirm dialog → DELETE API → return to list | Edit mode only / status = 非公開 |

#### Business Rules

| Rule ID | Content |
|---|---|
| BR-C05 | When コンテンツ種別 is changed, the コンテンツ dropdown must be reset |
| BR-C06 | If the course is currently 公開, content fields are read-only (cannot be changed) |
| BR-C07 | The content dropdown only shows content belonging to the current Tenant |

---

## 6. Auto-ID Generation Rules

| Entity | Format | Scope | Example |
|---|---|---|---|
| Course ID | `C-{4-digit sequence}` | Per Tenant | C-0001, C-0002 |
| Survey ID | `S-{4-digit sequence}` | Per Tenant | S-0001, S-0002 |
| Q&A ID | `Q-{4-digit sequence}` | Per Tenant | Q-0001, Q-0002 |
| Live Survey ID | `L-{4-digit sequence}` | Per Tenant | L-0001, L-0002 |

> **Note:** Sequences are independent per Tenant. Different Tenants may share the same ID value, but uniqueness is guaranteed by the combination of `tenant_id` + content ID.

---

## 7. Portal URL Specification

```
https://portal.tools.com/course/{course_id}
```

| Condition | Behavior |
|---|---|
| course_id exists + status = 公開 | Display course content (proceed to nickname input) |
| course_id exists + status = 非公開 | Error screen: 「コースが見つかりません」 |
| course_id does not exist | Error screen: 「コースが見つかりません」 |

> **Security Note:** Error responses must not reveal whether the course exists or is simply unpublished. A unified error message must be used in all failure cases.

---

## 8. Changes to Existing Screens

### 8-1. Tenant Management — Items to Remove

| Item | Change |
|---|---|
| `単独利用 / admintTV連携利用` radio buttons | 🗑️ Remove from UI |
| `mode` parameter in corresponding API | 🗑️ Remove (DB migration required) |

### 8-2. Q&A Edit — Section to Remove

| Item | Change |
|---|---|
| Entire `入力オプション` section | 🗑️ Remove from UI |
| Fields: お名前 / メールアドレス / 任意項目1-3 | 🗑️ Remove |

---

## 9. Open Issues

| No | Content | Owner | Due |
|---|---|---|---|
| OI-01 | Real-time communication method for Live Survey on Portal side: Polling vs WebSocket | Tech Lead | TBD |
| OI-02 | Final confirmation of Course ID format (C-0001 vs UUID) | PM | TBD |
| OI-03 | Timing for DB migration: dropping `tenants.mode` column | Dev Lead | TBD |

---

*© 2026 BA AI Assistant — For internal review only*
