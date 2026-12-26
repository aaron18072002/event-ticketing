# 🌿 Git Roadmap (6 Phases — Concepts, Core Options & Common Traps)

> Lộ trình 6 phase đi từ **bản chất con trỏ (refs), đồ thị commit (DAG)** đến **từng option cốt lõi của mọi lệnh Git**, đồng thời giải mã thẳng các cú pháp rất hay gõ nhầm như **`git push origin main:HEAD`** và **`git rebase feature/dev origin/main`**.
>
> **Companion docs:** [backend_roadmap.md](./backend_roadmap.md) · [sql_roadmap.md](./sql_roadmap.md) · [devops_roadmap.md](./devops_roadmap.md) · [event_ticketing_skill_application.md](./event_ticketing_skill_application.md).

---

## 🗺️ 6-Phase Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    P1("Phase 1: Core Loop"):::indigo
    P2("Phase 2: Branch & Push"):::blue
    P3("Phase 3: Merge & Rebase"):::violet
    P4("Phase 4: Undo & Recovery"):::amber
    P5("Phase 5: Inspect & Debug"):::cyan
    P6("Phase 6: Workflow & Config"):::emerald

    P1 --> P2 --> P3 --> P4 --> P5 --> P6

    classDef indigo fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
    classDef amber fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef cyan fill:#ECFEFF,stroke:#0891B2,stroke-width:2px,color:#164E63
    classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
```

---

## 🔑 Core Concepts (All Must-Know Fundamentals)

### A. 4 Areas in Git

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    WT("Working Tree<br/>(untracked · modified)"):::slate
    ST("Staging"):::amber
    LR("Local Repo<br/>(.git)"):::indigo
    RM("Remote<br/>(origin)"):::blue

    WT -->|"add"| ST
    ST -->|"commit"| LR
    LR -->|"push"| RM
    RM -->|"fetch"| LR
    ST -->|"restore --staged"| WT
    LR -.->|"switch / pull"| WT

    linkStyle 0 stroke:#D97706,stroke-width:2px
    linkStyle 1 stroke:#4F46E5,stroke-width:2px
    linkStyle 2 stroke:#2563EB,stroke-width:2px
    linkStyle 3 stroke:#059669,stroke-width:2px
    linkStyle 4 stroke:#64748B,stroke-width:2px
    linkStyle 5 stroke:#4F46E5,stroke-width:2px

    classDef slate fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef amber fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef indigo fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
```

* **Working Tree:** Thư mục code bạn đang mở và chỉnh sửa trực tiếp trên ổ cứng.
* **Staging Area (Index):** "Giỏ chọn đồ" chứa đúng những thay đổi sẽ đóng gói vào commit kế tiếp.
* **Local Repo (`.git/`):** Kho lịch sử đầy đủ nằm ngay trên máy bạn (`commit`, `branch`, `tag`, `reflog`, `origin/...`).
* **Remote (`origin`):** Server Git từ xa (GitHub / GitLab / Bitbucket).

### B. 3 Kinds of Branch Refs (Must Distinguish Clearly!)

| Viết tắt / Ký hiệu | Bản chất | Nằm ở đâu? | Ai cập nhật nó? |
| :--- | :--- | :--- | :--- |
| **`main`** *(hay `feature/dev`)* | **Nhánh local** *(con trỏ ghi được)* | Trên máy bạn (`refs/heads/...`) | `commit`, `merge`, `rebase`, `pull`, `reset` |
| **`origin/main`** *(hay `origin/B`)* | **Remote-tracking branch** *(bookmark **chỉ đọc**)* | Trên máy bạn (`refs/remotes/origin/...`) | `fetch`, `pull`, `push` *(ghi nhớ server ở lần đồng bộ cuối!)* |
| **Nhánh `main` trên `origin`** | **Nhánh remote thật** | Trên server (`GitHub`/`GitLab`) | `git push` của bạn hoặc đồng đội |

> **Hiểu 1 câu là hết rối:** `origin/main` **không phải** nhánh local của bạn và **không tự cập nhật realtime từ server** — nó chỉ là *dấu trang chỉ đọc* trên máy bạn nhớ lại lần cuối bạn `fetch`/`pull`/`push` thì nhánh remote `main` trên server đang đứng ở commit nào.

### C. Special Pointers, Parents & Commit Ranges

| Ký hiệu | Ý nghĩa | Khi nào dùng? |
| :--- | :--- | :--- |
| **`HEAD`** | Con trỏ trỏ tới **nhánh local** (hoặc trực tiếp 1 commit) bạn đang đứng | Mọi lệnh local (`commit`, `reset`, `push origin HEAD:...`) |
| **`detached HEAD`** | `HEAD` trỏ thẳng vào 1 **commit SHA** (hoặc `origin/main`), không gắn với nhánh local nào | Xảy ra khi `git switch --detach <sha>`, `git checkout origin/main`, hoặc **gõ ngược `git rebase feature/dev origin/main`**! Commit mới dễ bị mất nếu rời đi mà không tạo nhánh |
| **`ORIG_HEAD`** | Lưu vị trí `HEAD` **ngay trước** lệnh nguy hiểm (`rebase`, `merge`, `reset`) | Quay lại nhanh: `git reset --hard ORIG_HEAD` *(nếu vừa làm hỏng)* |
| **`FETCH_HEAD`** | Lưu commit vừa tải về từ lần `git fetch` gần nhất | Hay dùng sau `git fetch origin pull/123/head` |
| **`@{u}`** *(upstream)* | Nhánh remote-tracking mà nhánh local hiện tại đang bám theo | VD: `git log @{u}..HEAD` *(xem commit local chưa push)* |
| **`HEAD~1` / `HEAD~N`** | Đi lùi `N` thế hệ theo **parent thứ nhất** (cha chính) | `git reset --soft HEAD~1`, `git rebase -i HEAD~3` |
| **`HEAD^1` / `HEAD^2`** | Chọn **parent thứ 1** hoặc **parent thứ 2** của 1 **merge commit** | Phân biệt 2 nhánh khi `git revert -m 1 <merge-sha>` |
| **`A..B`** *(2 chấm)* | Các commit **có ở `B` nhưng không có ở `A`** | `git log origin/main..HEAD` *(những commit local sắp push)* |
| **`A...B`** *(3 chấm)* | Với `log`: khác biệt đối xứng 2 bên. Với **`diff`**: so từ **common ancestor** của `A` và `B` tới `B` | `git diff origin/main...HEAD` *(xem đúng diff giống trên PR GitHub!)* |

### D. Git Objects & Refspec

* **4 object cốt lõi:** `blob` (nội dung file) · `tree` (cấu trúc thư mục) · `commit` (metadata + trỏ `tree` + trỏ `parent`) · `tag` (nhãn mốc phát hành). Mọi object đều định danh bằng **SHA hash nội dung** ➔ đổi nội dung/parent/message là **đổi SHA mới**.
* **Refspec `[+]<src>:<dst>`:** Quy tắc ánh xạ nguồn ➔ đích khi truyền dữ liệu giữa local và remote (`push` hoặc `fetch`). Dấu `+` ở đầu tương đương cho phép non-fast-forward (force).

---

## Phase 1 — Local Basics & Daily Snapshot Loop

* **Mục tiêu:** Quản lý thay đổi sạch sẽ trên máy local, không stage nhầm secret/file rác.
* **`.gitignore`:** Chặn triệt để `.env`, key/certificate, `target/`, `node_modules/`, `.idea/`, `.work/`. *(Lưu ý: file đã commit rồi thì thêm vào `.gitignore` không tự ngừng track — cần `git rm --cached <file>`.)*

### Core Commands & Options (Phase 1)

| Command | Option cốt lõi | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **`git init`** | `-b main` | Khởi tạo repo local với tên nhánh mặc định `main` |
| **`git clone <url>`** | `--depth 1` | Shallow clone (chỉ lấy commit cuối — nhanh cho repo cực lớn/CI) |
| **`git clone <url>`** | `-b <branch>` | Clone và checkout thẳng nhánh chỉ định |
| **`git status`** | `-s` *(hoặc `--short`)* | Hiển thị gọn 2 cột: cột trái = staged, cột phải = working tree (`??` = untracked) |
| **`git status`** | `-b` | Kèm tên nhánh & lệch `ahead/behind` so với `@{u}` (hay ghép `git status -sb`) |
| **`git add`** | `<file>` | Stage đúng file chỉ định |
| **`git add`** | `-p` *(hoặc `--patch`)* | Stage **từng hunk (đoạn diff)** — cách tốt nhất để không commit lọt code debug |
| **`git add`** | `-u` | Chỉ stage file **đã được track** bị sửa/xóa (bỏ qua file untracked mới!) |
| **`git add`** | `-A` *(hoặc `.`)* | Stage **tất cả** (mới, sửa, xóa) trong repo / thư mục hiện tại |
| **`git commit`** | `-m "msg"` | Tạo commit kèm message ngắn gọn |
| **`git commit`** | `-a` *(hay `-am`)* | Tự stage file **đã track** bị sửa/xóa rồi commit (không gom file mới!) |
| **`git commit`** | `--amend` | Sửa commit cuối (message hoặc nội dung vừa `add`) — **đổi SHA!** Chỉ dùng khi chưa push nhánh dùng chung |
| **`git commit`** | `--no-edit` | Ghép với `--amend` để giữ nguyên commit message cũ |
| **`git commit`** | `--allow-empty` | Tạo commit rỗng (thỉnh thoảng dùng kích hoạt lại CI pipeline) |
| **`git diff`** | *(không flag)* | So **Working Tree** vs **Staging** |
| **`git diff`** | `--staged` *(hoặc `--cached`)* | So **Staging** vs **Commit cuối (`HEAD`)** |
| **`git diff`** | `--stat` / `--name-only` | Chỉ xem thống kê số dòng / danh sách tên file thay đổi |
| **`git diff`** | `-w` | Bỏ qua thay đổi whitespace (rất tiện khi đọc refactor) |
| **`git diff`** | `A...B` | Xem đúng diff của nhánh `B` kể từ điểm tách với `A` *(giống tab Files changed của PR)* |
| **`git log`** | `--oneline --graph --all --decorate` | Vẽ toàn bộ cây nhánh trực quan trong terminal *(alias cực đáng dùng!)* |
| **`git log`** | `-n 10` | Giới hạn 10 commit gần nhất |
| **`git log`** | `-p` / `--stat` | Kèm patch diff chi tiết / thống kê file mỗi commit |
| **`git log`** | `--follow -- <file>` | Lần lịch sử file kể cả khi đã từng đổi tên |
| **`git log`** | `--grep="feat"` / `--author="name"` | Lọc theo nội dung message / tác giả |
| **`git show <sha>`** | `--stat` / `<sha>:<path>` | Xem nội dung 1 commit / đọc nguyên trạng 1 file ở commit cũ |

---

## Phase 2 — Branching, Syncing & Refspec (`push`, `fetch`, `pull`)

* **`git fetch` vs `git pull`:**
  * `git fetch origin`: Chỉ tải commit mới về & cập nhật **`origin/...`** (remote-tracking) — **KHÔNG đụng nhánh local hay working tree** *(an toàn nhất!)*.
  * `git pull` = `git fetch` + **`git merge`** *(mặc định hay đẻ merge commit rác)*.
  * `git pull --rebase` = `git fetch` + **`git rebase`** *(giữ lịch sử nhánh local thẳng gọn)*.

### Core Commands & Options (Phase 2)

| Command | Option cốt lõi | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **`git branch`** | *(không flag)* | Liệt kê các nhánh **local** |
| **`git branch`** | `-a` / `-r` | Xem tất cả nhánh (local + `origin/...`) / chỉ remote-tracking |
| **`git branch`** | `-vv` | Xem nhánh local đang track upstream nào, `ahead/behind` bao nhiêu, hay đã `[gone]` |
| **`git branch`** | `-d` / `-D` | Xóa nhánh local (an toàn: phải đã merge / ép xóa kể cả chưa merge) |
| **`git branch`** | `-m <new-name>` | Đổi tên nhánh local hiện tại |
| **`git switch`** | `<branch>` | Chuyển nhánh local *(rõ nghĩa hơn `git checkout`)* |
| **`git switch`** | `-c <new> [start]` | Tạo nhánh local mới (từ `HEAD` hoặc từ `origin/main`) rồi nhảy sang ngay |
| **`git switch`** | `-C <name> [start]` | Tạo hoặc reset lại nhánh local về `start` |
| **`git switch`** | `-` | Nhảy nhanh về nhánh vừa đứng trước đó |
| **`git switch`** | `--track origin/<branch>` | Tạo nhánh local trùng tên bám sẵn `origin/<branch>` |
| **`git switch`** | `--detach <sha>` | Đứng trực tiếp ở 1 commit để kiểm tra *(chế độ detached HEAD)* |
| **`git remote`** | `-v` | Xem tên & URL fetch/push của các remote |
| **`git remote`** | `add <name> <url>` / `set-url` | Thêm remote mới / đổi URL remote |
| **`git remote`** | `set-head origin -a` *(hoặc `main`)* | Cập nhật remote-tracking `origin/HEAD` cho khớp default branch trên server *(chỉ local!)* |
| **`git remote`** | `prune origin` | Xóa các bookmark `origin/...` đã bị xóa trên server |
| **`git fetch`** | `origin` | Tải mọi nhánh mới từ `origin` về remote-tracking |
| **`git fetch`** | `--prune` *(hoặc `-p`)* | Tải về đồng thời dọn các `origin/...` không còn tồn tại trên server |
| **`git fetch`** | `--all` | Fetch tất cả remote (nếu có cả `origin` và `upstream`) |
| **`git fetch`** | `--tags` | Tải toàn bộ tags từ server |
| **`git pull`** | `--rebase` | `fetch` rồi `rebase` nhánh local lên `@{u}` *(nên bật mặc định cho branch cá nhân)* |
| **`git pull`** | `--ff-only` | Chỉ cho fast-forward; từ chối nếu 2 nhánh đã rẽ nhánh *(tránh merge commit ngầm)* |
| **`git pull`** | `--autostash` | Tự `stash` thay đổi dở dang trước khi pull rồi tự `pop` lại |
| **`git push`** | `-u` *(hoặc `--set-upstream`)* | Push lần đầu và gắn upstream (`@{u}`) để lần sau chỉ cần gõ `git push` |
| **`git push`** | **`--force-with-lease`** | Force push **an toàn** sau khi rebase nhánh cá nhân: chặn nếu trên server vừa có người push commit mới mà bạn chưa `fetch`! |
| **`git push`** | `--force` *(hoặc `-f`)* | **Nguy hiểm:** ghi đè mù quáng lên remote — tránh dùng, thay bằng `--force-with-lease` |
| **`git push`** | `--delete <branch>` | Xóa nhánh remote trên server *(tương đương `git push origin :<branch>`)* |
| **`git push`** | `--tags` / `<tag-name>` | Đẩy tags (nên đẩy từng tag release thay vì `--tags` bừa bãi) |
| **`git push`** | `-n` *(hoặc `--dry-run`)* | Chạy thử để xem Git **sẽ** push ref nào mà **chưa gửi thật** *(rất nên dùng khi gõ refspec lạ!)* |

---

### 🔥 Deep Dive: `git push origin main:HEAD` vs `git push origin HEAD:main`

Cú pháp đầy đủ của `git push` luôn là **`git push <remote> [+]<src>:<dst>`** (*bên trái `:` = nguồn ở **local**, bên phải `:` = đích trên **remote***):

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    L1("local: main"):::indigo -->|"origin main"| R1("remote: main"):::emerald
    L2("local: HEAD"):::violet -->|"HEAD:main"| R2("remote: main"):::emerald
    L3("local: main"):::indigo -.->|"main:HEAD (trap)"| R3("remote: HEAD"):::rose
    L4("(empty)"):::slate -.->|":feature/old"| R4("delete remote"):::blue

    linkStyle 0 stroke:#059669,stroke-width:2px
    linkStyle 1 stroke:#2563EB,stroke-width:2px
    linkStyle 2 stroke:#E11D48,stroke-width:2px
    linkStyle 3 stroke:#64748B,stroke-width:2px

    classDef indigo fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
    classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef rose fill:#FFF1F2,stroke:#E11D48,stroke-width:2px,color:#881337
    classDef slate fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
```

| Lệnh bạn gõ | `<src>` (local) | `<dst>` (trên `origin`) | Điều gì THỰC SỰ xảy ra? | Nên dùng? |
| :--- | :--- | :--- | :--- | :--- |
| **`git push origin main:HEAD`** | Nhánh local `main` | **`HEAD` trên remote** *(symbolic ref!)* | **Sai/rất dễ lỗi!** Remote `HEAD` là con trỏ symbolic trỏ nhánh mặc định, **không phải nhánh đích để push tới**. Tùy server (non-bare/bare), Git từ chối push vào nhánh đang checked-out, báo mơ hồ `dst refspec HEAD`, hoặc không cập nhật được nhánh bạn mong đợi. | ❌ **Tránh dùng!** |
| **`git push origin HEAD:main`** | Commit/nhánh **local hiện tại** (`HEAD`) | Nhánh **remote `main`** trên server | ✅ Đúng cú pháp! Đẩy commit bạn đang đứng thẳng lên nhánh **remote `main`** *(kể cả khi bạn đang ở `feature/dev` hay detached HEAD)*. | ⚠️ Chỉ dùng khi cố ý push sang nhánh remote khác tên |
| **`git push origin main`** | Nhánh local `main` | Nhánh **remote `main`** *(viết tắt của `main:main`)* | ✅ Chuẩn nhất để push nhánh local `main` lên remote `main` | ✅ Khuyên dùng |
| **`git push origin HEAD:feature/dev`** | Nhánh local hiện tại (`HEAD`) | Nhánh **remote `feature/dev`** | ✅ Tạo/cập nhật nhánh remote `feature/dev` từ nhánh hiện tại | ✅ Rất tiện khi tên nhánh local khác remote |
| **`git push origin :feature/old`** | *(trống)* | Nhánh **remote `feature/old`** | Đẩy "trống" ➔ **xóa nhánh remote `feature/old`** *(cùng nghĩa `--delete`)* | ✅ Hoặc dùng `--delete` cho dễ đọc |
| **`git push origin +HEAD:feature/dev`** | Nhánh local hiện tại | Nhánh **remote `feature/dev`** | Dấu **`+`** = ép force-push cho riêng refspec đó (nguy hiểm hơn `--force-with-lease`!) | ❌ Ưu tiên `--force-with-lease` |

> **Chi tiết rất hay bị nhầm với `git push origin HEAD:main`:**
> - Nhánh **remote** `main` trên server đổi lên commit mới.
> - Remote-tracking **`origin/main`** trên máy bạn nhảy theo.
> - **NHƯNG nhánh local `main` trên máy bạn KHÔNG tự nhảy!** Nếu sau đó `git switch main`, bạn vẫn đứng ở commit cũ cho tới khi `git fetch` + `git merge --ff-only origin/main` (hoặc `git pull --ff-only`).
> - **Mẹo kiểm chứng trước khi enter:** luôn thêm **`-n`** (`--dry-run`) nếu không chắc 100% refspec! VD: `git push -n origin main:HEAD`.

---

## Phase 3 — Merge, Rebase & Squash (And Decoding `git rebase feature/dev origin/main`)

### A. Visual Comparison: Fast-Forward vs 3-Way Merge vs Rebase vs Squash

Giả sử nhánh remote-tracking `origin/main` có commit mới `C`, còn nhánh local `feature/dev` tách từ `B` và có `D`, `E`:

**Before** *(nhánh `origin/main` có `C`, nhánh local `feature/dev` tách từ `B` có `D`, `E`):*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    A("A"):::blue --> B("B"):::blue --> C("C<br/>origin/main"):::blueSolid
    B --> D("D"):::violet --> E("E<br/>feature/dev"):::violetSolid

    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef blueSolid fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
    classDef violetSolid fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#3B0764
```

* **1. `git merge origin/main` (khi đứng ở `feature/dev` — 3-Way Merge):**
  ```mermaid
  %%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
  flowchart LR
      A("A"):::blue --> B("B"):::blue --> C("C<br/>origin/main"):::blueSolid
      B --> D("D"):::violet --> E("E"):::violet --> M("M<br/>feature/dev"):::emerald
      C -.-> M

      linkStyle 4 stroke:#059669,stroke-width:2px
      linkStyle 5 stroke:#059669,stroke-width:2px

      classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
      classDef blueSolid fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
      classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
      classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
  ```
  *Giữ nguyên lịch sử thật, **không đổi SHA** `D`/`E`, thêm merge commit `M` (2 parents), an toàn cho nhánh dùng chung. (Ghi chú: nếu `origin/main` không có commit mới nào khi merge ngược `feature/dev` vào `main`, Git chỉ kéo con trỏ tiến lên — gọi là **Fast-Forward Merge**, không tạo `M`.)*

* **2. `git rebase origin/main` (khi đứng ở `feature/dev`):**
  ```mermaid
  %%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
  flowchart LR
      A("A"):::blue --> B("B"):::blue --> C("C<br/>origin/main"):::blueSolid
      C --> D("D'"):::amber --> E("E'<br/>feature/dev"):::amberSolid

      classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
      classDef blueSolid fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
      classDef amber fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#78350F
      classDef amberSolid fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
  ```
  *Nhấc `D`, `E` gắn lên ngọn mới `C` tạo `D'`, `E'` (**SHA mới**) ➔ lịch sử thẳng tắp, dễ đọc & dễ `bisect`.*

* **3. `git merge --squash feature/dev` (khi đứng ở `main`):**
  ```mermaid
  %%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
  flowchart LR
      A("A"):::blue --> B("B"):::blue --> C("C"):::blue --> S("D + E<br/>main"):::emerald

      classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
      classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
  ```
  *Gom toàn bộ thay đổi của `feature/dev` thành 1 commit staged `D+E` trên `main` — phải tự `git commit`.*

| Tiêu chí | `merge` | `rebase` | `squash` |
| :--- | :--- | :--- | :--- |
| **Lịch sử commit** | Giữ nguyên rẽ nhánh + commit `M` | Thẳng tắp, tuyến tính | Rất gọn (1 PR = 1 commit) |
| **Đổi commit SHA?** | ❌ Không | ✅ Có (`D` ➔ `D'`) | ✅ Tạo commit gộp mới |
| **Xử lý conflict** | Giải **1 lần** ở commit `M` | Có thể giải lặp **từng commit** | Giải **1 lần** |
| **Dùng cho nhánh remote dùng chung?** | ✅ An toàn | ❌ **Cấm** *(trừ khi cả team đồng thuận)* | ✅ Thường dùng khi merge PR vào `main` |

> **Golden Rule of Rebase:** **KHÔNG BAO GIỜ rebase** nhánh **remote** có nhiều người cùng kéo về (`main`, `develop`). Chỉ rebase nhánh **local** cá nhân của bạn *(nếu nhánh đó đã từng push trước đó, push lại bằng `git push --force-with-lease`)*.

### B. Core Commands & Options (Phase 3)

| Command | Option cốt lõi | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **`git merge <branch>`** | `--no-ff` | Bắt buộc tạo merge commit `M` dù có thể fast-forward *(lưu dấu nhánh feature)* |
| **`git merge <branch>`** | `--ff-only` | Chỉ cho kéo thẳng; lỗi ngay nếu 2 nhánh rẽ nhau *(cực an toàn khi đồng bộ `main` local)* |
| **`git merge <branch>`** | `--squash` | Gom hết diff của `<branch>` vào Staging để bạn tự tạo 1 commit mới |
| **`git merge`** | `--no-commit` | Thực hiện merge nhưng dừng trước bước commit để kiểm tra/sửa thêm |
| **`git merge`** | `--abort` / `--continue` | Hủy merge khi kẹt conflict / hoàn tất sau khi đã `git add` file sửa |
| **`git rebase <base>`** | `[<target>]` | Phát lại commit riêng của `<target>` *(mặc định `HEAD`)* lên trên **`<base>`** |
| **`git rebase`** | `-i HEAD~N` *(interactive)* | Mở editor dọn lại `N` commit local gần nhất trước khi tạo PR |
| **`git rebase`** | `--onto <newBase> <oldBase> <branch>` | Cắt **đúng đoạn** `(oldBase..branch]` gắn sang `<newBase>` |
| **`git rebase`** | `--autostash` | Tự `stash` code dở dang trước rebase rồi tự `pop` lại sau |
| **`git rebase`** | `--autosquash` | Tự sắp & gộp các commit có prefix `fixup!` / `squash!` khi dùng với `-i` |
| **`git rebase`** | `--continue` / `--skip` / `--abort` | Tiếp tục sau khi sửa conflict + `git add` / bỏ qua commit hiện tại / **hủy sạch về như cũ** |
| **`git rebase`** | `--rebase-merges` | Giữ lại cấu trúc merge commit thay vì làm phẳng tất cả |

**Các action hay dùng trong `git rebase -i HEAD~N`:**

| Action | Viết tắt | Tác dụng |
| :--- | :---: | :--- |
| `pick` | `p` | Giữ nguyên commit |
| `reword` | `r` | Giữ code, sửa commit message |
| `edit` | `e` | Dừng lại ở commit đó để sửa code / tách thành nhiều commit |
| `squash` | `s` | Gộp commit này vào commit trước và **giữ/gộp message** |
| `fixup` | `f` | Gộp commit này vào commit trước và **bỏ message** (hay dùng nhất!) |
| `drop` | `d` | Xóa bỏ hoàn toàn commit đó |
| `exec <cmd>` | `x` | Chạy lệnh (vd: `mvn test`) sau mỗi commit để bảo đảm không commit nào hỏng build |

---

### 🔥 Deep Dive: `git rebase feature/dev origin/main` (Argument Order Trap!)

Cú pháp đầy đủ của `git rebase` là **`git rebase <base-mới / upstream> <nhánh-bị-dời>`**:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    W1("WRONG<br/>rebase feature/dev origin/main"):::rose --> W2("base: feature/dev"):::violet --> W3("target: origin/main"):::rose --> W4("detached HEAD"):::roseSolid
    R1("RIGHT<br/>rebase origin/main feature/dev"):::emerald --> R2("base: origin/main"):::blue --> R3("target: feature/dev"):::indigo --> R4("updated"):::emeraldSolid

    linkStyle 0,1,2 stroke:#E11D48,stroke-width:2px
    linkStyle 3,4,5 stroke:#059669,stroke-width:2px

    classDef rose fill:#FFF1F2,stroke:#E11D48,stroke-width:2px,color:#881337
    classDef roseSolid fill:#FFE4E6,stroke:#E11D48,stroke-width:2px,color:#881337
    classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
    classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef emeraldSolid fill:#D1FAE5,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef indigo fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
```

**Điều gì THỰC SỰ xảy ra khi bạn gõ `git rebase feature/dev origin/main`?**
1. Git hiểu ngược lại: *"Lấy **`feature/dev`** làm **nền mới**, rồi nhấc các commit riêng của **`origin/main`** (chưa có trong `feature/dev`) phát lại lên trên `feature/dev`!"*
2. Vì `origin/main` là remote-tracking branch (**chỉ đọc**), Git **KHÔNG thể dời `origin/main` hay nhánh remote `main`** — nó ném bạn vào trạng thái ***detached HEAD***!
3. Kết quả: **không có nhánh nào được cập nhật** (`feature/dev` đứng yên, local `main` đứng yên, remote `main` đứng yên)! Nếu bạn đóng terminal hoặc chuyển nhánh khác, các commit rebased dễ rơi vào trạng thái mồ côi (chỉ cứu được qua `git reflog`).

**Bảng so sánh để không bao giờ gõ ngược nữa:**

| Lệnh | Base mới là ai? | Nhánh nào bị viết lại? | Kết quả |
| :--- | :--- | :--- | :--- |
| `git rebase feature/dev origin/main` | `feature/dev` | `origin/main` *(read-only!)* | ❌ **Detached HEAD** — sai thứ tự trong 99% trường hợp! |
| **`git rebase origin/main feature/dev`** | `origin/main` | **`feature/dev`** *(local)* | ✅ Đúng: lấy commit mới của `origin/main` lót xuống dưới nhánh local `feature/dev` |
| **`git switch feature/dev && git rebase origin/main`** | `origin/main` | **`HEAD` (`feature/dev`)** | ✅ **Cách dễ nhớ & khuyên dùng nhất** *(không bao giờ nhầm thứ tự 2 tham số!)* |
| `git rebase --onto origin/C origin/B feature/dev` | `origin/C` | Chỉ đoạn `(origin/B..feature/dev]` | ✅ Cắt bỏ commit thừa của `B` khi tách nhầm nhánh |

> **Mẹo nhớ cực nhanh cho `git rebase`:** Đọc thành câu tiếng Anh — *"rebase **onto** arg1"*:
> Luôn đứng ở nhánh cần sửa rồi gõ **`git rebase origin/main`** (= *"đặt nhánh tôi đang đứng lên trên `origin/main`"*).

---

## Phase 4 — Undoing Mistakes & Emergency Recovery

### Chọn đúng lệnh hoàn tác theo vị trí lỗi

| Lỗi đang nằm ở đâu? | Lệnh đúng & an toàn | Đổi lịch sử? |
| :--- | :--- | :---: |
| Working tree (chưa `add`) | `git restore <file>` | ❌ |
| Staging (đã `add`, chưa `commit`) | `git restore --staged <file>` | ❌ |
| Local commit (chưa `push`) | `git commit --amend` / `git reset --soft HEAD~1` | ✅ (local only) |
| Đã `push` lên nhánh **cá nhân** | `git reset` / `rebase -i` ➔ `git push --force-with-lease` | ✅ (chỉ nhánh cá nhân) |
| Đã `push` lên nhánh **dùng chung** (`main`/`develop`) | **`git revert <sha>`** | ❌ **An toàn tuyệt đối** |
| Lỡ tay `reset --hard` / rebase hỏng đã xong | **`git reflog`** ➔ `git switch -c rescue <old-sha>` | ❌ (cứu dữ liệu!) |

### Core Commands & Options (Phase 4)

| Command | Option cốt lõi | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **`git restore`** | `<file>` | Khôi phục file ở Working Tree về giống Staging (mất thay đổi chưa stage!) |
| **`git restore`** | `--staged <file>` | Unstage file (giữ nguyên code trong Working Tree) |
| **`git restore`** | `--source=<sha> <file>` | Lấy lại đúng phiên bản file từ 1 commit/nhánh cũ |
| **`git restore`** | `-p` | Hoàn tác từng đoạn nhỏ trong file |
| **`git reset`** | `--soft <ref>` | Dời con trỏ nhánh về `<ref>`, giữ nguyên code ở **Staging** |
| **`git reset`** | `--mixed <ref>` *(mặc định)* | Dời con trỏ nhánh về `<ref>`, đưa thay đổi về **Working Tree** |
| **`git reset`** | `--hard <ref>` | **Cảnh báo:** xóa sạch cả Staging & Working Tree *(file untracked vẫn còn)* |
| **`git clean`** | `-n` *(dry-run)* | **Luôn chạy `-n` trước!** Liệt kê file untracked sẽ bị xóa |
| **`git clean`** | `-fd` / `-fdx` | Xóa file + thư mục untracked (`-x` xóa cả file nằm trong `.gitignore` như `.env` — cực cẩn thận!) |
| **`git revert <sha>`** | `--no-commit` *(hoặc `-n`)* | Đảo ngược diff của commit nhưng chưa commit ngay (gom nhiều revert thành 1) |
| **`git revert <merge-sha>`** | `-m 1` | Revert 1 **merge commit** (chọn giữ nhánh parent `1`, thường là `main`) |
| **`git stash`** | `push -m "note"` | Cất tạm thay đổi đang dở (chỉ file đã track!) |
| **`git stash`** | `-u` *(hoặc `--include-untracked`)* | Cất kèm luôn cả file mới chưa `git add` |
| **`git stash`** | `list` / `show -p` | Liệt kê / xem trước diff trong stash |
| **`git stash`** | `pop` / `apply` / `drop` | Lấy ra & xóa khỏi stack / lấy ra nhưng giữ lại / xóa bỏ |
| **`git cherry-pick <sha>`** | `-x` | Nhặt 1 commit sang nhánh hiện tại và ghi dòng `(cherry picked from commit ...)` |
| **`git cherry-pick <sha>`** | `-n` *(hoặc `--no-commit`)* | Áp code nhưng chưa tạo commit |
| **`git cherry-pick`** | `--abort` / `--continue` | Hủy / tiếp tục sau khi xử lý conflict |
| **`git reflog`** | *(không flag)* | Nhật ký mọi nơi **`HEAD`** từng trỏ tới (mặc định giữ 30–90 ngày) — phao cứu sinh cuối cùng! |

---

## Phase 5 — History Inspection & Debugging

| Command | Option cốt lõi | Ý nghĩa & Khi nào dùng |
| :--- | :--- | :--- |
| **`git bisect`** | `start`, `bad`, `good <sha>`, `reset` | Tìm commit gây bug bằng **Binary Search** ($O(\log N)$ bước!). Nhớ gõ `git bisect reset` khi xong |
| **`git bisect`** | `run <cmd>` | Tự động hóa hoàn toàn (VD: `git bisect run mvn test -Dtest=BookingTest`) |
| **`git blame <file>`** | `-L 10,40` | Xem ai sửa từng dòng trong đoạn 10–40 và ở commit nào |
| **`git blame <file>`** | `-w` / `-C` | Bỏ qua whitespace / phát hiện dòng code copy từ file khác |
| **`git log`** | `-S "methodName"` | *Pickaxe search:* tìm commit **thêm hoặc xóa** chuỗi này |
| **`git log`** | `-G "regex"` | Tìm commit có **dòng diff khớp regex** |
| **`git grep`** | `-n -i "pattern"` | Tìm nhanh text trong repo đang tracked (nhanh hơn scan `target/`/`node_modules/`) |
| **`git shortlog`** | `-sn` | Thống kê số lượng commit theo tác giả |

---

## Phase 6 — Team Workflow, Releases, Worktrees & Recommended Config

* **Branching Models:**
  * **GitHub Flow:** `main` luôn ổn định + feature branch ngắn + PR + review *(hợp đa số team)*.
  * **Trunk-Based Development:** Branch sống rất ngắn (vài giờ – 1 ngày) + Feature Flags.
  * **Git Flow:** Thêm `develop` / `release` / `hotfix` *(hợp sản phẩm release theo đợt)*.
* **Commit Hygiene:** Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`), PR nhỏ dễ review, luôn `git diff --staged` trước khi commit.

| Command | Option cốt lõi | Ý nghĩa & Lưu ý |
| :--- | :--- | :--- |
| **`git tag`** | `-a v1.0.0 -m "msg"` | Tạo **annotated tag** (lưu tác giả, ngày, message — chuẩn release) |
| **`git tag`** | `-l "v1.*"` / `-d <tag>` | Liệt kê / xóa tag local |
| **`git worktree`** | `add ../hotfix origin/main` | Mở song song 2 nhánh ở 2 thư mục khác nhau — sửa hotfix không cần `stash`! |
| **`git worktree`** | `list` / `remove <path>` / `prune` | Quản lý và dọn dẹp worktree phụ |

### Recommended Global Config (Tránh Hầu Hết Lỗi Ngầm)

```bash
git config --global init.defaultBranch main           # Repo mới mặc định nhánh `main`
git config --global pull.rebase true                  # pull = fetch + rebase (tránh merge commit rác)
git config --global fetch.prune true                  # fetch tự dọn bookmark origin/... đã xóa
git config --global push.autoSetupRemote true         # git push lần đầu tự set -u (Git 2.37+)
git config --global rerere.enabled true               # Tự nhớ cách giải conflict lặp lại khi rebase
git config --global core.autocrlf input               # (Hoặc true trên Windows nếu không dùng .gitattributes)
```

---

## ⚠️ Cheat Sheet: Common Mistake vs. Right Command

| Hay gõ nhầm | Vấn đề thật | Sửa lại cho đúng |
| :--- | :--- | :--- |
| `git push origin main:HEAD` | Đẩy vào symbolic ref `HEAD` trên remote (lỗi/mơ hồ) | `git push origin main` *(hoặc `git push origin HEAD:main` nếu đang đứng ở nhánh khác)* |
| `git rebase feature/dev origin/main` | Ngược thứ tự! Cố rebase `origin/main` ➔ **detached HEAD** | `git switch feature/dev && git rebase origin/main` *(hoặc `git rebase origin/main feature/dev`)* |
| `git push --force` | Có thể ghi đè mất commit đồng đội vừa push | `git push --force-with-lease` |
| `git add -u` khi có file mới | Bỏ sót hoàn toàn file untracked mới tạo | `git add -A` *(hoặc `git add -p` + `git add <new-file>`)* |
| `git clean -fdx` chạy ngay | Xóa sạch cả `.env`, `application-local.yml`! | Luôn chạy `git clean -nd` trước để xem danh sách |
| `git revert <sha>` khi lỡ push secret | Secret vẫn nằm vĩnh viễn trong lịch sử cũ | **(1) Rotate secret** ➔ **(2) `git filter-repo`** ➔ **(3) force-push** |
| `git checkout origin/main` rồi commit | Commit rơi vào `detached HEAD` | `git switch -c feat/my-task origin/main` |
| Rebase nhánh `main` / `develop` remote | Đổi SHA toàn bộ, phá repo của cả team | Dùng `git merge` hoặc `git revert` cho nhánh dùng chung |

---

## 🔥 Common Real-World Cases

### Case 1 — Created Local Branch `A` From `B`, But Opening PR From `A` Into `C`

**Before** *(nhánh local `A` tách nhầm từ `origin/B` — PR `A → C` kéo theo `B1`, `B2`):*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    M0("M0"):::slate --> C1("C1<br/>origin/C"):::blue
    M0 --> B1("B1"):::amber --> B2("B2<br/>origin/B"):::amber --> A1("A1"):::violet --> A2("A2<br/>A"):::violet

    classDef slate fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef amber fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef violet fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px,color:#3B0764
```

**After** *(`git rebase --onto origin/C origin/B A` — chỉ giữ `A1'`, `A2'` trên `origin/C`, bỏ `B1`, `B2`):*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '13px', 'lineColor': '#64748B'}}}%%
flowchart LR
    M0("M0"):::slate --> C1("C1<br/>origin/C"):::blue --> A1("A1'"):::emerald --> A2("A2'<br/>A"):::emerald
    M0 --> B1("B1"):::muted --> B2("B2<br/>origin/B"):::muted

    classDef slate fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A
    classDef blue fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef emerald fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef muted fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#64748B
```

```bash
git fetch origin                                # Cập nhật origin/B, origin/C
git rebase --onto origin/C origin/B A           # Cắt riêng commit của local A (bỏ B), gắn lên origin/C
git push --force-with-lease origin A            # Nếu A đã từng push lên remote trước đó
```

> **Mẹo dự phòng nếu chỉ có 1–2 commit lẻ (`A1`, `A2`):**
> `git switch -c A-clean origin/C && git cherry-pick <sha-A1> <sha-A2>` *(nhanh, dễ hiểu, không sợ cắt nhầm base!)*.

### Case 2 — Stacked Branch (`feature-2` From `feature-1`), After `feature-1` Was Squash-Merged Into `main`
```bash
git fetch origin
git rebase --onto origin/main <old-tip-feature-1> feature-2
git push --force-with-lease origin feature-2
```
*Vì remote `main` chỉ có 1 commit squash mới (khác SHA các commit cũ của `feature-1`), `--onto` loại bỏ sạch conflict giả.*

### Case 3 — `git push` Rejected (`non-fast-forward` / Remote Has Newer Commits)
```bash
git fetch origin
git rebase origin/feature-x                     # Hoặc: git merge origin/feature-x (nếu nhánh dùng chung)
git push origin feature-x
```

### Case 4 — Accidentally Committed Directly on Local `main` (Not Pushed Yet)
```bash
git switch -c feat/my-fix                       # Tạo nhánh local giữ commit vừa làm
git switch main
git reset --hard origin/main                    # Đưa nhánh local main quay về khớp origin/main
```

### Case 5 — Forgot a File or Typo in the Last Commit
* **Chưa push lên remote:** `git add <file> && git commit --amend --no-edit`
* **Đã push lên nhánh remote cá nhân:** amend như trên ➔ `git push --force-with-lease origin <branch>`
* **Đã push lên nhánh remote dùng chung:** **không amend** — tạo commit sửa mới (hoặc `git revert <sha>`).

### Case 6 — Rebase Went Wrong or Lost Commits After `reset --hard`
```bash
git rebase --abort                              # Đang kẹt giữa rebase -> về nguyên trạng
git reflog                                      # Đã reset/rebase xong -> tìm SHA cũ trước khi lỗi
git switch -c rescue <old-sha>                  # Tạo nhánh local cứu toàn bộ commit
```

### Case 7 — Check Out & Test a Teammate's PR Locally
```bash
git fetch origin pull/<PR_ID>/head:pr-<PR_ID>   # Tải PR từ remote về nhánh local pr-<PR_ID>
git switch pr-<PR_ID>
```

### Case 8 — Sync Local `main` Cleanly (Without Merge Commits)
```bash
git fetch origin --prune
git switch main
git merge --ff-only origin/main                 # An toàn tuyệt đối: chỉ kéo thẳng nếu local main không lệch
```

### Case 9 — Accidentally Pushed a Secret (`.env`, Password, Token) to Remote
* **`git revert` KHÔNG đủ** — secret vẫn còn nguyên trong commit cũ!
* Thứ tự bắt buộc: **(1) Rotate / thu hồi secret ngay lập tức** ➔ **(2) Xóa khỏi lịch sử** (`git filter-repo` / BFG) ➔ **(3) Force-push** & báo team clone lại.

---

## 🚀 Full Code-Push Workflows

### Flow 1 — New Feature Branch From Remote `main` to PR
```bash
git fetch origin --prune                          # [remote -> remote-tracking] cập nhật origin/main
git switch -c feat/booking-expiry origin/main     # [local] tạo nhánh local mới từ origin/main
# ... code ...
git status -sb && git diff                        # Kiểm tra thay đổi trước khi stage
git add -p                                        # Stage từng hunk có kiểm soát
git diff --staged                                 # Soát lần cuối nội dung sắp commit
git commit -m "feat(booking): add expiry job"     # [local] tạo commit
git fetch origin                                  # [remote -> remote-tracking] kiểm tra main có mới chưa
git rebase origin/main                            # [local] đặt commit mình lên ngọn mới của origin/main
git push -u origin HEAD:feat/booking-expiry       # [local -> remote] tạo nhánh remote & gắn upstream
# -> Mở PR trên GitHub/GitLab: feat/booking-expiry -> main
```

### Flow 2 — Update an Open PR After Review Comments
```bash
# ... sửa theo review ...
git add -p
git commit -m "refactor(booking): extract expiry query"
git fetch origin
git rebase origin/main                            # Nếu remote main vừa có commit mới
git push --force-with-lease origin feat/booking-expiry   # [local -> remote] an toàn hơn --force
```

### Flow 3 — Urgent Hotfix Applied to Both Remote `main` and Remote `develop`
```bash
git fetch origin
git switch -c hotfix/double-charge origin/main    # [local] tách từ origin/main
# ... fix & commit (ghi nhớ SHA, vd abc1234) ...
git push -u origin hotfix/double-charge           # [local -> remote] mở PR vào main -> merge

# Sau đó đưa cùng bản fix sang nhánh develop:
git switch -c hotfix/double-charge-dev origin/develop
git cherry-pick -x abc1234                        # [local] nhặt đúng commit fix + lưu vết gốc
git push -u origin hotfix/double-charge-dev       # [local -> remote] mở PR vào develop
```

### Flow 4 — Push Current Local Branch to a Differently Named Remote Branch
```bash
git push -n origin HEAD:staging                   # Dry-run kiểm chứng src -> dst trước!
git push origin HEAD:staging                      # [local HEAD -> remote staging]
# Lưu ý: nhánh local `staging` (nếu có) KHÔNG tự nhảy!
# Muốn đồng bộ nhánh local `staging`:
git fetch origin
git switch staging && git merge --ff-only origin/staging
```

---

## 🧩 Data Structures Behind Git (Briefly)
* **DAG (Directed Acyclic Graph):** Mỗi commit trỏ ngược về commit cha (`parent`) tạo đồ thị không chu trình (`merge` = 2 parents).
* **Content-Addressable Storage (SHA Hash):** Mọi `blob` / `tree` / `commit` đều định danh bằng hash nội dung — giải thích vì sao `rebase`/`amend` luôn tạo **SHA mới**.
* **Binary Search:** `git bisect` tìm commit hỏng trong $O(\log N)$ lần test.
