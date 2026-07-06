# Hướng dẫn cài đặt & sử dụng — aidlc-testagent (`ata`)

> **Trỏ vào một target, duyệt kế hoạch, nhận về một bộ test chạy xanh.**

`aidlc-testagent` (lệnh ngắn: `ata`) là một AI test agent mã nguồn mở cho **web**,
**Electron desktop**, **REST API** và **mobile**. Nó quan sát ứng dụng đang chạy,
đề xuất một kế hoạch test, để bạn xác nhận, rồi **sinh — chạy — tự chữa (self-heal)**
các file test Playwright thật, có thể commit được.

- **Không telemetry, không lưu API key của model.** Toàn bộ phần suy luận được ủy
  thác cho một LLM CLI đã đăng nhập sẵn ở máy bạn (mặc định: Claude Code).
- Vòng lặp chung: `explore → plan → [confirm] → generate → execute (+stability) → heal`.

> Tài liệu này viết bằng tiếng Việt. Bản README tiếng Anh đầy đủ nằm ở
> [`../README.md`](../README.md).

---

## Mục lục

1. [Yêu cầu hệ thống](#1-yêu-cầu-hệ-thống)
2. [Cài đặt](#2-cài-đặt)
3. [Đăng nhập LLM CLI](#3-đăng-nhập-llm-cli)
4. [Cấu hình lần đầu](#4-cấu-hình-lần-đầu)
5. [Chạy thử nhanh (Quickstart)](#5-chạy-thử-nhanh-quickstart)
6. [Các lệnh CLI](#6-các-lệnh-cli)
7. [Cấu hình chi tiết](#7-cấu-hình-chi-tiết)
8. [Chế độ Manual Explore](#8-chế-độ-manual-explore)
9. [Xác thực (Auth) & tái sử dụng phiên](#9-xác-thực-auth--tái-sử-dụng-phiên)
10. [Kết quả sinh ra](#10-kết-quả-sinh-ra)
11. [Chạy trong CI](#11-chạy-trong-ci)
12. [Dùng qua MCP (Claude Desktop / Claude Code)](#12-dùng-qua-mcp-claude-desktop--claude-code)
13. [Bảo mật & quyền riêng tư](#13-bảo-mật--quyền-riêng-tư)
14. [Xử lý sự cố](#14-xử-lý-sự-cố)

---

## 1. Yêu cầu hệ thống

| Thành phần | Yêu cầu |
| --- | --- |
| **Node.js** | >= 20 (xem `engines` trong `package.json`) |
| **Trình duyệt** | Chromium của Playwright (`npx playwright install chromium`) |
| **LLM CLI** | Một CLI đã đăng nhập cục bộ — mặc định `claude` (Claude Code) |
| **Hệ điều hành** | macOS / Linux / Windows |

Agent **không** cần API key của model. Việc xác thực và tính phí do LLM CLI bạn dùng
tự lo.

---

## 2. Cài đặt

```bash
# 1. Cài dependencies
npm install

# 2. Cài trình duyệt Chromium cho Playwright
npx playwright install chromium

# 3. Build sang dist/ (bắt buộc nếu chạy qua binary `ata` / `npx ata`)
npm run build
```

> **Mẹo dành cho lập trình viên:** trong lúc phát triển bạn có thể chạy trực tiếp
> từ TypeScript, không cần build, bằng script npm:
>
> ```bash
> npm run ata -- <lệnh>        # ví dụ: npm run ata -- list
> ```

---

## 3. Đăng nhập LLM CLI

Agent ủy thác toàn bộ suy luận cho một LLM CLI đã đăng nhập sẵn. Mặc định là
Claude Code (`claude`):

```bash
claude --version        # kiểm tra đã cài chưa — https://docs.claude.com/claude-code
```

Nếu chưa đăng nhập, hãy đăng nhập theo hướng dẫn của CLI đó trước khi chạy `ata`.
Các provider được hỗ trợ trong cấu hình: `claude-cli` (mặc định), `gemini-cli`,
`codex-cli`, `ollama`, `custom`.

---

## 4. Cấu hình lần đầu

Cách nhanh nhất là dùng wizard tương tác — nó tự dò stack của bạn, gợi ý adapter và
các file ngữ cảnh, rồi validate bằng đúng schema Zod mà bộ loader dùng:

```bash
npx ata config
```

Wizard sẽ:

- Tự phát hiện loại target (có dependency Electron → `playwright-electron`; có file
  OpenAPI → `rest-api`; còn lại → `playwright-web`).
- Điền sẵn các glob ngữ cảnh từ `docs/requirements/`, `test-cases/`, `docs/domain/`.
- Hỏi phần còn lại, **không bao giờ ghi đè file một cách âm thầm**.

Các lệnh con hữu ích:

```bash
ata config add            # thêm một target mới
ata config target <tên>   # sửa một target đã có
ata config show           # in ra cấu hình hiệu lực (đã resolve)
```

Không thích wizard? Bạn có thể tự viết `testagent.config.yaml` — xem
[mục 7](#7-cấu-hình-chi-tiết).

---

## 5. Chạy thử nhanh (Quickstart)

```bash
# 1. Đề xuất kế hoạch (KHÔNG sinh code, KHÔNG tốn chi phí chạy test)
npx ata plan todomvc

# 2. Chạy toàn bộ vòng lặp: plan → confirm → generate → execute → heal
npx ata run todomvc

# 3. Cổng kiểm soát CI: chạy mọi target, in bảng PASS/FAIL, exit != 0 nếu fail
npx ata validate
```

Chạy có phạm vi (scope):

```bash
ata run saucedemo --feature docs/requirements/checkout.md   # theo 1 file yêu cầu
ata run saucedemo --scope checkout                          # theo 1 feature đã khai báo
ata run todomvc   --yes                                     # bỏ qua bước xác nhận
ata run todomvc   --dry-run                                 # chỉ sinh code, không chạy
ata run todomvc   --reuse                                   # bỏ plan+generate, chạy spec sẵn có
ata run todomvc   --plan generated/todomvc/plan.json        # sinh từ plan đã duyệt/sửa
```

> **Bước xác nhận (confirmation gate):** khi chạy trong terminal tương tác, `ata run`
> sẽ hiện kế hoạch đề xuất và ghi `plan.md` **trước khi** sinh bất kỳ dòng code nào.
> Dùng `--yes` (hoặc `approval: auto`) để bỏ qua. Trong CI / môi trường không có TTY,
> agent tự duyệt để pipeline không bị treo chờ nhập liệu. Lệnh `plan` thì **không bao
> giờ** sinh code.

---

## 6. Các lệnh CLI

| Lệnh | Chức năng |
| --- | --- |
| `ata explore <target>` | Chỉ quan sát target, lưu `perception.json` để tái dùng (hỗ trợ `--manual`) |
| `ata plan <target>` | Đề xuất pipeline + ghi `plan.md` (không bao giờ sinh code) |
| `ata run <target>` | `plan → confirm → generate → execute → heal` |
| `ata validate` | Chạy mọi target, in bảng PASS/FAIL, exit != 0 nếu fail (cổng CI) |
| `ata list` | Liệt kê các target và adapter đã cấu hình |
| `ata config [add\|target <tên>\|show]` | Wizard tương tác / xem cấu hình |
| `ata ask <câu hỏi>` | Hỏi AI về cấu hình hoặc cách cài đặt (trả lời bằng ngôn ngữ đời thường) |
| `ata guide` | In tài liệu getting-started ngắn ngay trong terminal |
| `ata report <target>` | Ma trận truy vết yêu cầu → test (Phase 2) |

**Các cờ (flags) thường dùng:** `--feature <file>`, `--scope <tên>`, `--diff <ref>`,
`--yes`, `--plan <file>`, `--dry-run`, `--reuse`, `--manual`, `--reuse-perception`,
`--headed`, `--refresh-auth`, `-c/--config <đường-dẫn>`.

Chạy `ata <lệnh> --help` để xem tất cả cờ của một lệnh bất kỳ.

---

## 7. Cấu hình chi tiết

Cấu hình gồm một manifest gốc `testagent.config.yaml` cộng với một file cho mỗi
target. **Thông tin đăng nhập không bao giờ nằm trong YAML** — trường
`credentials_env` chỉ khai báo *tên* biến môi trường để đọc lúc chạy.

### Manifest gốc — `testagent.config.yaml`

```yaml
version: 1
env: staging-only          # staging-only | any — staging-only chặn URL giống production
allow_hosts: []            # thêm host được phép khi ở chế độ staging-only
llm:
  provider: claude-cli     # claude-cli | gemini-cli | codex-cli | ollama | custom
  model: claude-sonnet-4-6 # tùy chọn — truyền thẳng qua --model
  bare: true               # dùng --bare trong CI để chạy tái lập được
  max_turns: 1             # CLI là "bộ suy luận", không phải agent tự chạy
defaults:
  max_heal_attempts: 2
  timeout_ms: 60000
  approval: prompt         # prompt | auto | manual-edit
  max_budget_usd: 10.00    # cổng chi phí cho mỗi lần chạy target; 0 = không giới hạn
  stability:
    runs: 3                # chạy mỗi test mới N lần; chỉ chấp nhận nếu tất cả đều pass
    quarantine: true       # test flaky → cách ly, không đưa vào suite xanh
targets:
  - include: targets/public/*.target.yaml
  - include: targets/private/*.target.yaml   # gitignored; tùy chọn
```

### File target — `targets/<tên>.target.yaml`

```yaml
name: saucedemo            # slug: chữ, số, -, _
adapter: playwright-web    # playwright-web | playwright-electron | rest-api | appium-ios
url: https://www.saucedemo.com     # bắt buộc cho playwright-web
# executable: /path/to/app         # bắt buộc cho playwright-electron
# spec: openapi.yaml               # bắt buộc cho rest-api
# base_url: https://...            # bắt buộc cho rest-api
# app: MyApp.app                   # bắt buộc cho appium-ios
perception: dom            # dom | accessibility | schema

auth:
  strategy: form           # form | none | api | reuse-state | external
  credentials_env: [SAUCE_USER, SAUCE_PASS]   # TÊN biến env — không bao giờ là giá trị
  store_state: .auth/saucedemo.json           # cache phiên tái dùng (gitignored)

context:                   # thứ tự tin cậy: requirements > manual_tests > business > source
  requirements: [docs/requirements/checkout.md]
  manual_tests: [test-cases/checkout.md]
  business: [docs/business-rules.md]
  source: [src/**/*.ts]

scope:
  feature: checkout        # giới hạn vào một feature
  requirement: docs/requirements/checkout.md

success:
  min_scenarios: 3
  must_pass: true
  max_heal_attempts: 2

# output_dir: ../other-repo/tests/ata-generated   # ghi spec sang một repo khác
# surface_guide: "Custom Playwright guidance…"    # ghi đè prompt hướng dẫn surface
```

### Quy tắc quan trọng

- **Credentials:** luôn dùng *tên* biến env trong `credentials_env`, **không bao giờ**
  hardcode giá trị.
- **Thứ tự tin cậy ngữ cảnh:** ý định con người (requirements → manual tests →
  business rules) được ưu tiên hơn source code. Khi ý định và code mâu thuẫn, agent
  **báo cáo** mâu thuẫn đó chứ không âm thầm code theo.
- **`env: staging-only`** được kiểm soát trong code: host giống production bị từ chối
  trừ khi bạn cho phép rõ ràng qua `allow_hosts`, hoặc đặt `env: any`.
- Thư mục `.auth/` nên nằm trong `.gitignore`.
- **`output_dir`** dùng khi bạn muốn `ata` ghi spec vào một codebase riêng.

---

## 8. Chế độ Manual Explore

> **Bạn tự lái trình duyệt — agent biến thao tác thành test.**

Bạn tự do điều hướng ứng dụng trong khi `ata` lặng lẽ quan sát. Mỗi trạng thái
DOM-idle và mỗi cú click được tự động chụp lại kèm tên có ý nghĩa
(`click "Generate" — studio`).

```bash
# Bước 1 — Mở trình duyệt, tự do điều hướng, bấm "✅ Done" khi xong.
ata explore myapp --manual --headed

# Bước 2 — Plan & run dùng lại phiên đã ghi. Không mở lại trình duyệt.
ata plan myapp --reuse-perception
ata run  myapp --reuse-perception --yes
```

`--manual` cũng dùng inline được trên `plan` và `run`:

```bash
ata plan myapp --manual --headed          # explore → plan trong một lần
ata run  myapp --manual --headed --yes    # explore → plan → generate → execute
```

### Thanh công cụ trong trình duyệt

| Nút | Chức năng |
| --- | --- |
| **📌 Checkpoint** | Liệt kê các bước đã chụp; chọn 1, đặt tên, có thể đánh dấu là *tiền điều kiện chung* (ví dụ "after-login"). Lưu vào `checkpoints/<tên>.json`. |
| **🎬 Use case** | Chọn bước bắt đầu và đặt tên luồng, thao tác qua nó, rồi bấm **🏁 End**. Agent gọi LLM và sinh một file test doc markdown ở `use-cases/<tên>.md`. |
| **🌐 N** | Bộ đếm trực tiếp số lời gọi XHR/fetch đã bắt được. Bấm để mở bảng: method, URL, status (có màu), thời gian round-trip. |
| **✅ Done** | Mở panel review để đặt tên, xem trước ảnh chụp từng bước, rồi lưu tất cả. |

### Cấu hình explore ở mức target

```yaml
explore:
  strategy: manual          # auto (mặc định) | manual
  idle_timeout_ms: 2000     # số ms DOM yên lặng trước khi tự chụp (mặc định 2000)
```

**Ghi một lần, chạy nhiều lần** — kể cả trong CI, nhờ `--reuse-perception`.

---

## 9. Xác thực (Auth) & tái sử dụng phiên

```yaml
auth:
  strategy: reuse-state          # nạp phiên đã lưu ở lần explore trước
  store_state: .auth/myapp.json  # file storageState (gitignored)
```

- Sau khi manual explore bấm **Done**, phiên trình duyệt được tự lưu vào
  `.auth/<target>.json`; các spec sinh ra sẽ tự nạp lại nó.
- Dùng `--refresh-auth` để bỏ qua phiên đã lưu và đăng nhập lại từ đầu.
- Với `strategy: form`, agent đọc thông tin đăng nhập từ các biến env khai báo ở
  `credentials_env` (ví dụ `export SAUCE_USER=... SAUCE_PASS=...`).

---

## 10. Kết quả sinh ra

Mỗi lần chạy ghi vào `generated/<target>/`:

| Đường dẫn | Mô tả |
| --- | --- |
| `perception.json` | Hành trình đã ghi (accessibility snapshot nhiều bước). Tái dùng bằng `--reuse-perception`. |
| `plan.md` | Kế hoạch dạng người đọc & sửa được. Xem lại rồi chạy lại bằng `--plan`. |
| `plan.json` | Kế hoạch dạng máy mà generator tiêu thụ. |
| `tests/*.spec.ts` + `pages/*` | Các spec `@playwright/test` **thật, commit được**. |
| `checkpoints/<tên>.json` | Checkpoint đặt tên khi manual explore (tiền điều kiện chung). |
| `use-cases/<tên>.md` | Test doc markdown do LLM sinh cho mỗi use case đã ghi. |
| `<target>-<tên>.har` | Log mạng HAR 1.2 (chỉ XHR/fetch), một file cho mỗi use case. Import vào Chrome DevTools hoặc Insomnia để soi API. |

Thư mục `generated/` mặc định bị gitignore. Khuyến nghị: **commit** cho target công
khai, **bỏ qua** cho target riêng tư.

### Định nghĩa "hoàn thành" (mỗi target)

Một target **PASS** khi: sinh ra ≥ `min_scenarios` kịch bản, suite chạy xanh
(`must_pass`), vượt qua cổng stability (không test nào đã chấp nhận bị flaky), mọi
lần chữa (heal) nằm trong `max_heal_attempts`, và toàn bộ nằm trong `max_budget_usd`.
`ata validate` tổng hợp mọi target và exit != 0 nếu bất kỳ target bắt buộc nào fail.

---

## 11. Chạy trong CI

```bash
npx ata validate
```

- Chạy tất cả target, in bảng PASS/FAIL, **exit != 0** nếu có target fail → phù hợp
  làm cổng chặn merge.
- Trong CI / không có TTY, bước xác nhận tự động được duyệt nên pipeline không treo.
- Đặt `llm.bare: true` trong config để lần chạy tái lập được.
- Cung cấp credentials qua **secret của CI** (biến env), không bao giờ đặt trong YAML.

---

## 12. Dùng qua MCP (Claude Desktop / Claude Code)

Agent đi kèm một MCP server (`ata-mcp` / `aidlc-testagent-mcp`) để bất kỳ client MCP
nào cũng có thể điều khiển mà không cần terminal. Các tool: `ata_list`, `ata_plan`,
`ata_run`, `ata_validate`, `ata_explore`.

**Claude Code:**

```bash
claude mcp add aidlc-testagent npx aidlc-testagent-mcp --cwd /đường-dẫn/tới/project
```

**Claude Desktop** — thêm vào `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "aidlc-testagent": {
      "command": "npx",
      "args": ["aidlc-testagent-mcp"],
      "cwd": "/đường-dẫn/tới/project"
    }
  }
}
```

Server đọc `testagent.config.yaml` từ thư mục `cwd` đã cấu hình. Chi tiết xem
[`../integrations/README.md`](../integrations/README.md).

---

## 13. Bảo mật & quyền riêng tư

- **Không telemetry** — không SDK phân tích, không phone-home, dưới bất kỳ hình thức nào.
- **Không lưu API key của model** trong repo — suy luận được ủy thác cho LLM CLI cục bộ.
- **`env: staging-only`** được ép trong code: host giống production bị từ chối trừ khi
  được allowlist rõ ràng (`allow_hosts`) hoặc đặt `env: any`.
- **Repo công khai = chỉ target công khai.** App nội bộ, URL staging, binary và luồng
  riêng đặt trong `targets/private/` (gitignored). Credentials lấy từ biến env / CI
  secret, không bao giờ trong YAML; phiên đã lưu nằm trong `.auth/` (gitignored).
- **Rào chắn hành động (Phase 1):** các động từ phá hủy (delete/pay/send) bị gắn cờ /
  chặn bởi policy mặc định thận trọng.

---

## 14. Xử lý sự cố

| Triệu chứng | Cách xử lý |
| --- | --- |
| `No targets configured` | Chạy `ata config` để thêm target, rồi `ata list` để kiểm tra. |
| `No target named "x"` | Xem tên đúng bằng `ata list`; tên là trường `name` trong file target. |
| LLM không khả dụng / preflight lỗi | Kiểm tra `claude --version` và đảm bảo CLI đã đăng nhập. Đổi provider trong `llm.provider` nếu cần. |
| Host production bị từ chối | Đó là do `env: staging-only`. Thêm host vào `allow_hosts`, hoặc đặt `env: any` (cẩn trọng). |
| Trình duyệt không mở được | Chạy lại `npx playwright install chromium`. |
| Test bị flaky | Cổng stability sẽ cách ly nó. Tăng `stability.runs` hoặc để `quarantine: true`. |
| Muốn xem log chi tiết | Đặt biến env `ATA_VERBOSE=1` trước khi chạy lệnh. |
| Cần hỏi nhanh về cấu hình | Dùng `ata ask "câu hỏi của bạn"` — AI trả lời kèm YAML copy được. |

---

## Tài liệu liên quan

- [`../README.md`](../README.md) — README đầy đủ (tiếng Anh).
- [`../CHANGELOG.md`](../CHANGELOG.md) — lịch sử thay đổi.
- [`../integrations/README.md`](../integrations/README.md) — đóng gói MCP / hệ sinh thái AIDLC.
- Lệnh `ata guide` — tham chiếu getting-started ngay trong terminal.

---

*MIT License — xem [`../LICENSE`](../LICENSE).*
