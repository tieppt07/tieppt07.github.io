---
layout: post
title: "Tối ưu Release và Deployment: Nên Làm Gì, Tránh Làm Gì?"
---

Đưa một ứng dụng từ môi trường phát triển lên production không chỉ là chuyện build cho chạy được. Một quy trình release tốt cần đạt đồng thời ba mục tiêu: build nhanh, deploy an toàn và vận hành ổn định. Khi image quá nặng, cấu hình build thiếu tối ưu hoặc container chưa được harden đúng cách, chi phí release tăng lên rất nhanh và rủi ro ở production cũng tăng theo.

Bài viết này tổng hợp các ý chính từ các tài liệu tham chiếu về Docker image optimization, Webpack performance, Vite performance, Cargo build configuration và Docker security. Mục tiêu là gom lại thành một bài post có thể dùng trực tiếp cho website, theo hướng thực chiến: nên làm gì, không nên làm gì, và vì sao.

> Key takeaway: Tối ưu release không phải là tối ưu từng công cụ riêng lẻ. Hiệu quả thật sự đến từ việc giảm lãng phí trên toàn bộ pipeline, từ build artifact, dependency graph cho tới bảo mật container.

## Docker Image

Docker image là nền tảng của hầu hết pipeline triển khai hiện đại. Image càng gọn thì thời gian build, push, pull và rollout càng ngắn. Quan trọng hơn, image nhỏ thường cũng đồng nghĩa với ít package thừa hơn, từ đó giảm bề mặt tấn công.

### Nên làm

- Dùng base image tối giản như Alpine, slim hoặc distroless khi phù hợp.
- Tách build stage và runtime stage bằng multistage build.
- Gộp các lệnh cài đặt hợp lý để giảm layer thừa.
- Tận dụng cache bằng cách đặt các bước ít thay đổi ở phía trên Dockerfile.
- Dùng `.dockerignore` để loại file không phục vụ runtime.
- Đưa dữ liệu runtime ra volume hoặc storage bên ngoài.
- Tích hợp scan image vào CI/CD.

### Không nên làm

- Không dùng base image quá lớn nếu ứng dụng không cần.
- Không copy toàn bộ source, cache và file bí mật vào image runtime.
- Không đặt `COPY . .` quá sớm nếu phía sau còn bước cài dependency lớn.
- Không giữ lại compiler hoặc tool build trong image production.
- Không đóng gói log, backup hoặc dữ liệu runtime vào image.

### Ví dụ nên làm

```bash
// dockerfile
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```


```bash
// dockerignore
node_modules
dist
.git
.env
coverage
*.log
```

### Ví dụ không nên làm

```dockerfile
FROM node:20
WORKDIR /app

COPY . .
RUN npm install
RUN npm run build

CMD ["npm", "start"]
```

> Key takeaway: Dockerfile tốt là Dockerfile chỉ mang vào production đúng những gì ứng dụng cần để chạy, không hơn.

## Webpack Performance

Ở các dự án frontend lớn, build chậm ảnh hưởng trực tiếp đến vòng lặp phát triển. Với Webpack, cải thiện hiệu năng thường đến từ việc giới hạn phạm vi xử lý và giảm số lượng tác vụ phải chạy ở mỗi lần compile.

### Nên làm

- Cập nhật Webpack, Node.js và package manager lên phiên bản ổn định mới.
- Giới hạn loader bằng `include` hoặc `exclude`.
- Giảm số lượng plugin và loader không thực sự cần thiết.
- Tối ưu phần resolve để giảm số lần truy cập filesystem.
- Giữ bundle nhỏ bằng cách loại bỏ code thừa và chia chunk hợp lý.
- Bật persistent cache.
- Dùng watch mode và compile in memory cho môi trường dev.
- Chọn `devtool` phù hợp với mục tiêu debug và tốc độ.
- Với TypeScript, tách transpile và type checking.

### Không nên làm

- Không áp loader trên toàn bộ workspace hoặc cả `node_modules` nếu không cần.
- Không đưa các plugin production nặng vào development mode.
- Không giữ entry chunk quá lớn khi cần incremental build nhanh.
- Không lạm dụng worker pool vì overhead có thể lớn hơn lợi ích.
- Không bỏ qua việc profile custom plugin hoặc loader.

### Ví dụ nên làm

```js
import path from "node:path";

export default {
	cache: {
		type: "filesystem",
	},
	devtool: "eval-cheap-module-source-map",
	module: {
		rules: [
			{
				test: /\.tsx?$/,
				include: path.resolve(process.cwd(), "src"),
				use: [
					{
						loader: "ts-loader",
						options: {
							transpileOnly: true,
						},
					},
				],
			},
		],
	},
	resolve: {
		extensions: [".ts", ".tsx", ".js"],
		symlinks: false,
	},
};
```

### Ví dụ không nên làm

```js
export default {
	devtool: "source-map",
	module: {
		rules: [
			{
				test: /\.(js|ts|tsx)$/,
				loader: "babel-loader",
			},
		],
	},
	optimization: {
		minimize: true,
	},
};
```

> Key takeaway: Webpack nhanh hơn khi nó phải xử lý ít file hơn, ít plugin hơn và ít bước tối ưu hơn trong lúc phát triển.

## Vite Performance

Vite nhanh theo mặc định, nhưng điều đó không có nghĩa là dự án lớn sẽ luôn nhanh. Khi codebase phát triển, plugin nhiều hơn và import graph phức tạp hơn, hiệu năng dev server vẫn có thể giảm rõ rệt.

### Nên làm

- Kiểm tra browser setup, đặc biệt là extension và cache settings.
- Audit plugin đang dùng và giữ số lượng plugin ở mức tối thiểu.
- Tối ưu các hook nặng trong plugin như `buildStart`, `configResolved`, `resolveId`, `load`, `transform`.
- Viết import tường minh để giảm resolve cost.
- Cấu hình TypeScript phù hợp nếu muốn import trực tiếp `.ts` hoặc `.tsx`.
- Tránh barrel file ở những vùng code lớn.
- Warm up các file hay được truy cập nếu có request waterfall.
- Ưu tiên native tooling hoặc chuỗi transform ngắn hơn.
- Dùng profile và debug log trước khi chỉnh cấu hình.

### Không nên làm

- Không thêm plugin chỉ vì tiện nếu Vite đã xử lý tốt.
- Không để plugin chạy logic nặng ngay khi server khởi động.
- Không lạm dụng barrel exports ở các thư mục lớn.
- Không thêm quá nhiều lớp xử lý CSS, SVG hoặc transform mã nguồn.
- Không warm up toàn bộ codebase một cách máy móc.

### Ví dụ nên làm

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
	plugins: [react()],
	resolve: {
		extensions: [".mjs", ".js", ".ts", ".tsx", ".json"],
	},
	server: {
		warmup: {
			clientFiles: ["./src/components/BigComponent.tsx", "./src/utils/big-utils.ts"],
		},
	},
});
```

```ts
import { formatCurrency } from "./utils/formatCurrency.ts";
```

### Ví dụ không nên làm

```ts
export * from "./formatCurrency";
export * from "./formatDate";
export * from "./parseAmount";
```

```ts
import { formatCurrency } from "./utils";
```

> Key takeaway: Với Vite, chiến lược tốt nhất không phải là thêm tối ưu, mà là giảm bớt lượng công việc Vite phải làm mỗi khi server khởi động và transform file.

## Cargo Build cho Rust

Rust cho phép tinh chỉnh build rất sâu. Tuy nhiên, không có cấu hình nào phù hợp cho mọi mục tiêu. Muốn tối ưu đúng, trước tiên phải xác định đang ưu tiên runtime speed, binary size hay compile time.

### Nên làm

- Dùng `cargo build --release` khi đánh giá hiệu năng thật.
- Tách rõ mục tiêu giữa dev profile và release profile.
- Dùng `codegen-units`, LTO và target CPU khi đã benchmark.
- Tối ưu binary size bằng `opt-level`, `panic` và `strip` khi phù hợp.
- Dùng linker nhanh hơn như `lld` hoặc `mold` nếu môi trường hỗ trợ.
- Giảm debug info ở dev profile nếu không cần debugger đầy đủ mỗi ngày.
- Benchmark từng thay đổi một.

### Không nên làm

- Không đánh giá runtime performance bằng dev build.
- Không bật tối ưu mạnh hàng loạt nếu chưa đo hiệu quả.
- Không hy sinh hoàn toàn khả năng debug chỉ để lấy lợi ích nhỏ.
- Không dùng một cấu hình release cực đoan cho mọi môi trường.
- Không quên rằng profile trong dependency không có ý nghĩa như profile ở root workspace.

### Ví dụ nên làm

```toml
[profile.release]
codegen-units = 1
lto = "thin"
panic = "abort"

[profile.dev]
debug = "line-tables-only"
```

```bash
cargo build --release
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

### Ví dụ không nên làm

```bash
cargo run
```

```toml
[profile.release]
lto = "fat"
strip = "symbols"
panic = "abort"
codegen-units = 1
opt-level = "z"
```

> Key takeaway: Rust build tối ưu là bài toán đánh đổi. Mỗi lựa chọn nên đi sau benchmark, không nên đi trước benchmark.

## Docker Security

Bảo mật container không bắt đầu ở production. Nó bắt đầu từ tài khoản developer, cách quản lý token, cách xử lý secret và cách scan image trong pipeline.

### Nên làm

- Bật xác thực hai lớp cho tài khoản Docker.
- Dùng access token trong CI/CD thay cho mật khẩu.
- Scan image định kỳ trước khi promote lên staging hoặc production.
- Dùng secrets đúng cách thay vì nhúng trực tiếp vào image hoặc source code.
- Theo dõi Docker Engine security và security best practices.
- Đưa kiểm tra bảo mật vào đầu pipeline, không để dồn về cuối.

### Không nên làm

- Không dùng chung tài khoản hoặc chia sẻ mật khẩu Docker.
- Không hard-code secret trong Dockerfile hoặc file cấu hình commit lên repository.
- Không bỏ qua bước scan image chỉ vì build thành công.
- Không cho rằng container mặc định đã đủ an toàn.
- Không để token có quyền quá rộng hoặc không xoay vòng.

### Ví dụ nên làm

```yaml
services:
	app:
		image: myapp:latest
		secrets:
			- db_password

secrets:
	db_password:
		file: ./secrets/db_password.txt
```

```yaml
steps:
	- name: Login to Docker
		run: echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USERNAME" --password-stdin
```

### Ví dụ không nên làm

```dockerfile
ENV DB_PASSWORD=super-secret-password
ENV API_TOKEN=plain-text-token
```

```yaml
services:
	app:
		environment:
			DB_PASSWORD: super-secret-password
```

> Key takeaway: Container security hiệu quả đến từ việc cô lập secret, kiểm soát quyền truy cập và scan image sớm, không phải từ việc sửa chữa ở phút cuối trước release.

## Checklist Áp Dụng Nhanh

Nếu cần bắt đầu ngay, đây là checklist ngắn gọn cho team release:

### Nên làm

- Dùng image nhỏ và tách build stage khỏi runtime stage.
- Giữ Dockerfile tối ưu cache và có `.dockerignore`.
- Giảm plugin, loader và transform không cần thiết.
- Profile build trước khi tối ưu sâu.
- Dùng release build để đo hiệu năng thật.
- Tích hợp scan image và quản lý secrets chuẩn trong pipeline.

### Không nên làm

- Không tối ưu theo cảm tính mà không benchmark.
- Không đưa file rác, tool build hoặc secrets vào image production.
- Không bật tối ưu production nặng trong lúc phát triển nếu không cần.
- Không hy sinh hoàn toàn khả năng debug để đổi lấy lợi ích nhỏ.
- Không trì hoãn kiểm tra bảo mật đến cuối chu kỳ release.

> Key takeaway: Nếu team chưa biết bắt đầu từ đâu, hãy ưu tiên ba việc trước: làm image nhỏ hơn, giảm chi phí build và đưa security scan vào pipeline.

## Kết luận

Một quy trình release tốt không nhất thiết phải phức tạp, nhưng phải có chủ đích. Docker cần gọn, công cụ build cần ít việc hơn, Rust cần cấu hình đúng mục tiêu và bảo mật phải được tích hợp ngay từ đầu. Khi những nguyên tắc này được áp dụng đồng thời, thời gian phát hành ngắn hơn, chi phí hạ tầng thấp hơn và hệ thống production an toàn hơn.

## Nguồn tham khảo

- Docker Image Optimization: https://devopscube.com/reduce-docker-image-size/
- Webpack Build Performance: https://webpack.js.org/guides/build-performance/
- Vite Performance: https://vite.dev/guide/performance.html
- Cargo Build Configuration for Rust: https://nnethercote.github.io/perf-book/build-configuration.html
- Docker Security for Developers: https://docs.docker.com/security/

Ghi chú: mục tham chiếu Vite trong nội dung gốc trỏ nhầm sang trang Webpack, nên phần Vite trong bài này được tổng hợp theo tài liệu hiệu năng chính thức của Vite.
