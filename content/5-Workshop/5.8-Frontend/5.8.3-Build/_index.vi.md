---
title: "Build mã nguồn Frontend"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---
### Cấu hình Build

LostLink sử dụng TypeScript và Vite để tạo các tệp tĩnh phục vụ triển khai Frontend trên Hosting.

| **Thông số** | **Giá trị** |
| --- | --- |
| Build command | `npm run build` |
| Build script | `tsc -b && vite build` |
| Build output directory | `dist/` |
| Vite plugins | React, Tailwind CSS |

### Các bước thực hiện

1. Mở Terminal tại thư mục gốc repository LostLinkProject.
2. Kiểm tra dependencies và cấu hình Environment Variables đã chuẩn bị ở các mục trước.
3. Thực hiện build mã nguồn:

```bash
npm run build
```

4. Kiểm tra kết quả build trong Terminal.
5. Kiểm tra thư mục `dist/` sau khi build thành công.
6. Sử dụng nội dung trong thư mục `dist/` để triển khai Frontend lên Hosting.
