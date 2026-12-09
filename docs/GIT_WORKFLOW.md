# Quy trình làm việc với Git & GitHub (một người làm)

> Mục tiêu: làm việc **như trong một team thật** dù chỉ có một mình. Lịch sử
> commit, Pull Request, Issue, CI và Release trên GitHub chính là **bằng chứng
> trong CV** rằng bạn biết quy trình chuyên nghiệp.
>
> Repo: `github.com/oabga/NeoPay-Platform` · Nhánh chính: `main`

---

## 1. Nguyên tắc

1. **`main` luôn xanh.** Mọi commit trên `main` đều build được và pass test.
2. **Không push thẳng lên `main`.** Mọi thay đổi, kể cả sửa 1 chữ trong docs,
   đều đi qua branch → Pull Request → CI → merge.
3. **Một việc = một Issue = một branch = một PR.** PR nhỏ (lý tưởng < 400 dòng thay đổi).
4. **Squash merge.** Mỗi PR thành đúng 1 commit đẹp trên `main`.
5. **Commit theo Conventional Commits.** Đọc lịch sử là hiểu project tiến triển ra sao.
6. **Không bao giờ commit secret** (`.env`, key, mật khẩu).

### Vì sao chọn GitHub Flow, không dùng Git Flow
| | GitHub Flow (chọn) | Git Flow |
|---|---|---|
| Nhánh | `main` + nhánh ngắn hạn | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` |
| Phù hợp | Một người/team nhỏ, deploy liên tục | Sản phẩm phát hành theo đợt, nhiều version song song |
| Chi phí | Thấp | Cao, nhiều merge qua lại |

Một người làm mà dùng Git Flow chỉ tạo thêm thủ tục, không thêm giá trị.

---

## 2. Thiết lập một lần

### 2.1 Máy local
```bash
# Danh tính (dùng email GitHub hoặc email noreply của GitHub để ẩn email thật)
git config --global user.name  "Gia Bao"
git config --global user.email "<id>+<username>@users.noreply.github.com"

git config --global init.defaultBranch main
git config --global pull.rebase true          # pull = fetch + rebase, không tạo merge commit thừa
git config --global fetch.prune true          # tự xóa nhánh remote đã bị xóa
git config --global rebase.autoStash true
git config --global core.autocrlf false       # để .gitattributes quyết định (máy đang là true)
git config --global core.editor "code --wait" # hoặc notepad
```

Cài **GitHub CLI** (`gh`, hiện máy chưa có): `winget install GitHub.cli`, rồi `gh auth login`.

`.gitattributes` ở gốc repo (thống nhất xuống dòng LF, tránh diff "toàn bộ file" trên Windows):
```
* text=auto eol=lf
*.cmd text eol=crlf
*.bat text eol=crlf
*.jar binary
*.png binary
```

### 2.2 Cài đặt repo trên GitHub (Settings)

**General → Pull Requests**
- [x] Allow squash merging → *Default commit message:* **Pull request title**
- [ ] Allow merge commits (tắt)
- [ ] Allow rebase merging (tắt)
- [x] Always suggest updating pull request branches
- [x] Automatically delete head branches

**Rules → Rulesets → New branch ruleset** (target: `main`)
- Enforcement: **Active**. Không thêm bạn vào *Bypass list*, để chính bạn cũng không lỡ push thẳng.
- [x] Restrict deletions
- [x] Block force pushes
- [x] Require linear history
- [x] Require a pull request before merging → **Required approvals: 0**
  (bạn không tự approve PR của mình được; để 1 thì sẽ không bao giờ merge được)
- [x] Require status checks to pass → chọn job CI (vd `build`) *sau khi* CI đã chạy ít nhất 1 lần
- [x] Require conversation resolution before merging

**Security / Advanced Security**
- [x] Secret scanning + **Push protection** (chặn push khi lộ key)
- [x] Dependabot alerts + Dependabot security updates

### 2.3 Tổ chức công việc
- **Milestones** = Stage trong `CHECKLIST.md`: `Stage 0 – Khung dự án`, `Stage 1 – Identity`, …
- **Labels:** `type:feat`, `type:fix`, `type:docs`, `type:chore`, `type:test`,
  `svc:identity`, `svc:ledger`, `svc:payment`, `svc:infra`…, `stretch`.
- **GitHub Projects** (board): cột `Backlog → Todo → In progress → In review → Done`.
- Mỗi gạch đầu dòng lớn trong `CHECKLIST.md` → 1 Issue gắn milestone + label.

### 2.4 File mẫu trong repo
`.github/pull_request_template.md`:
```markdown
## Mục đích
<!-- Thay đổi gì, vì sao. Liên kết use case/BR trong BUSINESS_SPEC nếu có -->

Closes #

## Cách kiểm tra
<!-- Lệnh đã chạy, request Postman, ảnh chụp -->

## Checklist
- [ ] `mvn verify` pass ở local
- [ ] Có test cho logic mới (unit / IT)
- [ ] Không sửa Flyway migration đã merge, chỉ thêm file mới
- [ ] Không có secret, log không lộ token/PIN/số TK
- [ ] Đã cập nhật docs (ARCHITECTURE / BUSINESS_SPEC / CHECKLIST) nếu thay đổi thiết kế
- [ ] Đã tự review tab "Files changed"
```

`.github/ISSUE_TEMPLATE/task.md`: mô tả, tiêu chí hoàn thành (acceptance criteria), liên kết docs.

---

## 3. Quy ước đặt tên branch

```
<loại>/<số-issue>-<mô-tả-ngắn-gạch-ngang>
```

| Loại | Dùng cho | Ví dụ |
|---|---|---|
| `feat/` | Tính năng mới | `feat/14-ledger-post-journal` |
| `fix/` | Sửa bug | `fix/27-transfer-deadlock` |
| `refactor/` | Đổi cấu trúc, không đổi hành vi | `refactor/31-extract-outbox-lib` |
| `test/` | Chỉ thêm/sửa test | `test/18-concurrency-it` |
| `docs/` | Tài liệu | `docs/5-git-workflow` |
| `chore/` | Build, dependency, cấu hình | `chore/3-maven-wrapper` |
| `ci/` | GitHub Actions | `ci/4-build-workflow` |

Chữ thường, không dấu, ngắn. Branch sống **tối đa vài ngày**.

---

## 4. Commit: Conventional Commits

```
<type>(<scope>): <mô tả ngắn, thể mệnh lệnh, ≤ 72 ký tự>

<thân: giải thích VÌ SAO, không lặp lại diff. Xuống dòng ở ~72 ký tự>

<footer: Closes #14 / BREAKING CHANGE: ...>
```

- **type:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`, `build`
- **scope:** tên service/lib: `identity`, `ledger`, `payment`, `risk`, `gateway`,
  `common-web`, `infra`, `docs`…
- Viết tiếng Anh (thống nhất, nhà tuyển dụng đọc được).

Ví dụ tốt:
```
feat(ledger): post balanced journal with ordered row locks

Lock accounts by ascending id before updating balances so two
concurrent opposite transfers cannot deadlock.

Closes #14
```
```
fix(payment): retry ledger call with same journal key on timeout
test(ledger): add 100-thread transfer invariant test
chore(build): add maven wrapper
docs(architecture): describe saga recovery job
feat(payment)!: require Idempotency-Key header      ← "!" = breaking change
```

Ví dụ xấu: `update`, `fix bug`, `wip`, `final`, `abc`.

Thói quen:
- **Commit nhỏ, thường xuyên** khi đang làm trên branch (mỗi bước chạy được).
- Mỗi commit một ý: đừng trộn "thêm tính năng" với "format lại cả file".
- Trước khi mở PR có thể dọn commit bằng `git commit --fixup` + `git rebase -i --autosquash`.
  Không bắt buộc, vì squash merge sẽ gộp lại.
- Xem lại trước khi commit: `git status`, `git diff --staged`. Tránh `git add .` mù.

---

## 5. Vòng đời một thay đổi (làm mỗi ngày)

### Bước 1 — Tạo Issue
```bash
gh issue create --title "Ledger: post journal API" \
  --label "type:feat,svc:ledger" --milestone "Stage 2 – Ledger"
```
Ghi **acceptance criteria** trong Issue, ví dụ "Σ posting = 0; trùng journal_key trả kết quả cũ; có IT".

### Bước 2 — Tạo branch từ `main` mới nhất
```bash
git switch main
git pull
git switch -c feat/14-ledger-post-journal
# hoặc: gh issue develop 14 --checkout   (tự tạo branch gắn với issue)
```

### Bước 3 — Code + commit nhỏ
```bash
git add services/ledger-service/src/main/java/.../PostJournalService.java
git commit -m "feat(ledger): add PostJournalService skeleton"
# ... làm tiếp, commit tiếp
mvn -B verify          # chạy trước khi push
```

### Bước 4 — Push và mở **Draft PR** sớm
```bash
git push -u origin feat/14-ledger-post-journal
gh pr create --draft --fill --base main
```
Draft PR giúp CI chạy ngay trên mỗi lần push, phát hiện lỗi sớm.

### Bước 5 — Cập nhật branch khi `main` đã thay đổi
```bash
git fetch origin
git rebase origin/main
# giải quyết conflict nếu có → git add <file> → git rebase --continue
git push --force-with-lease     # CHỈ trên branch của mình, không bao giờ trên main
```

### Bước 6 — Tự review (bước quan trọng nhất khi làm một mình)
1. Đặt tiêu đề PR theo Conventional Commits (nó sẽ thành commit message trên `main`).
2. Điền template: mục đích, cách kiểm tra, `Closes #14`.
3. Mở tab **Files changed**, đọc từng dòng như đang review code của người khác.
   Tự để comment cho chỗ đáng chú ý (giải thích quyết định, trade-off).
4. Nếu được, **nghỉ một lúc** rồi đọc lại. Bạn sẽ thấy lỗi mà lúc viết không thấy.
5. Có thể nhờ Claude review: `/code-review` hoặc "review PR này".
6. Bấm **Ready for review**.

### Bước 7 — Chờ CI xanh rồi merge
```bash
gh pr checks --watch
gh pr merge --squash --delete-branch
```
Kiểm tra commit message cuối cùng trước khi xác nhận squash (tiêu đề + `Closes #14`).

### Bước 8 — Dọn dẹp
```bash
git switch main
git pull
git branch -d feat/14-ledger-post-journal   # nếu còn
```
Issue tự đóng nhờ `Closes #14`; card trên Project tự sang Done.

---

## 6. Phiên bản & Release

**Semantic Versioning** `MAJOR.MINOR.PATCH[-alpha.N|-beta.N|-rc.N]`. Bảng tag
theo từng Stage, môi trường deploy, go/no-go và rollback nằm ở
**`RELEASE_PLAN.md`** (mục 4–8). Phần dưới chỉ là lệnh thao tác.

```bash
git switch main && git pull
git tag -a v0.1.0 -m "Stage 0: project skeleton"
git push origin v0.1.0
gh release create v0.1.0 --generate-notes --title "v0.1.0 – Project skeleton"
```
`--generate-notes` tự liệt kê các PR, nhờ squash commit đặt tên đẹp.
Về sau có thể tự động hóa bằng **release-please** (đọc Conventional Commits →
CHANGELOG + version). Cập nhật `<version>` trong `pom.xml` cùng lúc với tag.

---

## 7. CI tối thiểu (`.github/workflows/ci.yml`)

Chạy trên `pull_request` và `push` vào `main`:
1. Checkout
2. `actions/setup-java` với Temurin 25, cache Maven
3. `./mvnw -B verify` (Testcontainers chạy được vì runner Ubuntu có Docker sẵn)
4. (Stage 3.5+) merge `main` → build & push image GHCR → deploy staging; tag `v*` → deploy production (Stage 8). Chi tiết: `RELEASE_PLAN.md` mục 5

Tên job (vd `build`) chính là status check bắt buộc trong ruleset.

**Dependabot** (`.github/dependabot.yml`): `maven` + `github-actions`, hằng tuần.
Mỗi PR Dependabot cũng đi qua CI rồi bạn squash merge như PR thường.

---

## 8. Tình huống đặc biệt

| Tình huống | Cách làm |
|---|---|
| Phát hiện bug trên `main` | Issue → `fix/<n>-...` → PR như bình thường (không có "hotfix" riêng) |
| PR đã merge gây lỗi | Nút **Revert** trên PR (tạo PR đảo ngược) hoặc `git revert <sha>` trên branch mới → PR. Không reset/force-push `main` |
| Lỡ commit lên `main` local (chưa push) | `git switch -c feat/x` (mang commit theo) → `git switch main` → `git reset --hard origin/main` |
| Lỡ commit secret | **Coi như đã lộ**: thu hồi/đổi key ngay. Xóa khỏi lịch sử chỉ là bước phụ (`git filter-repo`) |
| Branch quá to | Tách: PR 1 = migration + domain, PR 2 = API, PR 3 = test tích hợp. Có thể dùng *stacked PR* (PR 2 base trên branch PR 1) |
| Đang làm dở, cần chuyển việc | `git stash push -m "wip ledger"` hoặc commit `wip:` rồi chỉnh trước khi mở PR |
| Mất commit | `git reflog` → tìm sha → `git switch -c rescue <sha>` |
| Thử nghiệm ý tưởng | Branch `spike/<tên>`, không merge; viết kết luận vào ADR |
| Flyway migration đã merge bị sai | **Không sửa file cũ**, thêm `V<n+1>__fix_...sql` |

---

## 9. Làm việc cùng Claude

- Claude **chỉ** tạo branch/commit/push/PR **khi bạn yêu cầu**, và theo đúng quy trình này.
- Claude **không bao giờ merge** PR; bấm merge là quyết định của bạn.
- Đúng tinh thần `CLAUDE.md`: bạn tự code; Claude giải thích, review PR,
  gợi ý commit message, giúp xử lý conflict/rebase.
- Commit có Claude viết hộ sẽ có dòng `Co-Authored-By`, minh bạch ai làm gì.

---

## 10. Cheat sheet hằng ngày

```bash
# bắt đầu việc mới
git switch main && git pull
git switch -c feat/<n>-<mo-ta>

# trong lúc làm
git status && git diff
git add <file> && git commit -m "feat(<scope>): ..."
mvn -B verify

# đẩy lên & mở PR
git push -u origin HEAD
gh pr create --draft --fill

# cập nhật theo main
git fetch && git rebase origin/main && git push --force-with-lease

# xong
gh pr ready && gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull
```

## 11. Lỗi hay gặp cần tránh
- Push thẳng `main` → ruleset sẽ chặn; đừng thêm mình vào bypass.
- PR khổng lồ "Stage 2 xong" → không ai review nổi, kể cả chính bạn.
- Message `update`/`fix` → lịch sử vô nghĩa khi nhà tuyển dụng xem.
- `git push --force` (không `--with-lease`) → có thể ghi đè mất commit.
- Merge khi CI đỏ "vì chỉ sửa docs".
- Để branch sống hàng tuần → conflict lớn.
- Commit `target/`, `.idea/`, `.env` → đã có `.gitignore`, luôn kiểm tra `git status`.
