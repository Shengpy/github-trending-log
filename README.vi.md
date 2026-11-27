# GitHub Trending Log

[English](README.md) · **Tiếng Việt**

Nhật ký hằng ngày các repo đang lên trên GitHub, lấy từ [trendshift.io](https://trendshift.io) (top ngày, top tuần, top tháng). Mỗi repo có tóm tắt ngắn bằng tiếng Việt: dùng để làm gì, ai sẽ dùng; kèm ngôn ngữ, số sao/fork, hạng trên trendshift và hai nhãn:

- **SECURITY**: liên quan bảo mật (detection, pentest, reverse engineering, OSINT, audit…)
- **2 NGUỒN**: có mặt ở cả top tuần và top ngày

Toàn bộ project là một file `index.html` tự chứa.

![Tổng quan](docs/screenshots/overview.png)

## Trang có gì

| Mục | Nội dung |
|---|---|
| **Top tuần hiện tại** | Bảng xếp hạng tuần mới nhất: tổng sao GitHub, sao/fork tăng trong tuần, thay đổi hạng và tóm tắt từng repo. Repo security được gom lên thanh màu cam ở đầu bảng. |
| **Top tháng** | Bảng xếp hạng tháng của trendshift, kèm số ngày mỗi repo nằm trong top tuần. |
| **Xu hướng top tuần** | Biểu đồ đường số sao tăng ở mỗi lần cập nhật. Chọn tối đa 4 repo bằng các nút phía trên; rê chuột để xem số chính xác. |
| **Repo mới theo ngày** | Mỗi ngày một mục: tóm tắt xu hướng, sau đó chỉ liệt kê repo lần đầu xuất hiện, tách theo top tuần và top ngày. |

<table>
<tr>
<td><img src="docs/screenshots/trend-chart.png" alt="Biểu đồ xu hướng top tuần"></td>
<td><img src="docs/screenshots/overview-dark.png" alt="Giao diện tối"></td>
</tr>
<tr>
<td align="center">Biểu đồ xu hướng</td>
<td align="center">Giao diện tối (theo cài đặt hệ thống)</td>
</tr>
<tr>
<td><img src="docs/screenshots/daily-entry.png" alt="Mục theo ngày"></td>
<td><img src="docs/screenshots/monthly.png" alt="Top tháng"></td>
</tr>
<tr>
<td align="center">Mục theo ngày: chỉ repo mới</td>
<td align="center">Top tháng</td>
</tr>
</table>

## Cách xem

- Mở trực tiếp `index.html` bằng trình duyệt, hoặc
- Bật GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**, rồi mở `https://<owner>.github.io/github-trending-log/`.

## Cách hoạt động

Toàn bộ dữ liệu nằm trong một khối JSON bên trong `index.html`:

```html
<script type="application/json" id="trend-data">
{
  "repos":  { "owner/repo": { "purpose": "...", "lang": "Rust", "sec": false } },
  "months": [ { "month": "2026-10", "items": [ { "ts": 1, "repo": "owner/repo", "stars": 15900, "forks": 1400 } ] } ],
  "days":   [ { "date": "2026-11-26", "week": "2026-48", "summary": "...",
                "weekly": [ { "ts": 1, "repo": "owner/repo", "stars": 19100, "forks": 387 } ],
                "daily":  { "ok": true, "items": [ { "ts": 1, "repo": "owner/repo", "score": 705 } ] } } ],
  "gh":     { "owner/repo": { "s": 18900, "f": 900, "d": "2026-11-26", "ps": 9400, "pd": "2026-11-22" } }
}
</script>
```

| Khoá | Ý nghĩa |
|---|---|
| `repos` | Mỗi repo từng xuất hiện một mục: tóm tắt (`purpose`), ngôn ngữ đã xác nhận (`lang`), cờ security (`sec`). |
| `months` | Top tháng. `stars`/`forks` là số tăng trong tháng, không phải tổng. |
| `days` | Mỗi lần cập nhật một object. `weekly` = top tuần trendshift (số tăng trong tuần); `daily` = top ngày trendshift (`score` là điểm xếp hạng của trendshift, không phải số sao). |
| `gh` | Tổng sao/fork lấy từ GitHub API. `s`/`f` hiện tại, `d` ngày lấy, `ps`/`pd` giá trị và ngày lần trước. Chỉ tăng, không giảm. |

JavaScript của trang đọc khối này, lấy số liệu mới nhất của từng repo, xếp hạng lại rồi vẽ mọi bảng và biểu đồ. Cập nhật trang chỉ cần sửa JSON, không đụng HTML/CSS/JS.

## Tự động cập nhật hằng ngày

Một scheduled task của Claude có thể mỗi sáng lấy dữ liệu trendshift, viết tóm tắt cho repo mới, cập nhật JSON rồi push lên repo này. Prompt dán sẵn:

- [prompts/daily-update.vi.md](prompts/daily-update.vi.md) (tiếng Việt)
- [prompts/daily-update.en.md](prompts/daily-update.en.md) (tiếng Anh)

Thay `<OWNER>/<REPO>` bằng repo của bạn, đặt lịch chạy hằng ngày và cấp quyền push cho task.

## Trang đi kèm: Repo quan tâm

Trang "Repo quan tâm" gom các repo bạn muốn theo dõi lâu dài: tóm tắt, ghi chú cách áp dụng, xếp một nhóm theo công dụng chính và gắn tag để lọc. Ảnh minh hoạ dùng 6 repo mẫu.

<img src="docs/screenshots/favorites.png" alt="Trang Repo quan tâm (6 repo mẫu)" width="600">

Prompt dựng trang và đồng bộ hằng ngày: [prompts/favorites.vi.md](prompts/favorites.vi.md) (tiếng Việt) · [prompts/favorites.en.md](prompts/favorites.en.md) (tiếng Anh).

## Lưu ý

- Nút **☆ Quan tâm** chỉ hoạt động ở bản gốc trên Claude (cần bộ lưu trữ của artifact). Ngoài Claude, nút tự ẩn; mọi phần khác vẫn chạy bình thường.
- Tóm tắt do Claude viết dựa trên mô tả và README của repo. Repo có dấu hiệu lạm dụng hoặc vi phạm điều khoản được ghi cảnh báo ngay trong tóm tắt. Luôn tự xem xét repo trước khi chạy.
- Dữ liệu: [trendshift.io](https://trendshift.io) và GitHub REST API.
