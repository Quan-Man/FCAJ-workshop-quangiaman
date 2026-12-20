---
title: "Chuẩn bị mã nguồn"
weight: 1
chapter: false
pre: "<b>5.8.1. </b>"
---
### Cấu hình mã nguồn

Frontend của LostLink được xây dựng bằng React, TypeScript và Vite, sử dụng npm để quản lý dependencies.

| **Thông số** | **Giá trị** |
| --- | --- |
| Repository | [QuocDat485/LostLinkProject](https://github.com/QuocDat485/LostLinkProject) |
| Branch kiểm tra | `main` |
| Thư mục Frontend | Thư mục gốc repository |
| Node.js trong môi trường kiểm tra | v24.11.1 |
| npm | 11.6.2 |
| React | `^19.3.1` |
| TypeScript | `~7.0.2` |
| Vite | `^8.4.0` |
| Tailwind CSS | `^4.3.5` |
| AWS Amplify SDK | `^6.22.2` |
| Package manager | npm |
| Lock file | `package-lock.json` |
| Environment template | `.env.example` |

### Các bước thực hiện

#### 1. Clone mã nguồn

Mở Terminal và thực hiện clone repository LostLinkProject:

```bash
git clone https://github.com/QuocDat485/LostLinkProject.git
cd LostLinkProject
```

Mở repository bằng Visual Studio Code:

```bash
code .
```

#### 2. Kiểm tra phiên bản mã nguồn và môi trường

Kiểm tra branch và commit của mã nguồn:

```bash
git branch --show-current
git rev-parse HEAD
```

Kiểm tra phiên bản Node.js và npm:

```bash
node -v
npm -v
```

#### 3. Cài đặt dependencies

Tại thư mục gốc repository, thực hiện cài đặt dependencies từ file `package-lock.json`:

```bash
npm ci
```

Quá trình cài đặt trong môi trường kiểm tra đã hoàn tất thành công với 175 packages được thêm vào và npm không ghi nhận lỗ hổng bảo mật tại thời điểm kiểm tra.

#### 4. Kiểm tra cấu trúc mã nguồn

Kiểm tra các thư mục và file cấu hình chính của Frontend:

| **Thư mục / File** | **Chức năng** |
| --- | --- |
| `src/` | Chứa mã nguồn ứng dụng Frontend. |
| `src/config/env.ts` | Đọc cấu hình môi trường của ứng dụng. |
| `package.json` | Khai báo dependencies và các scripts. |
| `package-lock.json` | Quản lý phiên bản dependencies được khóa. |
| `.env.example` | Cấu hình mẫu kết nối với các dịch vụ AWS. |
| `vite.config.ts` | Cấu hình Vite. |

Sau khi chuẩn bị mã nguồn và dependencies, tiếp tục cấu hình kết nối Amazon Cognito, HTTP API và WebSocket API tại mục 5.8.2.

### Hình ảnh triển khai

#### Repository LostLinkProject

![Repository LostLinkProject](/fcj-workshop-quangiaman/static/images/5-Workshop/5.8.1/frontend-github-repository.png)

#### Cấu trúc mã nguồn Frontend

![Cấu trúc mã nguồn Frontend](/fcj-workshop-quangiaman/static/images/5-Workshop/5.8.1/frontend-source-structure.png)