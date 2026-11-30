# Antigravity Custom Theme & Quota Widget — Mac Handoff

## Ngữ cảnh từ phiên làm việc trên Windows
- **Repository:** `https://github.com/BiViPi/antigravity-custom-theme-rust`
- **Thư mục đồng bộ qua iCloud Drive:** `Documents/GitHub/antigravity-custom-theme-rust`
- **Yêu cầu của người dùng:** Cài đặt trọn bộ `antigravity-custom-theme-rust` (bao gồm Custom Theme + Sidebar Quota Widget hiển thị `%` quota còn lại `5h` & `Weekly` và thời gian reset) cho toàn bộ Antigravity trên **macOS** (tương tự như đã cài xong trên Windows).

## Việc cần thực hiện trên macOS
1. Kiểm tra `cargo` / `rustc` trên máy Mac. Nếu chưa có Rust toolchain, cài đặt bằng:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```
2. Build binary release cho macOS và cài đặt daemon:
   ```bash
   cargo build --release
   ./target/release/agy-theme install
   ```
   *(Lưu ý: Không dùng các file `.exe` trong `target/release` vì đó là binary của Windows.)*
3. Kiểm tra trạng thái & hướng dẫn người dùng khởi động lại Antigravity kèm cờ CDP:
   ```bash
   ./target/release/agy-theme status
   open -a Antigravity --args --remote-debugging-port=0
   ```
4. Sau khi Antigravity mở lại, chạy `./target/release/agy-theme verify` để xác nhận theme và Quota Widget hoạt động.
