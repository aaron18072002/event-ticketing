# 🌿 Git Roadmap (5 Steps)

> Tập trung hiểu đúng **bản chất các con trỏ (refs), nhánh local vs nhánh remote, `merge` vs `rebase`**, và giải thích rõ các cú pháp hay gây nhầm nhất như **`git push origin HEAD:main`** và **`git rebase A origin/B`**.
>
> **Companion docs:** [backend_roadmap.md](./backend_roadmap.md) · [sql_roadmap.md](./sql_roadmap.md) · [devops_roadmap.md](./devops_roadmap.md) · [event_ticketing_skill_application.md](./event_ticketing_skill_application.md).

---

## 🔑 Core Concept: 4 Areas & 3 Kinds of Branch Refs

### A. 4 Areas in Git

```text
[Working Tree] ──(git add)──▶ [Staging / Index] ──(git commit)──▶ [Local Repo] ──(git push)──▶ [Remote Server: origin]
      ▲                                                                 ▲                                │
      └────────────────────(git restore / checkout)─────────────────────┴──────────(git fetch)───────────┘
```

### B. 3 Kinds of Branch Refs (Must Distinguish Clearly!)

| Viết tắt / Ký hiệu | Là gì? | Nằm ở đâu? | Ai cập nhật nó? |
| :--- | :--- | :--- | :--- |
| **`main`** *(hay `feature/x`)* | **Nhánh local** | Trên máy của bạn | `git commit`, `git merge`, `git rebase`, `git pull`, `git reset` |
| **`origin/main`** *(hay `origin/B`)* | **Remote-tracking branch** *(bản chụp **chỉ đọc**)* | Trên máy của bạn | `git fetch`, `git pull`, `git push` *(nhớ vị trí nhánh **remote** ở lần đồng bộ cuối!)* |
| **Nhánh `main` trên `origin`** | **Nhánh remote** thật | Trên server (`GitHub`/`GitLab`) | `git push` của bạn hoặc người khác |

> **Hiểu 1 câu này là hết rối:** `origin/B` **không phải** nhánh local của bạn và cũng **không tự cập nhật theo server** — nó chỉ là *bookmark chỉ đọc* trên máy bạn ghi nhớ lần cuối bạn `fetch`/`pull` thì nhánh **remote** `B` trên server đang nằm ở commit nào!

---

## 🗺️ 5-Step Overview

```mermaid
flowchart LR
    G1["Step 1: Basics & Areas"] --> G2["Step 2: Remote & Refspec"]
    G2 --> G3["Step 3: Merge vs Rebase"]
    G3 --> G4["Step 4: Undo & History Tools"]
    G4 --> G5["Step 5: Team Workflow & Tags"]
```

---

## Step 1 — Git Basics & Daily Loop

* **Vấn đề:** Lưu phiên bản code bằng cách copy thư mục `project_final_v2_fix` không thể so sánh, quay lui hay làm việc nhóm.
* **Cần nắm:**
  * `git init` / `clone`, `status`, `add` (`add -p` theo từng đoạn), `commit`, `diff` *(working vs staging)*, `diff --staged` *(staging vs commit cuối)*.
  * `git log --oneline --graph --all --decorate` *(vẽ cây nhánh trực quan ngay trong terminal!)*.
  * `.gitignore` *(tuyệt đối chặn `.env`, secret, `target/`, `node_modules/`, IDE local)*.
  * **`HEAD`** là con trỏ trỏ tới nhánh **local** (hoặc trực tiếp 1 commit — *detached HEAD*) mà bạn đang đứng làm việc.

---

## Step 2 — Branching, Syncing & Understanding Refspec (`push origin HEAD:main`)

* **Tạo & chuyển nhánh local:** `git switch -c feature/booking` *(hoặc `git checkout -b ...`)*.
* **`git fetch` vs `git pull`:**
  * `git fetch origin`: Chỉ tải commit mới từ server về và **cập nhật remote-tracking (`origin/...`)** — **chưa đụng** tới nhánh **local** và code đang mở *(an toàn nhất!)*.
  * `git pull` = `git fetch` + **`git merge`** *(dễ tạo merge commit rác)*.
  * `git pull --rebase` = `git fetch` + **`git rebase`** *(giữ lịch sử nhánh local thẳng gọn)*.

### Deep Dive: `git push origin HEAD:main`

Cú pháp đầy đủ của `git push` là **`git push <remote> <nguồn>:<đích>`** (*refspec*):

```text
git push   origin     HEAD            :    main
           ──────     ────                 ────
           server     nhánh/commit         nhánh REMOTE `main`
           remote     LOCAL hiện tại       trên server `origin`
                      bạn đang đứng        (KHÔNG phải nhánh `main` local!)
```

* **`HEAD`** *(bên trái `:`)* = commit/nhánh **local** hiện tại trên máy bạn.
* **`main`** *(bên phải `:`)* = **nhánh remote `main` trên server `origin`** *(không phải nhánh `main` local trên máy bạn!)*.
* **Chi tiết rất hay bị nhầm:** Sau khi chạy `git push origin HEAD:main`:
  * Nhánh **remote** `main` trên server được cập nhật lên commit của `HEAD`.
  * Remote-tracking `origin/main` trên máy bạn cũng nhảy theo.
  * **NHƯNG nhánh local `main` trên máy bạn KHÔNG tự nhảy!** Nếu sau đó bạn `git switch main`, bạn vẫn đang ở commit cũ cho đến khi `git pull` / `git merge origin/main`.
* **Vài biến thể refspec hay dùng:**
  * `git push origin main` = viết tắt của `git push origin main:main` *(nhánh **local** `main` ➔ nhánh **remote** `main`)*.
  * `git push -u origin feature/x` = push lần đầu và gắn upstream để lần sau chỉ cần gõ `git push`.
  * `git push origin :feature-old` = đẩy "trống" vào đích ➔ **xóa nhánh remote `feature-old` trên server** *(tương đương `git push origin --delete feature-old`)*.
  * **`git push --force-with-lease`** = ghi đè nhánh **remote** *an toàn hơn `--force`* sau khi đã rebase nhánh local (nó sẽ chặn nếu trên server vừa có người khác push commit mới mà bạn chưa `fetch`!).

---

## Step 3 — Merge vs Rebase (And Decoding `git rebase A origin/B`)

### A. Visual Comparison: Merge vs Rebase vs Squash

Giả sử nhánh `main` đã có commit mới `C`, còn nhánh local `feature` tách từ `B` và có thêm `D`, `E`:

```text
Before:
    A --- B --- C          (origin/main - remote snapshot)
           \
            D --- E        (feature - local)
```

* **1. `git merge main` (3-way Merge — khi đứng ở `feature`):**
  ```text
  A --- B --- C             (origin/main)
         \     \
          D --- E --- M     (feature - thêm merge commit M)
  ```
  *Giữ nguyên lịch sử thật, **không đổi SHA** của `D`/`E`, an toàn cho nhánh dùng chung, nhưng cây commit nhiều nhánh chéo.*
  *(Ghi chú: nếu `main` không có commit mới nào, Git chỉ kéo con trỏ tiến lên — gọi là **Fast-Forward Merge**, không tạo commit `M`.)*

* **2. `git rebase origin/main` (khi đứng ở `feature`):**
  ```text
  A --- B --- C                 (origin/main)
               \
                D' --- E'       (feature - D', E' là COMMIT MỚI có SHA mới!)
  ```
  *Nhấc `D`, `E` gắn lên ngọn mới `C` ➔ lịch sử thẳng tắp, dễ đọc & dễ `bisect`. **Nhưng viết lại SHA!***

* **3. `git merge --squash feature` (khi đứng ở `main`):**
  ```text
  A --- B --- C --- (D+E)       (main - gom hết thành 1 commit gọn)
  ```

| Tiêu chí | `merge` | `rebase` | `squash` |
| :--- | :--- | :--- | :--- |
| **Lịch sử commit** | Giữ nguyên rẽ nhánh + merge commit `M` | Thẳng tắp, tuyến tính | Rất gọn (1 PR = 1 commit) |
| **Có đổi commit SHA?** | ❌ Không | ✅ Có (`D` ➔ `D'`) | ✅ Tạo commit gộp mới |
| **Xử lý conflict** | Giải 1 lần ở commit `M` | Có thể giải lặp từng commit | Giải 1 lần |
| **Dùng cho nhánh remote dùng chung?** | ✅ An toàn | ❌ **Cấm** *(trừ khi cả team đồng thuận)* | ✅ Thường dùng khi merge PR vào `main` |

> **Golden Rule of Rebase:** **KHÔNG BAO GIỜ rebase** những nhánh **remote** đang có nhiều người cùng kéo về làm việc (như `main`, `develop`). Chỉ rebase nhánh **local** cá nhân của bạn *(sau đó push bằng `--force-with-lease` nếu nhánh feature đó đã từng push)*.

### B. Deep Dive: `git rebase A origin/B`

Cú pháp đầy đủ là **`git rebase <upstream-base> <target-to-rebase>`**:

```text
git rebase   A                origin/B
             ─                ────────
             base MỚI         nhánh ĐƯỢC rebase (chính là REMOTE-TRACKING branch
             (nhánh LOCAL A   đại diện nhánh REMOTE `B` trên server ở lần fetch cuối!)
              vì không có     
              tiền tố origin/)
```

* **`B` ở `origin/B` là nhánh nào?** **`B` là nhánh remote trên server `origin`** (chính xác hơn, `origin/B` là bản remote-tracking **chỉ đọc** trên máy bạn chụp lại nhánh **remote** `B`).
* **Điều gì THỰC SỰ xảy ra khi bạn gõ `git rebase A origin/B`?**
  1. Git lấy các commit riêng của **`origin/B`** (chưa có trong **`A`**).
  2. Vì `origin/B` **không phải nhánh local**, Git **không thể di chuyển nhánh remote `B` hay `origin/B`** — nó chuyển bạn sang trạng thái ***detached HEAD*** rồi phát lại các commit đó lên trên **`A`**!
  3. Cả nhánh **local** lẫn nhánh **remote `B` trên server** đều **KHÔNG được cập nhật** cho đến khi bạn tự gắn tên nhánh mới (`git switch -c ...`) hoặc push bằng refspec!
* **Cách viết ĐÚNG ý định phổ biến nhất:**
  * Muốn kéo code mới từ nhánh **remote** `B` về dưới chân nhánh **local** `A` của mình:
    ```bash
    git fetch origin
    git rebase origin/B A          # Tương đương: git switch A && git rebase origin/B
    ```
    *(`origin/B` là **base mới từ nhánh remote `B`**; `A` là **nhánh local** được viết lại lên trên `origin/B`!)*
  * Khi gặp conflict lúc rebase: sửa file ➔ `git add <file>` ➔ `git rebase --continue` *(hoặc hủy sạch về như cũ bằng `git rebase --abort`)*.
  * Nâng cao: **`git rebase --onto <newBase> <oldBase> <localBranch>`** *(cắt đúng 1 đoạn commit gắn sang base khác)*.

---

## Step 4 — Undoing Mistakes & History Inspection

* **Chưa commit:** `git restore <file>` *(bỏ thay đổi working tree)* · `git restore --staged <file>` *(gỡ khỏi staging)*.
* **Đã commit ở local (chưa push lên remote):**
  * `git commit --amend` *(sửa message / thêm file vào commit cuối — đổi SHA!)*.
  * `git reset --soft HEAD~1` *(bỏ commit nhưng giữ nguyên staged)* · `--mixed` *(giữ ở working tree)* · `--hard` *(xóa sạch — cẩn thận!)*.
* **Đã push lên nhánh remote dùng chung:** Dùng **`git revert <sha>`** *(tạo commit đảo ngược mới, **không viết lại lịch sử** — an toàn tuyệt đối!)*.
* **Tiện ích hằng ngày:**
  * `git stash push -m "..."` / `pop` / `list` *(cất tạm việc đang dở)*.
  * `git cherry-pick <sha>` *(nhặt 1 commit lẻ sang nhánh local hiện tại — hay dùng hotfix!)*.
  * `git rebase -i HEAD~N` *(`pick`, `reword`, `squash`, `fixup`, `drop` để dọn đẹp commit local trước khi mở PR)*.
  * **`git reflog`** *(phao cứu sinh — lưu lại mọi nơi `HEAD` từng đứng để cứu commit bị mất sau `reset --hard` hoặc rebase hỏng!)*.
  * **`git bisect`** *(tìm commit gây bug bằng Binary Search trên lịch sử)* · `git blame` *(ai sửa dòng này và trong commit nào)*.

---

## Step 5 — Team Workflow, Tags & Advanced Habits

* **Branching Models:** **GitHub Flow** *(đơn giản: `main` + feature branch + PR — hợp đa số team)* · **Trunk-Based Development** *(nhánh sống rất ngắn + Feature Flags)* · **Git Flow** *(thêm `develop`/`release`/`hotfix` — hợp sản phẩm phát hành theo đợt)*.
* **Commit hygiene:** Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`), giữ PR nhỏ gọn dễ review, review commit diff trước khi push.
* **Tags (đánh mốc release):** `git tag -a v1.0-core-cli -m "..."` + `git push origin v1.0-core-cli` *(annotated tag — có tác giả, ngày, message)*.
* **`git worktree`:** Mở cùng lúc 2 nhánh **local** ở 2 thư mục khác nhau để sửa hotfix mà không cần `stash` hay đổi nhánh liên tục.

---

## 🔥 Common Real-World Cases

### Case 1 — Created Local Branch `A` From `B`, But Opening PR From `A` Into `C`

```text
Before:
    M0 --- C1                    (origin/C - remote snapshot of target branch)
      \
       B1 --- B2                 (origin/B - remote snapshot of branch B)
                \
                 A1 --- A2       (A - local branch, mistakenly branched from B)

If you open PR A -> C directly: PR drags B1, B2 along! (huge wrong diff)

After: git rebase --onto origin/C origin/B A
    M0 --- C1                    (origin/C)
      \      \
       \      A1' --- A2'        (A - local branch, only A's commits replayed on C!)
        B1 --- B2                (origin/B - untouched)
```

```bash
git fetch origin                                # Cập nhật remote-tracking origin/B, origin/C
git rebase --onto origin/C origin/B A           # Cắt riêng commit của local A (bỏ B), gắn lên origin/C
git push --force-with-lease origin A            # Nếu local A đã từng push lên remote A trước đó
```

> **Mẹo dự phòng nếu chỉ có 1–2 commit lẻ (`A1`, `A2`):**
> `git switch -c A-clean origin/C && git cherry-pick <sha-A1> <sha-A2>` *(nhanh, dễ hiểu, không sợ cắt nhầm base!)*.

### Case 2 — Stacked Branch (`feature-2` Branched From `feature-1`), After `feature-1` Was Squash-Merged Into Remote `main`
```bash
git fetch origin
# <old-tip-feature-1> là commit cuối của feature-1 trước khi squash (xem bằng git log)
git rebase --onto origin/main <old-tip-feature-1> feature-2
git push --force-with-lease origin feature-2
```
*Vì remote `main` chỉ có 1 commit squash mới (khác SHA các commit cũ của `feature-1`), `--onto` giúp tránh conflict giả.*

### Case 3 — `git push` Rejected (`non-fast-forward` / Remote Has Newer Commits)
```bash
git fetch origin
git rebase origin/feature-x         # Hoặc: git merge origin/feature-x (nếu nhánh dùng chung)
git push origin feature-x
```

### Case 4 — Accidentally Committed Directly on Local `main` (Not Pushed Yet)
```bash
git switch -c feat/my-fix           # Tạo nhánh local mới giữ nguyên commit vừa làm
git switch main
git reset --hard origin/main        # Đưa nhánh local main quay về khớp remote-tracking origin/main
```

### Case 5 — Forgot a File or Typo in the Last Commit
* **Chưa push lên remote:** `git add <file> && git commit --amend --no-edit`
* **Đã push lên nhánh remote cá nhân:** amend như trên, sau đó `git push --force-with-lease origin <branch>`
* **Đã push lên nhánh remote dùng chung:** **không amend** — tạo commit sửa mới (hoặc `git revert <sha>`).

### Case 6 — Clean `git pull` Defaults (Avoid Messy Merge Commits)
```bash
git config --global pull.rebase true          # pull = fetch + rebase (giữ lịch sử thẳng)
# Hoặc chỉ cho kéo thẳng: git config --global pull.ff only
```

### Case 7 — Rebase Went Wrong or Lost Commits After `reset --hard`
```bash
git rebase --abort                  # Nếu đang kẹt giữa chừng lúc rebase -> quay lại nguyên trạng
git reflog                          # Nếu đã reset/rebase xong -> tìm SHA cũ trước khi lỗi
git switch -c rescue <old-sha>      # Tạo nhánh local cứu lại toàn bộ commit
```

### Case 8 — Check Out & Test a Teammate's PR Locally
```bash
git fetch origin pull/<PR_ID>/head:pr-<PR_ID>     # Tải PR từ remote về nhánh local pr-<ID>
git switch pr-<PR_ID>
# (Hoặc nếu biết tên nhánh remote: git fetch origin && git switch --track origin/<branch>)
```

### Case 9 — Accidentally Pushed a Secret (`.env`, Password, Token) to Remote
* **`git revert` KHÔNG đủ** — secret vẫn nằm mãi trong lịch sử commit cũ!
* Thứ tự bắt buộc: **(1) Xoay / thu hồi secret ngay lập tức** ➔ **(2) Xóa khỏi lịch sử** (`git filter-repo` / BFG) ➔ **(3) Force-push** & báo team clone lại.

---

## 🚀 Full Code-Push Workflows

### Flow 1 — New Feature Branch From Remote `main` to PR
```bash
git fetch origin                                  # [remote -> remote-tracking] cập nhật origin/main
git switch -c feat/booking-expiry origin/main     # [local] tạo nhánh local mới từ origin/main
# ... code ...
git status && git diff                            # Kiểm tra thay đổi trước khi stage
git add -p                                        # Stage từng đoạn có kiểm soát
git commit -m "feat(booking): add expiry job"     # [local] tạo commit trên nhánh local
git fetch origin                                  # [remote -> remote-tracking] kiểm tra main có mới chưa
git rebase origin/main                            # [local] đặt commit mình lên ngọn mới của origin/main
git push -u origin HEAD:feat/booking-expiry       # [local -> remote] tạo nhánh remote & gắn upstream
# -> Mở PR trên GitHub/GitLab: feat/booking-expiry -> main
```

### Flow 2 — Update an Open PR After Review Comments
```bash
# ... sửa theo review ...
git add -A
git commit -m "refactor(booking): extract expiry query"
git fetch origin
git rebase origin/main                            # Nếu remote main vừa có commit mới
git push --force-with-lease origin feat/booking-expiry   # [local -> remote] an toàn hơn --force
```

### Flow 3 — Urgent Hotfix Applied to Both Remote `main` and Remote `develop`
```bash
git fetch origin
git switch -c hotfix/double-charge origin/main    # [local] tách từ remote-tracking origin/main
# ... fix & commit (ghi nhớ SHA, vd abc1234) ...
git push -u origin hotfix/double-charge           # [local -> remote] mở PR vào main -> merge

# Sau đó đưa cùng bản fix sang nhánh develop:
git switch -c hotfix/double-charge-dev origin/develop
git cherry-pick abc1234                           # [local] nhặt đúng commit fix sang develop
git push -u origin hotfix/double-charge-dev       # [local -> remote] mở PR vào develop
```

### Flow 4 — Push Current Local Branch to a Differently Named Remote Branch
```bash
git push origin HEAD:staging                      # [local HEAD -> remote staging]
# Lưu ý: nhánh local `staging` (nếu có) KHÔNG tự nhảy!
# Muốn đồng bộ nhánh local `staging`:
git fetch origin
git switch staging && git merge --ff-only origin/staging
```

---

## 🧩 Data Structures Behind Git (Briefly)
* **DAG (Directed Acyclic Graph):** Mỗi commit trỏ ngược về commit cha (`parent`) tạo đồ thị không chu trình (`merge` = 2 parents).
* **Content-Addressable Storage (SHA Hash):** Mọi `blob` / `tree` / `commit` đều định danh bằng hash nội dung — giải thích vì sao `rebase` tạo **SHA mới**.
* **Binary Search:** `git bisect` tìm commit hỏng trong $O(\log N)$ lần test.
