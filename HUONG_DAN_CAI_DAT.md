# Hướng dẫn cài đặt AIONE Remote Lab

AIONE Remote Lab giúp giáo viên quản lý phòng máy: xem màn hình, chiếu bài, gửi và thu bài, khóa máy học sinh. Vì có các chức năng này, Windows hoặc phần mềm diệt virus có thể hỏi lại hoặc chặn nhầm khi cài.

**Bạn không cần tắt phần mềm diệt virus để cài.** Nếu gặp cảnh báo, hãy làm theo các bước dưới đây.

## 1. Tải đúng file

Chỉ tải từ trang phát hành chính thức: <https://github.com/aione-io-vn/AIONE-Remote-Lab-Public/releases/latest>

| File | Cài ở đâu |
|---|---|
| `Setup_Teacher.exe` | Máy giáo viên |
| `Setup_Student.exe` | Từng máy học sinh |

Người cài cần có quyền quản trị (Administrator) trên máy.

## 2. Kiểm tra file trước khi mở

Mở PowerShell trong thư mục chứa file và chạy lệnh sau (đổi tên file nếu là máy học sinh):

```powershell
Get-FileHash .\Setup_Teacher.exe -Algorithm SHA256
```

So dòng **Hash** với mã SHA-256 ghi ở trang phát hành của đúng phiên bản đó (có từ sau bản 2.4.48). Chữ hoa hay chữ thường đều được.

**Nếu hai mã khác nhau: không mở file.** Xóa file và tải lại từ trang chính thức.

## 3. Windows báo "Windows protected your PC"

Bộ cài chưa có chữ ký số nên Windows chưa nhận ra nhà phát hành. Nếu mã ở bước 2 đã khớp:

1. Bấm **More info** (Thông tin thêm).
2. Bấm **Run anyway** (Vẫn chạy).
3. Ở hộp thoại hỏi quyền quản trị, bấm **Yes**. Dòng "Unknown publisher" là bình thường với bản này.

Trên một số máy Windows 11, **Smart App Control** có thể chặn hẳn và không có nút "Run anyway". Khi đó hãy liên hệ người phụ trách phòng máy hoặc tác giả, đừng tải file từ nơi khác.

## 4. Phần mềm diệt virus chặn hoặc xóa file

Trước hết kiểm tra lại mã SHA-256 ở bước 2. Chỉ thêm vào danh sách tin cậy khi mã đã khớp, và **chỉ thêm đúng thư mục của phần mềm**:

- Máy giáo viên: `C:\Program Files\AIONE\TeacherLab`
- Máy học sinh: `C:\Program Files\AIONE\StudentAgent`

Thư mục đã thêm sẽ không được quét nữa, nên đừng thêm cả ổ đĩa hay thư mục Downloads.

Để biết máy đang dùng phần mềm nào: mở **Windows Security → Virus & threat protection → Manage providers**.

| Phần mềm | Cách thêm |
|---|---|
| Windows Defender | Windows Security → Virus & threat protection → Manage settings → Add or remove exclusions → Add an exclusion → Folder |
| Kaspersky | Settings → Threats and Exclusions (bản mới: Exclusions and actions on object detection) → Manage exclusions. [Trang hỗ trợ](https://support.kaspersky.com/us/kaspersky-for-windows/201385) |
| ESET | Nhấn F5 → Scans (hoặc Detection engine → Exclusions) → Performance exclusions → Edit. [Trang hỗ trợ](https://support.eset.com/en/kb2769) |
| Avast | Menu → Settings → General → Exceptions → Add exception. [Trang hỗ trợ](https://support.avast.com/en-ph/article/168/?option=av) |

Tên mục có thể khác đôi chút tùy phiên bản. Nếu file đã bị cách ly, hãy khôi phục trong mục Quarantine hoặc Protection history, rồi cài lại.

## 5. Cài xong nhưng hai máy không thấy nhau

1. Hai máy phải cùng một mạng nội bộ và dùng cùng mã phòng.
2. Bộ cài đã tự mở tường lửa của Windows. Nếu máy có Kaspersky, ESET hay phần mềm khác **có tường lửa riêng**, cần cho phép các chương trình sau trong tường lửa đó:
   - Máy giáo viên: `TeacherLab.exe`
   - Máy học sinh: `StudentAgent.exe`, `StudentKiosk.exe`, `AioneGuard.exe`, `StudentUpdater.exe`
3. Nếu tường lửa hỏi theo cổng, chỉ mở trong mạng nội bộ, không mở ra Internet:

| Cổng | Dùng để |
|---|---|
| UDP 8887, 8888 | Tìm máy, kết nối, điều khiển |
| UDP 8889, 8891 | Gửi bài, Thu bài |
| UDP 5000 | Chiếu màn hình xuống máy học sinh |
| UDP 5002, 5003 | Máy học sinh gửi hình và phản hồi khi chiếu |
| TCP 8890 | Máy học sinh tải bản cập nhật từ máy giáo viên |

## 6. Các chương trình trên máy học sinh

| File | Việc làm |
|---|---|
| `StudentAgent.exe` | Kết nối với máy giáo viên, gửi hình màn hình, nhận lệnh |
| `StudentKiosk.exe` | Hiện màn hình giáo viên khi chiếu |
| `AioneGuard.exe` | Dịch vụ nền: khóa Internet theo lệnh, báo máy đang ở màn hình đăng nhập |
| `StudentUpdater.exe` | Cài bản cập nhật, chỉ nhận bản có khóa ký của tác giả |

Hãy cho người dùng máy biết rằng giáo viên có thể xem và điều khiển màn hình trong giờ học.

## 7. Vẫn bị chặn

Liên hệ qua <https://www.aione.io.vn> và gửi kèm: ảnh chụp cảnh báo, tên và phiên bản phần mềm diệt virus, phiên bản AIONE. Nếu phần mềm bị nhận nhầm là virus, tác giả sẽ gửi file cho hãng đó kiểm tra lại.
