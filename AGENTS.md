# Hướng dẫn bàn giao BetterSave

## Tổng quan dự án

BetterSave là một mod dạng script cho Mindustry với các chức năng chính sau.

- Đóng gói bản lưu game hiện tại, sơ đồ và các thiết lập chiến dịch cần thiết vào bản sao lưu `.smsf`. Hỗ trợ lưu nhanh và tải nhanh.
- Quản lý nhiều hồ sơ người chơi trên thiết bị.
- Dùng kho GitHub hoặc Gitee làm nơi lưu trữ đám mây. Mod hỗ trợ tải lên ghi đè, tải xuống ghi đè và xóa dữ liệu đám mây. Khi truyền dữ liệu, mod dùng mã băm để quyết định tệp nào có thể dùng lại và tệp nào cần tải xuống.
- Cung cấp hộp thoại Cài đặt để đặt số bản sao lưu tối đa và khoảng thời gian tự lưu. Mod tự xóa các bản sao lưu cũ nhất khi vượt giới hạn.
- Kiểm tra thời điểm cập nhật trên thiết bị và đám mây, cùng phiên bản game, trước khi tải lên hoặc tải xuống để tránh ghi đè nhầm.

Điểm vào của mã là `scripts/main.js`. Khi được nạp, mod đăng ký giao diện và căn cứ vào cấu hình để hỏi có đồng bộ khi khởi động game hoặc thoát chiến dịch hay không.

## Bắt đầu dành cho người bảo trì mới

- Môi trường chạy là Rhino JS của Mindustry (`minGameVersion: 136` trong `mod.json`, đã thử trên bản Steam 160.8). Script chạy trực tiếp từ thư mục gốc của kho mã nguồn, không cần bước biên dịch.
- Đóng gói nội dung mod (`mod.json`, `scripts/`, `bundles/`, `sprites/`, `icon.png`) thành tệp ZIP có `mod.json` ở thư mục gốc. Ví dụ, tạo `build/betterSave vX.Y.Z.zip` rồi đặt tệp vào thư mục `mods` của Mindustry. `build/` đã nằm trong `.gitignore`.
- Đặt nội dung mod ở thư mục gốc của kho mã nguồn để trình duyệt mod trong game có thể nhập trực tiếp từ GitHub (zipball). `mod.json` phải cùng cấp với `scripts/` và các thư mục nội dung, không đặt chúng dưới `src/`.
- Chia thay đổi thành các commit nhỏ, mỗi hạng mục hoàn thành một commit. Viết thông điệp commit bằng tiếng Trung.
- Cập nhật trường `version` trong `mod.json`. Tăng số minor khi thêm tính năng và tăng số patch khi sửa lỗi hoặc điều chỉnh nhỏ.
- Trước khi commit, chạy `node --check` cho mọi tệp `scripts/**/*.js`, kiểm tra mọi đường dẫn `require` và bảo đảm không có phụ thuộc vòng. Xem mục «Cách kiểm tra» ở cuối tài liệu.
- Tuân theo các quy ước sau.
  - Chiều phụ thuộc là `main.js → ui → cloud → archive/player/game → store → platform`. Tầng dưới không được gọi `require` tới tầng trên.
  - Mỗi mô-đun xuất thành phần bằng `exports.xxx = ...`. Viết đầy đủ đường dẫn `require`. Khi nạp mô-đun ở một thư mục, phải ghi rõ `.../index` vì Rhino không tự tìm `index`.
  - Tránh khai báo biến ở cấp cao nhất của mô-đun trùng tên với lớp Java, chẳng hạn `Scl`, `Align` và `Version`. Rhino sẽ báo lỗi khai báo lại hoặc xung đột tên.
  - Dùng `margin()` để đặt lề trong cho `Table` của Arc. Chỉ `Cell` (giá trị trả về của `add()` hoặc `defaults()`) có `pad()`. Gọi nhầm sẽ gây lỗi `Cannot find function pad in object Table`, làm gián đoạn `register()` và khiến toàn bộ menu biến mất.
  - Dùng khóa bundle cho mọi chuỗi cần dịch. Tên bản sao lưu mặc định có dạng `@bundleKey` để `saveArchive.displayName()` dịch theo ngôn ngữ hiện tại khi hiển thị.

## Cấu trúc tệp hiện tại

```text
scripts/
  main.js                    Điểm lắp ghép các mô-đun, đăng ký UI và kích hoạt đồng bộ khi khởi động hoặc thoát chiến dịch

  platform/                  Hạ tầng dùng chung, độc lập với nghiệp vụ và UI
    file.js                  Tiện ích đọc và ghi tệp
    http.js                  Tiện ích HTTP GET/POST, POST có phương án dự phòng Java URLConnection
    types.js                 Chuyển đổi chuỗi UTF-8 và byte[]
    version.js               Đọc thông tin phiên bản

  store/                     Đường dẫn và lưu trữ lâu dài
    paths.js                 Định nghĩa và tạo thư mục BetterSave / Mindustry
    jsonStore.js             Đọc và ghi tệp JSON trong betterSave/config
    localSyncState.js        Đánh dấu dữ liệu cục bộ đã thêm, xóa hoặc sửa
    options.js               Tùy chọn mod gồm giới hạn bản sao lưu và khoảng thời gian tự lưu

  archive/                   Xử lý bản lưu và bản sao lưu
    smsf.js                  Đọc và ghi định dạng nhị phân SMSF
    saveArchive.js           Tạo, đọc, áp dụng và xóa bản sao lưu SMSF, đặt tên hiển thị, dọn bản cũ và tự lưu
    settingsArchive.js       Đóng gói và khôi phục Core.settings liên quan đến chiến dịch
    map.js                   Phân tích tên tệp bản đồ

  player/
    profiles.js              Chuyển hồ sơ người chơi và thông báo UI qua onChange

  game/                      Cầu nối với trạng thái chạy của Mindustry
    control.js               Lưu và đóng bản đồ hiện tại, theo dõi lúc thoát và nạp lại bản lưu
    editor.js                Cầu nối với trình chỉnh sửa bản đồ

  cloud/                     Đồng bộ đám mây
    sync.js                  API công khai, điều phối tải lên, tải xuống, xóa và kiểm tra
    config.js                Đọc và ghi cấu hình đồng bộ
    snapshot.js              Thu thập dữ liệu đồng bộ cục bộ, lọc cấu hình nhạy cảm và thay thế tệp cục bộ
    gameVersion.js           Đọc phiên bản game hiện tại và so sánh với bản đám mây
    providers/
      index.js               Chọn nhà cung cấp
      github.js              API GitHub cho blob/tree/commit/updateRef và tải xuống
      gitee.js               API Gitee đọc tree/blob và ghi qua actions của commits

  ui/
    register.js              Điểm đăng ký UI và là nơi duy nhất khởi tạo hộp thoại
    cloudActions.js          Tải, hủy và tiến độ qua loadfrag, cùng thao tác tải lên, tải xuống, xóa và kiểm tra
    dialogs/
      main.js                Quản lý bản lưu, lưu nhanh và tải nhanh
      cloud.js               Cài đặt đồng bộ đám mây
      player.js              Quản lý hồ sơ người chơi
      about.js               Giới thiệu
      saveEdit.js            Chỉnh sửa bản đồ trong bản lưu
      options.js             Cài đặt mod gồm giới hạn bản sao lưu và tự lưu
    components/
      listView.js            Thành phần danh sách dùng chung
      input.js               Hộp thoại nhập liệu dùng chung
      icons.js               Đăng ký biểu tượng tùy chỉnh
      metrics.js             Tính kích thước theo màn hình
      table.js               Tiện ích dựng nút và bảng bằng Arc

  debug/                     Công cụ gỡ lỗi có công tắc chung
    index.js                 Điểm vào và công tắc gỡ lỗi (exports.enabled)
    iconViewer.js            Hiển thị toàn bộ biểu tượng dạng lưới
```

`scripts/core/cloud.js` đã bị xóa. Mọi lời gọi đồng bộ đám mây đều phải nạp trực tiếp mô-đun sau.

```js
const cloud = require('bettersave/cloud/sync');
```

## Thiết kế đồng bộ đám mây

Đồng bộ ghi đè toàn bộ dữ liệu thuộc phạm vi đồng bộ và chỉ truyền các tệp cần thiết.

- Tải lên dùng dữ liệu đồng bộ hiện có trên thiết bị để ghi đè dữ liệu trên đám mây.
- Tải xuống dùng dữ liệu đồng bộ hiện có trên đám mây để ghi đè dữ liệu trên thiết bị.
- Mod không tự hợp nhất dữ liệu, kể cả khi xung đột chỉ xảy ra ở một số tệp.
- Truyền tăng dần giúp giảm số Git blob phải tải lên hoặc tải xuống. Với tệp không đổi, mod dùng lại `blobSha` trên đám mây hoặc giữ tệp cục bộ.

### Luồng tải lên

1. Luồng chính lưu trạng thái game hiện tại và tạo bản sao lưu `.smsf` cục bộ `cloudsave`.
2. Luồng nền đọc `meta/sync.json` trên đám mây. Nếu bản đám mây mới hơn lần đồng bộ trước của thiết bị, luồng chính báo bản cục bộ đã cũ.
3. Sau khi người dùng xác nhận ghi đè, luồng nền quét `betterSave/config`, `betterSave/saves` và `betterSave/players`.
4. Bỏ qua các tệp riêng của thiết bị gồm `config/cloudsave.json`, `config/sync.json` và `config/editor.json`. Bỏ qua cả `config/options.json` nếu đã tắt `syncSettings`.
5. Xóa `../bettersave/config/cloudsave.json` còn sót lại từ các phiên bản cũ trong hồ sơ người chơi `.smsf`.
6. Tính SHA-256 của dữ liệu đã lọc và đọc danh mục tệp `files` trong `meta/sync.json` trên đám mây.
7. Nếu tệp ở cùng đường dẫn có mã băm không đổi và danh mục trên đám mây có `blobSha`, dùng lại blob đó. Chỉ tải lên các tệp có thay đổi.
8. Tạo `meta/sync.json` mới cho đám mây, ghi `hash`, `size` và `blobSha` của từng tệp đồng bộ.
9. Với GitHub, tạo tree và commit mới rồi dùng GraphQL `updateRef` để trỏ nhánh tới commit mới.
10. Với Gitee, tạo các action `create`, `update`, `delete` rồi gửi trong một lần gọi `POST /commits`.

### Luồng tải xuống

1. Luồng nền đọc tree của nhánh từ xa.
2. Đọc `meta/sync.json` trên đám mây và kiểm tra xem các tệp đồng bộ trên thiết bị có thay đổi sau lần đồng bộ gần nhất hay không.
3. Nếu thiết bị có thay đổi, luồng chính báo bản đám mây đã cũ.
4. Khi người dùng xác nhận ghi đè, luồng nền đọc danh mục trên đám mây và tính lại mã băm của các tệp thực tế trên thiết bị.
5. Nếu danh mục từ xa dùng định dạng mới, chỉ tải các blob mới hoặc có mã băm khác và giữ lại các tệp cục bộ có cùng mã băm.
6. Nếu thiếu danh mục hoặc danh mục dùng định dạng cũ `version: 1`, tải toàn bộ.
7. Luồng chính đóng bản đồ hiện tại.
8. Dùng dữ liệu đã tải xuống để thay thế các tệp cục bộ trong `config`, `saves` và `players`. Xóa các tệp đồng bộ cục bộ không có trong danh mục từ xa.
9. Giữ `config/cloudsave.json` cục bộ để thao tác tải xuống không ghi đè hoặc xóa token.
10. Ghi `meta/sync.json` từ xa vào `config/sync.json` cục bộ.
11. Nạp lại trạng thái bản lưu Mindustry.

### Xóa dữ liệu đám mây

- Xóa các đường dẫn BetterSave quản lý trên đám mây gồm `config/`, `saves/`, `players/` và `meta/sync.json`.
- Giữ các tệp khác trong kho, ví dụ `README.md`.

## Siêu dữ liệu đồng bộ

Hai tệp lưu trạng thái đồng bộ.

```text
Cục bộ    betterSave/config/sync.json
Từ xa     meta/sync.json
```

Ví dụ về các trường dữ liệu

```json
{
  "version": 2,
  "updatedAt": "2026-07-05T12:30:00.000Z",
  "localSyncedAt": "2026-07-05T12:30:05.000Z",
  "localDirtyAt": "",
  "deviceId": "device-id",
  "deviceName": "Mindustry",
  "fileCount": 8,
  "files": {
    "saves/example.smsf": {
      "hash": "sha256",
      "size": 123456,
      "blobSha": "git-blob-sha"
    }
  }
}
```

### Quy tắc kiểm tra trạng thái

- Trước khi tải lên, báo bản cục bộ đã cũ nếu `updatedAt` từ xa mới hơn `updatedAt` cục bộ.
- Trước khi tải xuống, báo bản đám mây đã cũ nếu `updatedAt` cục bộ mới hơn `updatedAt` từ xa, có tệp đồng bộ cục bộ bị sửa sau `localSyncedAt` hoặc `localDirtyAt` muộn hơn `localSyncedAt`.
- Khi khởi động, luồng nền đọc `meta/sync.json` từ xa. Chỉ hỏi có tải xuống hay không nếu đám mây có cập nhật (`remoteTime > localBaseTime`). Nếu hai bản đã đồng bộ hoặc chỉ thiết bị có cập nhật, không hiện hộp thoại.
- Khi thoát chiến dịch, kiểm tra đám mây trước rồi chỉ hỏi có tải lên hay không nếu thiết bị có cập nhật (kết quả khác `synced` và `localExpired`).
- `config/editor.json` theo dõi việc dọn tệp tạm của trình chỉnh sửa bản đồ. `editor.removeFiles()` có thể ghi lại tệp khi khởi động. Bỏ qua tệp này khi tải lên và khi xác định thời điểm cập nhật cục bộ.
- Danh mục `files` chỉ chứa các tệp thực sự đồng bộ trong `config/`, `saves/` và `players/`. Bản thân `meta/sync.json` nằm ngoài danh mục.
- Nếu danh mục `files` cũ hoặc bị thiếu, phải truyền toàn bộ dữ liệu. Sau khi tải lên thành công, mod ghi siêu dữ liệu mới `version: 2`.
- Tính mã băm hồ sơ người chơi `.smsf` từ dữ liệu gửi đi sau khi loại bỏ token. Khi xác định tệp cần ghi đè lúc tải xuống, dùng mã băm của tệp thực tế trên thiết bị để tránh giữ nhầm thay đổi cục bộ trong lần tải xuống cưỡng bức.
- `localDirtyAt` chỉ dùng trên thiết bị. Xóa hoặc sửa bản sao lưu, thêm, xóa hoặc sửa hồ sơ người chơi và dọn thư mục sao lưu khi đổi hồ sơ đều cập nhật trường này. Sau khi tải lên hoặc tải xuống thành công, mod xóa giá trị của trường.

Nút kiểm tra gọi `cloud.inspectSyncAsync`. Nếu kết nối được với API của nhà cung cấp hiện tại, UI báo kiểm tra thành công và hiển thị thời điểm bản lưu cục bộ và đám mây, hai thiết bị và kết luận. Nếu API báo lỗi, UI báo kiểm tra thất bại.

Kết luận kiểm tra có bốn trường hợp.

- **Bản cục bộ đã cũ.** `updatedAt` trên đám mây mới hơn `updatedAt` cục bộ.
- **Bản đám mây đã cũ.** `updatedAt` cục bộ mới hơn giá trị từ xa, có tệp đồng bộ cục bộ bị sửa sau `localSyncedAt` hoặc `localDirtyAt` muộn hơn `localSyncedAt`.
- **Cả hai bản đã thay đổi.** Đám mây mới hơn mốc đồng bộ cục bộ và thiết bị có thay đổi chưa tải lên.
- **Hai bản đã đồng bộ.** Không phát hiện cập nhật ở bên nào.

## Bản lưu cục bộ, cài đặt và gỡ lỗi

### Tên bản lưu hiển thị

`displayName(obj)` trong `archive/saveArchive.js` xử lý tên như sau.

- Nếu `obj.name` trống, dùng `saveMgr.untitled` (Chưa đặt tên).
- Nếu tên bắt đầu bằng `@`, coi đây là khóa bundle và gọi `Core.bundle.get(name.slice(1))` để dịch theo ngôn ngữ hiện tại.
- Với các tên khác, trả về nguyên văn.

Tệp bản sao lưu lưu tên mặc định dưới dạng khóa `@key` để ngôn ngữ hiển thị có thể thay đổi.

- Lưu nhanh dùng `@saveMgr.name.quickSave`.
- Bản sao lưu cục bộ khi đồng bộ đám mây dùng `@saveMgr.name.cloudSave`.
- Bản lưu tự động dùng `@saveMgr.name.autoSave`.

Danh sách quản lý bản lưu và các hộp thoại xác nhận đều dùng `displayName`.

### Lưu nhanh và tải nhanh

Các nút đầu menu cài đặt gọi `quickSave()` và `quickLoad()` trong `ui/dialogs/main.js`. Lưu nhanh tạo bản sao lưu trực tiếp, bỏ qua hộp thoại nhập tên.

### Số bản sao lưu tối đa

- `store/options.js` lưu tùy chọn trong `betterSave/config/options.json`.
- `maxSaves` mặc định là 20. Giá trị 0 bỏ giới hạn.
- Mọi luồng tạo bản sao lưu trong `betterSave/saves` đều phải gọi `save.pruneOldSaves()` để xóa các bản sao lưu cũ nhất theo thời gian.
  - Trong `saveArchive.writeToSavePath()` khi lưu nhanh, sao lưu thủ công, tự lưu hoặc sao lưu cục bộ trước lúc tải lên đám mây.
  - Sau khi tải từ đám mây xong (`cloud/sync.js`).
  - Sau khi đổi người chơi và khôi phục bản sao lưu (`player/profiles.js`).
- Theo mặc định, `config/options.json` được đồng bộ. Có thể tắt qua `options.syncSettings` trong cài đặt. Nếu danh mục từ xa thiếu `config/options.json`, giữ tệp trên thiết bị khi tải xuống để bảo toàn cài đặt. Xem `cloud/snapshot.js`.

### Tự động lưu

- `saveArchive.applyAutoSave()` đăng ký bộ lắng nghe `Events.run(Trigger.update, ...)`. Bộ lắng nghe dùng đồng hồ hệ thống (`new Date().getTime()`) để tính khoảng thời gian `autoSaveMinutes` phút.
- `autoSaveMinutes` mặc định là 0, tức tắt tự lưu.
- **Tránh dùng `Time.run` để hẹn giờ dài.** `Logic.reset()` gọi `Time.clear()` để xóa mọi tác vụ đã hẹn giờ. Bộ hẹn giờ đặt từ menu sẽ mất khi vào bản đồ.
- Chỉ đếm thời gian và lưu khi đang ở trong bản đồ và game không chạy ở chế độ máy khách nhiều người chơi. Ngoài bản đồ, dời thời điểm lưu tiếp theo.

### Kiểm tra phiên bản game

`cloud/gameVersion.js` đọc phiên bản game hiện tại qua `Packages.mindustry.core.Version` và so sánh chính xác với `gameVersion` trong `meta/sync.json` từ xa. Nếu thiếu phiên bản hoặc giá trị khác nhau, `ui/cloudActions.js` đưa cảnh báo vào nội dung xác nhận trước khi ghi đè.

### Mô-đun gỡ lỗi

`debug/` chứa các công cụ gỡ lỗi dùng chung một công tắc.

- Đặt `exports.enabled` trong `debug/index.js` thành `false` để tắt mọi mục gỡ lỗi. Giá trị mặc định là `true`. Cũng có thể bỏ lời gọi `debug.register()` trong `main.js`.
- `debug/iconViewer.js` hiển thị toàn bộ `Icon.icons` dạng lưới và in tên biểu tượng khi bấm.
- Các công cụ xuất hiện trong mục Gỡ lỗi của menu cài đặt.

### Cấu trúc giao diện

Các nút trong mục `@main.title` của `ui/register.js` xuất hiện theo thứ tự sau.

1. Lưu nhanh / Tải nhanh / Tải lên / Tải xuống (thao tác nhanh).
2. Quản lý bản lưu / Cài đặt lưu trữ đám mây / Hồ sơ người chơi / Cài đặt / Giới thiệu (mở hộp thoại).

Hộp thoại Cài đặt (`ui/dialogs/options.js`) có hai thanh trượt. Các tùy chọn được lưu và áp dụng cùng lúc khi đóng hộp thoại.

## Màn hình tải và nút Hủy

`Vars.ui.loadfrag` của Mindustry có hiệu ứng tải, lớp phủ và nút tích hợp. Dùng thành phần này để hiển thị trạng thái đồng bộ đám mây thay cho `BaseDialog` mới.

Các hàm hiển thị trạng thái tải dùng chung nằm trong `ui/cloudActions.js`.

```js
function showLoading(key) {
    Vars.ui.loadfrag.show(Core.bundle.get(key));
}

function hideLoading() {
    Vars.ui.loadfrag.hide();
}
```

- Mỗi lần gọi `Vars.ui.loadfrag.show(text)`, màn hình tải đặt lại trạng thái và ẩn nút tích hợp.
- Để hiện nút Hủy, gọi `showLoading(...)` trước rồi gọi `Vars.ui.loadfrag.setButton(...)`.
- `setButton` hiện nút `@cancel` tích hợp trong `loadfrag`, ở bên dưới nội dung đang tải.
- Tránh đặt một `BaseDialog` bán trong suốt lên màn hình tải. Cách này tạo hai lớp phủ và có thể che nút Hủy.
- Mindustry không có hàm `BaseDialog.setTitle(...)`. Lời gọi này từng gây lỗi `Cannot find function setTitle in object BaseDialog` và làm game dừng.
- Để đổi dòng tải sang trạng thái như «Đang hủy», gọi `hideLoading()` rồi gọi `showLoading(newKey)`. Khi tác vụ kết thúc, vẫn phải gọi `hideLoading()`.

Thao tác kiểm tra, tải lên và tải xuống đều dùng nút Hủy có sẵn của `loadfrag`.

`test()` trong `ui/cloudActions.js` gọi `loadfrag.show` rồi gọi `loadfrag.setButton`. Khi hủy kiểm tra, hàm ẩn màn hình tải và đánh dấu bỏ qua kết quả. Yêu cầu HTTP đã gửi vẫn tiếp tục chạy.

- Nút Hủy kết thúc việc chờ trên UI. Yêu cầu HTTP đang chạy không bị ngắt.
- Khi luồng nền xong, callback quay về luồng chính. `ui/cloudActions.js` dùng `testLoadingId` và `cancelled` để bỏ qua callback hết hiệu lực, tránh hiện lại thông báo kiểm tra thành công hoặc thất bại.
- Khi bấm Kiểm tra liên tiếp, `testLoadingId` loại kết quả của yêu cầu cũ để tránh ghi đè lên kết quả mới.

Tải lên và tải xuống dùng `cloud.createCancelToken()` để hủy. Phải kiểm tra token vì hai thao tác này thay đổi dữ liệu trên thiết bị hoặc đám mây.

- Khi tải lên, kiểm tra trước khi lưu `cloudsave` cục bộ, trước khi quét tệp, trước và sau mỗi lần thực sự tải lên hoặc chuẩn bị tệp, trước khi tạo tree/commit, trước GitHub `updateRef` và trước Gitee `POST /commits`.
- Khi tải xuống, kiểm tra trước khi đọc tree từ xa, trước và sau từng lần tải blob, trước khi đóng bản đồ và trước khi thay tệp cục bộ.
- Khi đã bắt đầu thay thế tệp cục bộ, xử lý việc hủy cẩn thận để tránh dừng giữa chừng và làm hỏng trạng thái cục bộ.
- Khi GitHub `updateRef` hoặc Gitee `POST /commits` đã thành công, đám mây đã chuyển toàn bộ sang commit mới. Từ đó, chỉ có thể coi tải lên đã thành công hoặc nhắc người dùng đồng bộ lại.

Nếu sau này bổ sung hiển thị tiến độ tải lên và tải xuống, có thể dùng lại danh sách truyền đã tính cho đồng bộ tăng dần.

- Tổng tiến độ tải lên chỉ tính số tệp dữ liệu cần truyền hoặc cần đưa vào commit lần này. Tệp dùng lại blob không được tính.
- Tổng tiến độ tải xuống bằng số blob từ xa cần tải. Với danh mục mới, đếm các đường dẫn thay đổi. Với chế độ tương thích cũ, đếm toàn bộ tệp.
- Nên bỏ `meta/sync.json` khỏi bộ đếm tệp `x/y` trên UI. Có thể hiện trạng thái «Đang commit» hoặc nội dung tương tự trong giai đoạn tree, commit, updateRef hoặc gửi commit Gitee.
- `Vars.ui.loadfrag.show(text)` đặt lại nút tích hợp. Nếu gọi lại `show(...)` để cập nhật tiến độ, gọi lại `setButton(...)` ngay để giữ nút Hủy.
- Luồng nền phải gửi callback tiến độ về luồng chính qua `Core.app.post`. Sau khi hủy, bỏ qua tiến độ hết hiệu lực để màn hình hủy không bị cập nhật ngược.

## Lưu ý về API Git

Mod hiện hỗ trợ GitHub và Gitee. `cloud/sync.js` gọi `providers.providerApi(conf)` trong `cloud/providers/index.js` để chọn nhà cung cấp. Mỗi nhà cung cấp phải triển khai cùng nhóm hàm.

```js
testRepository(conf)
readRemoteMeta(conf, cancelToken)
readBranchState(conf, cancelToken)
readBranchFiles(conf, paths, cancelToken, tree, progress)
replaceBranchTree(conf, localFiles, message, cancelToken, progress)
```

Các API GitHub được dùng

- `GET /repos/{owner}/{repo}`
- `GET /repos/{owner}/{repo}/git/ref/heads/{branch}`
- `GET /repos/{owner}/{repo}/git/commits/{sha}`
- `POST /repos/{owner}/{repo}/git/blobs`
- `POST /repos/{owner}/{repo}/git/trees`
- `POST /repos/{owner}/{repo}/git/commits`
- `POST https://api.github.com/graphql` để gọi `updateRef`
- `GET /repos/{owner}/{repo}/git/trees/{sha}?recursive=1`
- `GET /repos/{owner}/{repo}/git/blobs/{sha}`

Các API Gitee được dùng

- `GET /v5/repos/{owner}/{repo}`
- `GET /v5/repos/{owner}/{repo}/branches/{branch}`
- `GET /v5/repos/{owner}/{repo}/commits/{sha}`
- `GET /v5/repos/{owner}/{repo}/git/trees/{sha}?recursive=1`
- `GET /v5/repos/{owner}/{repo}/git/blobs/{sha}`
- `POST /v5/repos/{owner}/{repo}/commits` để gửi các `actions` của nhiều tệp cùng lúc

Gitee ghi qua một commit thay vì theo quy trình `createBlob/createTree/updateRef` của GitHub. `giteeGitApi.js` đọc tree từ xa, tạo các action `create`, `update` và `delete` cho các đường dẫn đồng bộ rồi gửi trong một commit để thực hiện đồng bộ ghi đè. Gitee không trả SHA riêng cho từng blob sau khi ghi. Mod tính `blobSha` cục bộ theo định dạng Git blob SHA, rồi ghi vào `meta/sync.json` để dùng lại ở lần đồng bộ sau.

Tiến độ tải lên Gitee là số tệp mới hoặc đã thay đổi mà mod chuẩn bị đưa vào commit. `POST /commits` gửi toàn bộ trong một yêu cầu nên giai đoạn commit không thể báo tiến độ từng tệp.

Tránh phụ thuộc vào `DELETE` hoặc `PATCH` trong luồng đồng bộ chính vì các phương thức này có tính tương thích kém với Mindustry/Arc/Rhino.

## Mô hình luồng

Các thao tác tốn thời gian phải tránh chặn luồng chính của Mindustry để cửa sổ game không bị treo.

- Luồng chính
  - Hiển thị UI và thông báo.
  - Lưu trạng thái game hiện tại.
  - Đóng bản đồ hiện tại.
  - Gọi `control.reloadSave()` sau khi thay dữ liệu cục bộ.
- Luồng nền
  - Gửi yêu cầu HTTP tới GitHub hoặc Gitee.
  - Đọc blob từ xa.
  - Tính mã băm của tệp đồng bộ cục bộ.
  - Tạo blob, tree và commit cần tải lên.
  - Quét tệp đồng bộ cục bộ.

`cloud/sync.js` dùng `Packages.arc.util.Threads.thread` để chạy tác vụ nền rồi gọi `Core.app.post` để thực thi callback UI trên luồng chính.

UI phải dùng API bất đồng bộ.

```js
cloud.uploadSavesAsync({ force: false }, onSuccess, onError, onConflict);
cloud.downloadSavesAsync({ force: false }, onSuccess, onError, onConflict);
cloud.clearCloudAsync(onSuccess, onError);
cloud.testAsync(conf, onSuccess, onError);
cloud.inspectSyncAsync(conf, onSuccess, onError);
cloud.checkRemoteUpdateAsync(onSuccess, onError);
```

Tránh gọi trực tiếp API đồng bộ cũ trong UI hoặc gửi yêu cầu mạng trong callback của `Vars.ui.loadAnd(...)`.

## Xử lý cấu hình nhạy cảm

Token lưu trữ đám mây do người dùng nhập được lưu trên thiết bị tại đường dẫn sau.

```text
<Vars.saveDirectory>/../betterSave/config/cloudsave.json
```

Tệp này chỉ được lưu trên thiết bị và tuyệt đối không được tải lên kho đám mây.

- `cloud/snapshot.js` bỏ qua `config/cloudsave.json` (chứa token), `config/sync.json` và `config/editor.json` khi tải lên, kiểm tra thời điểm cập nhật cục bộ và ghi tệp tải xuống.
- `config/options.json` được đồng bộ theo mặc định. Khi tắt `syncSettings`, tệp này chỉ còn trên thiết bị. Nếu danh mục từ xa thiếu tệp, bản cục bộ được giữ lại khi tải xuống.
- Trước khi tải hồ sơ người chơi `.smsf` lên, mod lọc bỏ `../bettersave/config/cloudsave.json` còn sót lại từ các phiên bản cũ.
- Khi tải xuống thay thế cấu hình cục bộ, mod giữ lại `config/cloudsave.json` của thiết bị.

Khi sửa hồ sơ người chơi hoặc logic tạo ảnh chụp dữ liệu cục bộ, phải tiếp tục bảo đảm token không lọt vào blob từ xa. GitHub Secret Scanning có thể trả lỗi `422 Secret detected in content` nếu phát hiện token trong dữ liệu tải lên.

## Lưu ý về tầng HTTP

`platform/http.js` hiện chỉ giữ lại GET và POST.

Thứ tự xử lý POST

1. Thử Arc HTTP trước.
2. Nếu Arc trả mã trạng thái `0` hoặc ném lỗi, dùng Java `URLConnection` để dự phòng.
3. Đường dự phòng gọi phương thức bằng reflection qua lớp cha công khai để tránh lỗi truy cập mô-đun Java khi Rhino đụng tới `sun.net.www.protocol.https.HttpsURLConnectionImpl`.

Tránh đổi lại sang `contentStream`. Trước đây các yêu cầu POST tới GitHub từng trả về `status 0`.

## Các tệp cũ đã xóa

Các tệp UI trùng lặp hoặc thuộc phiên bản cũ đã bị xóa.

```text
scripts/ui/main.js
scripts/ui/cloudSetting.js
scripts/ui/player.js
scripts/ui/about.js
```

Mô-đun tương thích sau cũng đã bị xóa.

```text
scripts/core/cloud.js
```

Sau đợt tái cấu trúc, các thư mục `core/`, `tools/` và `ui/tools/` cũ đã biến mất. Các mô-đun tương ứng đã chuyển sang `platform/`, `store/`, `archive/`, `player/`, `game/`, `cloud/providers/`, `ui/dialogs/` và `ui/components/`. Nếu tài liệu cũ còn nhắc đến các đường dẫn trước đây, hãy dùng cấu trúc hiện tại.

## Cách kiểm tra

Kiểm tra cú pháp bằng bash (khuyến nghị)

```bash
find scripts -name '*.js' | while read f; do node --check "$f" || echo "FAIL $f"; done
```

Lệnh tương đương trong PowerShell

```powershell
Get-ChildItem -Path scripts -Recurse -Filter *.js | ForEach-Object { node --check $_.FullName }
```

Rhino không tự phân giải `index` của thư mục. Mỗi lời gọi `require('bettersave/xxx')` phải trỏ tới tệp `.js` có thật. Viết rõ `.../index` nếu mô-đun là thư mục. Sau khi thêm hoặc đổi tên tệp, liệt kê mọi lời gọi `require` bằng lệnh sau và kiểm tra từng đường dẫn.

```bash
rg -o "require\('bettersave/[^']+'\)" scripts | sort -u
```

Các lệnh kiểm tra tham chiếu cũ sau đây phải không có đầu ra.

```bash
rg "bettersave/core/cloud" scripts
rg "cloud\.writeSave|cloud\.getSave|cloud\.removeSave|cloud\.test\(" scripts
```

### Kiểm tra thủ công trong game

1. Mở Mindustry và vào phần cài đặt lưu trữ đám mây của BetterSave.
2. Nhập token, owner, repo và branch của GitHub hoặc Gitee. Xác nhận đã chọn đúng nhà cung cấp.
3. Bấm Kiểm tra.
4. Bấm Tải lên và xác nhận cửa sổ không bị treo lâu.
5. Kiểm tra kho đám mây có `config/`, `saves/` và `players/`.
6. Xác nhận kho không có `config/cloudsave.json`.
7. Xác nhận `meta/sync.json` có `version: 2` và danh mục `files`.
8. Tải lên lần hai mà không sửa tệp. Mod phải dùng lại các blob không đổi thay vì tạo lại từng blob dữ liệu.
9. Chỉ sửa một bản sao lưu rồi tải lên. Mod chỉ nên tạo blob mới cho tệp thay đổi.
10. Thử tải xuống trong một môi trường cục bộ khác hoặc sau khi dọn thư mục đồng bộ cục bộ.
11. Tải xuống lần hai mà không sửa tệp. Mod không nên tải lại mọi blob.

### Kiểm tra thao tác hủy kiểm tra kết nối

1. Mở cài đặt lưu trữ đám mây và bấm Kiểm tra.
2. Màn hình tải vẫn phải hiện hiệu ứng `loadfrag` sẵn có của Mindustry.
3. Nút Hủy tích hợp phải xuất hiện bên dưới nội dung tải.
4. Bấm Hủy và xác nhận màn hình tải đóng.
5. Nếu kiểm tra nền trả kết quả sau đó, không được hiện thông báo kiểm tra thành công hoặc thất bại.

### Kiểm tra các tính năng mới

1. Thử bốn nút thao tác nhanh ở đầu menu. Lưu nhanh phải tạo ngay bản sao lưu tên «Lưu nhanh». Tải nhanh phải dùng bản sao lưu mới nhất để ghi đè bản lưu hiện tại.
2. Vào `Cài đặt -> Bản lưu -> Cài đặt`, giảm số bản sao lưu tối đa, lưu cài đặt rồi tạo một bản sao lưu. Xác nhận các bản cũ nhất đã bị xóa.
3. Vào `Cài đặt -> Bản lưu -> Cài đặt` và bật tự lưu, chẳng hạn sau 1 phút. Xác nhận mod tạo «Bản lưu tự động» đúng khoảng thời gian. Đưa thanh trượt về 0 để tắt.
4. Khi tải từ đám mây, bấm xác nhận trong hộp thoại cảnh báo. UI phải chuyển ngay sang «Đang tải bản lưu từ đám mây về» và không nằm lâu ở trạng thái kiểm tra.

## Đề xuất tái cấu trúc tiếp theo

Dự án đã chia tầng theo chiều `main.js → ui → cloud → archive/player/game → store → platform`. Tầng dưới không được nạp mô-đun của tầng trên. Có thể tiếp tục như sau.

1. Cho phép cấu hình tên thiết bị và các tùy chọn tương tự, qua `store/options.js` hoặc hộp thoại cài đặt.
2. Giải thích lỗi API GitHub và Gitee chi tiết hơn.
3. Nếu tiếp tục mở rộng UI, có thể thêm hàm tạo `create()` cho các hộp thoại để bỏ đối tượng dùng chung ở cấp mô-đun và `init()`.
4. Tự lưu hiện vẫn đóng gói trên luồng chính. Nếu bản lưu lớn gây giật, có thể chuyển bước đọc tệp và đóng gói sang luồng nền. Thao tác lưu của game vẫn phải chạy trên luồng chính.

Với các thay đổi về đồng bộ đám mây, thay thế bản lưu hoặc lọc token, hãy kiểm tra tải lên và tải xuống trong game sau mỗi bước. Tránh sửa hàng loạt mọi lời gọi `require` trong một lần.
