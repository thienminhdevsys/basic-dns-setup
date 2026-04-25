# 🌐 Basic DNS Setup — Solution

> **Roadmap.sh Project** | Devops · DNS · Beginner  
> Thiết lập Custom Domain cho GitHub Pages và Server thực tế

---

## 📋 Mục lục

- [Tổng quan giải pháp](#tổng-quan-giải-pháp)
- [DNS là gì và hoạt động như thế nào?](#dns-là-gì-và-hoạt-động-như-thế-nào)
- [Task 1 — Custom Domain cho GitHub Pages](#task-1--custom-domain-cho-github-pages)
- [Task 2 — Custom Domain cho Server (KVM + Cloudflare Tunnel)](#task-2--custom-domain-cho-server-kvm--cloudflare-tunnel)
- [DNS Records thực tế trong dự án](#dns-records-thực-tế-trong-dự-án)
- [Vấn đề gặp phải và cách xử lý](#vấn-đề-gặp-phải-và-cách-xử-lý)
- [Bài học rút ra](#bài-học-rút-ra)

---

## Tổng quan giải pháp

| Yêu cầu | Giải pháp thực tế | Lý do |
|---|---|---|
| Custom domain (mua) | Cloudflare Pages `*.pages.dev` | Miễn phí, không chờ duyệt |
| DigitalOcean Droplet | Máy ảo KVM local | Đã có từ dự án Static Site Server |
| Task #1: GitHub Pages | Cloudflare Pages + auto-deploy | Domain cấp ngay lập tức |
| Task #2: VPS server | Cloudflare Quick Tunnel | KVM không có IP public |

### Kết quả cuối cùng

```
Task #1 ✅  https://dns-thienminhdevsys.pages.dev
Task #2 ✅  https://subsidiaries-tomato-clay-flight.trycloudflare.com
```

---

## DNS là gì và hoạt động như thế nào?

### Khái niệm cốt lõi

**DNS (Domain Name System)** là hệ thống chuyển đổi tên miền (domain) thành địa chỉ IP mà máy tính có thể hiểu được.

```
Người dùng gõ:   dns-thienminhdevsys.pages.dev
                          ↓
DNS Resolution:   Tìm IP của domain này là gì?
                          ↓
Kết quả:          104.18.4.103  →  Kết nối đến server
```

### Các loại DNS Record

| Record | Chức năng | Ví dụ trong dự án |
|--------|-----------|-------------------|
| **A** | Trỏ domain → IPv4 | `dns-thienminhdevsys.pages.dev` → `104.18.4.103` |
| **CNAME** | Trỏ domain → domain khác | `thienminhdevsys.is-a.dev` → `thienminhdevsys.github.io` |
| **AAAA** | Trỏ domain → IPv6 | Không dùng trong dự án này |
| **MX** | Mail server | Không dùng trong dự án này |
| **TXT** | Xác minh domain | Cloudflare tự tạo để verify |

### Quy trình DNS Resolution đầy đủ

```
┌─────────────────────────────────────────────────────────────────┐
│                    DNS Resolution Flow                          │
│                                                                 │
│  [Trình duyệt]                                                  │
│       │ gõ: dns-thienminhdevsys.pages.dev                      │
│       ▼                                                         │
│  [DNS Cache]  ──── Đã cache? ──→ Trả về IP ngay                │
│       │ Chưa cache                                              │
│       ▼                                                         │
│  [Recursive Resolver] (ISP / 8.8.8.8 / 1.1.1.1)               │
│       │ Hỏi: IP của pages.dev nameserver là gì?                │
│       ▼                                                         │
│  [Root Nameserver]                                              │
│       │ Trả về: .dev nameserver                                 │
│       ▼                                                         │
│  [.dev TLD Nameserver]                                          │
│       │ Trả về: pages.dev nameserver (của Cloudflare)          │
│       ▼                                                         │
│  [Cloudflare Nameserver]                                        │
│       │ Trả về: A record = 104.18.4.103                        │
│       ▼                                                         │
│  [Trình duyệt kết nối đến 104.18.4.103]                        │
│       │                                                         │
│       ▼                                                         │
│  [Cloudflare Pages Server]                                      │
│       │ Kiểm tra Host header: dns-thienminhdevsys.pages.dev    │
│       │ Tìm project khớp với domain                            │
│       ▼                                                         │
│  [Trả về nội dung repo gh-deployment-workflow] ✅               │
└─────────────────────────────────────────────────────────────────┘
```

### DNS trong dự án này nằm ở đâu?

```
Task #1 — DNS nằm ở Cloudflare (tự động)
─────────────────────────────────────────
dns-thienminhdevsys.pages.dev
         │
         │  A record (tự động)
         ▼
    104.18.4.103  ←── Cloudflare CDN Server
    104.18.5.103  ←── Cloudflare CDN Server (backup)
         │
         │  HTTP Host header matching
         ▼
    Cloudflare Pages project: dns-thienminhdevsys
         │
         │  Serve files
         ▼
    /index.html từ repo gh-deployment-workflow ✅


Task #2 — DNS nằm ở Cloudflare Tunnel (tự động)
─────────────────────────────────────────────────
*.trycloudflare.com
         │
         │  Cloudflare routes traffic
         ▼
    198.41.192.7  ←── Cloudflare Edge (Singapore)
         │
         │  Tunnel connection (QUIC protocol)
         ▼
    Máy ảo KVM (192.168.122.61)
         │
         │  localhost:80
         ▼
    Nginx → /var/www/mywebsite/html/index.html ✅
```

---

## Task 1 — Custom Domain cho GitHub Pages

### Mục tiêu
Trỏ một domain tùy chỉnh vào GitHub Pages site `thienminhdevsys.github.io/gh-deployment-workflow/`

### GitHub Pages site (đã có từ project trước)

```
URL:    https://thienminhdevsys.github.io/gh-deployment-workflow/
Repo:   https://github.com/thienminhdevsys/gh-deployment-workflow
Deploy: GitHub Actions (tự động khi push lên main)
```

### Giải pháp: Cloudflare Pages

Thay vì mua domain, dùng **Cloudflare Pages** — họ cấp domain `*.pages.dev` miễn phí ngay lập tức.

#### Cách thực hiện

**1. Tạo Cloudflare Pages project**

```
Cloudflare Dashboard
  → Workers & Pages
  → "Looking to deploy Pages? Get started"  ← chú ý: không phải nút Create lớn
  → Connect to Git
  → Chọn repo: gh-deployment-workflow
```

**2. Cấu hình build**

```yaml
Project name:      dns-thienminhdevsys
Production branch: main
Build command:     (để trống — static HTML, không cần build)
Build output:      (để trống)
```

**3. Kết quả**

```
Domain được cấp: dns-thienminhdevsys.pages.dev
Auto-deploy:     Mỗi lần push lên main → Cloudflare tự deploy
```

### DNS Record — Task #1

```
Type    Name                                Value              TTL
─────────────────────────────────────────────────────────────────
A       dns-thienminhdevsys.pages.dev       104.18.4.103      Auto
A       dns-thienminhdevsys.pages.dev       104.18.5.103      Auto
```

> **Tại sao có 2 A record?**  
> Cloudflare dùng kỹ thuật **Round Robin DNS** — 2 IP để phân tải.  
> Nếu 1 server down, server kia vẫn phục vụ được (High Availability).

### Verify

```bash
# Kiểm tra DNS đã propagate chưa
dig dns-thienminhdevsys.pages.dev A

# Kết quả mong đợi:
;; ANSWER SECTION:
dns-thienminhdevsys.pages.dev. 300 IN A 104.18.4.103
dns-thienminhdevsys.pages.dev. 300 IN A 104.18.5.103
```

**Kiểm tra trực quan:** https://dnschecker.org → nhập `dns-thienminhdevsys.pages.dev` → chọn A

### Kết quả Task #1

```
✅ URL:     https://dns-thienminhdevsys.pages.dev
✅ Nội dung: Hello, GitHub Actions!
✅ Deploy:  Tự động từ GitHub repo
```

---

## Task 2 — Custom Domain cho Server (KVM + Cloudflare Tunnel)

### Mục tiêu
Trỏ một domain vào web server đang chạy trên máy ảo KVM local.

### Thách thức: Máy ảo không có IP public

```
Máy ảo KVM: 192.168.122.61  ←── IP nội bộ
Internet:   Không thể kết nối trực tiếp vào IP nội bộ
```

### Giải pháp: Cloudflare Quick Tunnel

Cloudflare Tunnel tạo kết nối **từ trong máy ảo ra ngoài** — không cần mở port, không cần IP public.

```
Internet ──→ Cloudflare Edge ──→ Tunnel ──→ KVM ──→ Nginx
```

### Cấu trúc Nginx trên KVM

```
/etc/nginx/
├── sites-available/
│   ├── default          ← ⚠️ Phải disable cái này
│   └── mywebsite        ← ✅ Config đúng của dự án
└── sites-enabled/
    └── mywebsite        ← Chỉ link đến mywebsite

/var/www/mywebsite/html/
└── index.html           ← File website của dự án
```

**Nội dung `/etc/nginx/sites-enabled/mywebsite`:**

```nginx
server {
    listen 80;
    server_name 192.168.122.61;

    root /var/www/mywebsite/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Cài đặt Cloudflare Tunnel

```bash
# 1. Cài cloudflared
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb \
  -o cloudflared.deb
sudo dpkg -i cloudflared.deb

# 2. Verify cài thành công
cloudflared --version

# 3. Chạy Quick Tunnel
cloudflared tunnel --url http://localhost:80
```

### DNS Record — Task #2

```
Type    Name                                        Value                   TTL
───────────────────────────────────────────────────────────────────────────────
A       *.trycloudflare.com                         198.41.192.7 (CF Edge)  Auto
CNAME   subsidiaries-tomato-clay-flight             cfargotunnel.com        Auto
```

> **Cơ chế:** Cloudflare tạo URL ngẫu nhiên → DNS trỏ vào Cloudflare Edge server  
> → Edge server forward traffic vào tunnel connection → KVM → Nginx

### Verify

```bash
# Từ máy tính bất kỳ trên internet
curl -I https://subsidiaries-tomato-clay-flight.trycloudflare.com

# Kết quả mong đợi:
HTTP/2 200
content-type: text/html
server: nginx/1.x.x
```

**Log từ máy ảo khi tunnel hoạt động:**

```
INF Your quick Tunnel has been created! Visit it at:
    https://subsidiaries-tomato-clay-flight.trycloudflare.com

INF Registered tunnel connection
    connIndex=0
    connection=e844b5ba-4cd6-40ae-ae13-e2cae8f00b1f
    location=sin17        ← Singapore edge server
    protocol=quic         ← UDP-based, nhanh hơn TCP
```

### Kết quả Task #2

```
✅ URL:      https://subsidiaries-tomato-clay-flight.trycloudflare.com
✅ Nội dung: Welcome to MY WEBSITE!
✅ Server:   Nginx trên KVM (192.168.122.61)
✅ Protocol: QUIC (UDP) — kết nối nhanh, ổn định
```

---

## DNS Records thực tế trong dự án

### Bảng tổng hợp toàn bộ

| # | Type | Domain | Value | Task | Kết quả |
|---|------|--------|-------|------|---------|
| 1 | CNAME | `thienminhdevsys.is-a.dev` | `thienminhdevsys.github.io` | #1 | ❌ PR bị đóng |
| 2 | **A** | `dns-thienminhdevsys.pages.dev` | `104.18.4.103` | #1 | ✅ Hoạt động |
| 3 | **A** | `dns-thienminhdevsys.pages.dev` | `104.18.5.103` | #1 | ✅ Hoạt động |
| 4 | CNAME | `*.trycloudflare.com` | `Cloudflare Tunnel Edge` | #2 | ✅ Hoạt động |

### Giải thích chi tiết từng record

#### Record #1 — CNAME (is-a.dev attempt)
```
thienminhdevsys.is-a.dev  →  CNAME  →  thienminhdevsys.github.io
```
- **Mục đích:** Subdomain miễn phí từ cộng đồng is-a.dev
- **Cơ chế:** CNAME = bí danh (alias) → trỏ đến domain khác thay vì IP
- **Lý do thất bại:** PR bị đóng vì website chưa hoàn chỉnh và không đủ tiêu chí "dev related"

#### Record #2 & #3 — A Record (Cloudflare Pages)
```
dns-thienminhdevsys.pages.dev  →  A  →  104.18.4.103
dns-thienminhdevsys.pages.dev  →  A  →  104.18.5.103
```
- **Mục đích:** Trỏ domain vào Cloudflare CDN server
- **Cơ chế:** A record = trỏ trực tiếp đến địa chỉ IPv4
- **Round Robin:** 2 IP để phân tải và tăng availability

#### Record #4 — Tunnel Record (Cloudflare Tunnel)
```
*.trycloudflare.com  →  Cloudflare Edge (198.41.192.7)  →  Tunnel  →  KVM
```
- **Mục đích:** Expose máy ảo KVM (IP nội bộ) ra internet
- **Cơ chế:** Tunnel = kết nối ngược từ KVM ra Cloudflare
- **Không cần:** Mở port, IP public, firewall rules

### Sơ đồ DNS tổng thể

```
                     INTERNET
                         │
          ┌──────────────┼──────────────┐
          │                             │
          ▼                             ▼
dns-thienminhdevsys              *.trycloudflare.com
    .pages.dev                          │
          │                             │
     A records                   Cloudflare Edge
  104.18.4.103                    198.41.192.7
  104.18.5.103                         │
          │                         QUIC Tunnel
          ▼                             │
   Cloudflare Pages                     ▼
   CDN Network              KVM: 192.168.122.61
          │                             │
          ▼                        localhost:80
   gh-deployment-workflow               │
   /index.html                          ▼
          │                    /var/www/mywebsite
          ▼                       /html/index.html
   "Hello, GitHub Actions!"            │
        ✅ Task #1                      ▼
                              "Welcome to MY WEBSITE!"
                                   ✅ Task #2
```

---

## Vấn đề gặp phải và cách xử lý

### Vấn đề 1: is-a.dev CI failed — `"record"` vs `"records"`

**Lỗi:**
```
thienminhdevsys.json: Missing required field: records
```

**Nguyên nhân:** File JSON dùng `"record"` thay vì `"records"` (thiếu chữ **s**)

**File sai:**
```json
{
    "record": {
        "CNAME": "thienminhdevsys.github.io"
    }
}
```

**File đúng:**
```json
{
    "owner": {
        "username": "thienminhdevsys",
        "email": "thien.buiminh.devsys@gmail.com"
    },
    "records": {
        "CNAME": "thienminhdevsys.github.io"
    }
}
```

**Bài học:** Đọc kỹ schema documentation trước khi submit. Dùng https://jsonlint.com để validate JSON.

---

### Vấn đề 2: is-a.dev PR bị đóng

**Lý do maintainer đóng:**
```
reason: incomplete website
reason: not dev related
```

**Yêu cầu của is-a.dev:**
- Website phải là portfolio/personal site liên quan đến **software development**
- Website phải hoàn chỉnh, có nội dung thực sự

**Giải pháp:** Chuyển sang Cloudflare Pages — không phụ thuộc vào người duyệt, domain cấp ngay lập tức.

---

### Vấn đề 3: Nginx hiển thị trang mặc định thay vì site dự án

**Triệu chứng:** Truy cập tunnel URL thấy "Welcome to nginx!" thay vì site dự án.

**Nguyên nhân:**
```
/etc/nginx/sites-enabled/
├── default    ← load port 80 với priority cao hơn (default_server)
└── mywebsite  ← bị override bởi default
```

**Cách xử lý:**
```bash
# Disable site default
sudo rm /etc/nginx/sites-enabled/default

# Kiểm tra config không lỗi
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx

# Verify
curl http://localhost
# → Phải thấy: "Welcome to MY WEBSITE!"
```

**Bài học:** Nginx đọc site theo thứ tự — `default_server` luôn được ưu tiên. Phải disable site default trước khi custom site có hiệu lực.

---

### Vấn đề 4: Cloudflare Tunnel không authorize được

**Lỗi:**
```
No domains or subdomains found in any account you currently have access to.
```

**Nguyên nhân:**
```
*.pages.dev  ≠  Cloudflare Zone domain

pages.dev là domain của Cloudflare — không phải domain riêng
Màn hình authorize tunnel chỉ hiển thị Zone domains (domain bạn tự thêm vào)
```

**Giải pháp:** Dùng Quick Tunnel thay vì Named Tunnel
```bash
# Named Tunnel (cần Zone domain) — KHÔNG dùng được
cloudflared tunnel login
cloudflared tunnel create my-tunnel

# Quick Tunnel (không cần gì thêm) — DÙNG ĐƯỢC
cloudflared tunnel --url http://localhost:80
```

---

### Vấn đề 5: Nhầm Workers với Pages trên Cloudflare

**Triệu chứng:** Tạo project nhưng thấy tab "Bindings", "Workers Logs" thay vì deploy website.

**Nguyên nhân:** Cloudflare gộp Workers và Pages vào chung — nút Create mặc định tạo Worker.

```
❌ SAI: Workers & Pages → Create (nút xanh lớn) → Tạo Worker
✅ ĐÚNG: Workers & Pages → cuộn xuống → "Looking to deploy Pages? Get started"
```

| | Workers | Pages |
|---|---|---|
| Dùng cho | Chạy code JavaScript/logic | Host static website |
| Tab | Bindings, Triggers | Deployments, Custom domains |
| Với dự án này | ❌ Không phù hợp | ✅ Đúng |

---

## Bài học rút ra

### Về DNS

1. **A record vs CNAME record**
   - `A record` → trỏ đến **IP** (dùng khi có IP tĩnh: VPS, Droplet)
   - `CNAME record` → trỏ đến **domain khác** (dùng cho GitHub Pages, CDN không có IP cố định)

2. **DNS Propagation**
   - Thay đổi DNS cần thời gian lan truyền toàn cầu (vài phút đến 48 giờ)
   - Kiểm tra tại: https://dnschecker.org
   - Lệnh kiểm tra: `dig domain.com A`

3. **Round Robin DNS**
   - Nhiều A record cho cùng 1 domain → phân tải và tăng availability
   - Cloudflare Pages dùng 2 IP: `104.18.4.103` và `104.18.5.103`

4. **TTL (Time To Live)**
   - Thời gian DNS resolver cache kết quả
   - TTL thấp → thay đổi nhanh nhưng tốn bandwidth
   - TTL cao → ổn định hơn, ít query hơn

### Về Cloudflare

5. **Cloudflare Pages vs Workers**
   - Pages = static site hosting (HTML, CSS, JS files)
   - Workers = serverless code execution
   - Luôn vào đúng sản phẩm trước khi cấu hình

6. **Cloudflare Tunnel**
   - Giải pháp expose server nội bộ ra internet không cần IP public
   - Quick Tunnel: URL ngẫu nhiên, không cần cấu hình, phù hợp test/lab
   - Named Tunnel: URL cố định, cần Zone domain, phù hợp production

### Về Nginx

7. **sites-available vs sites-enabled**
   - `sites-available/` = tất cả config (active hay không)
   - `sites-enabled/` = chỉ config Nginx đang đọc (symlink)
   - `default_server` được ưu tiên → phải disable nếu muốn dùng config riêng

### Về quy trình làm việc

8. **Đọc log kỹ khi CI failed**
   - Log luôn chỉ ra dòng và lý do cụ thể
   - Trong dự án này: `Missing required field: records` → biết ngay cần sửa gì

9. **Có phương án dự phòng**
   - is-a.dev thất bại → chuyển ngay sang Cloudflare Pages
   - Named Tunnel không được → dùng Quick Tunnel
   - Luôn có Plan B trước khi bắt đầu

---

## Tech Stack

```
GitHub Actions    → CI/CD, auto-deploy khi push code
Cloudflare Pages  → Static site hosting + custom domain
Cloudflare Tunnel → Expose local server ra internet
Nginx             → Web server trên KVM
Ubuntu Server     → OS của máy ảo KVM
cloudflared       → Tunnel client trên server
```

---

## Tài liệu tham khảo

- [Cloudflare Pages Documentation](https://developers.cloudflare.com/pages/)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [GitHub Pages Custom Domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [Nginx Configuration Guide](https://nginx.org/en/docs/beginners_guide.html)
- [DNS Checker Tool](https://dnschecker.org)
- [is-a.dev Register](https://github.com/is-a-dev/register)

---

*Dự án hoàn thành — [roadmap.sh Basic DNS Setup](https://roadmap.sh/projects/basic-dns)*
