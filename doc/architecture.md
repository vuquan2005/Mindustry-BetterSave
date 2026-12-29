# Kiến trúc BetterSave

Tài liệu này dành cho người bảo trì và người tiếp quản dự án. Nội dung bao gồm phạm vi chức năng, trách nhiệm của từng mô-đun, luồng chạy, giao thức đồng bộ đám mây và các lưu ý khi bảo trì.

## Phạm vi dự án

BetterSave là mod dạng script chạy trong môi trường JavaScript/Rhino của Mindustry. Mod dùng API của Arc và Mindustry để thao tác với bản lưu, cài đặt, UI, HTTP và hệ thống tệp.

Các mục tiêu chính

- Tạo, khôi phục, chỉnh sửa và xóa bản sao lưu `.smsf` cục bộ ngay trong game. Hỗ trợ lưu nhanh và tải nhanh.
- Quản lý nhiều hồ sơ người chơi trên thiết bị và chuyển đổi giữa các hồ sơ.
- Dùng kho GitHub hoặc Gitee làm nơi lưu trữ đám mây.
- Đồng bộ theo cơ chế ghi đè. Tải lên dùng dữ liệu trên thiết bị ghi đè dữ liệu đám mây. Tải xuống làm theo chiều ngược lại.
- Dùng mã băm để truyền tăng dần, giảm việc tải lên và tải xuống lặp lại trên các thiết bị xử lý chậm như điện thoại.
- Cung cấp thao tác kiểm tra, tải lên, tải xuống, xóa dữ liệu đám mây, hủy và xem tiến độ qua UI.
- Cho phép giới hạn số bản sao lưu để tự dọn các bản cũ nhất và đặt thời gian tự lưu.
- Kiểm tra thời điểm của bản lưu cục bộ và đám mây, cùng phiên bản game, trước khi tải lên hoặc tải xuống.

Mod không tự hợp nhất dữ liệu hoặc xử lý xung đột theo từng tệp. Khi nhiều thiết bị cùng sửa dữ liệu, người dùng chọn tải lên để ghi đè đám mây hay tải xuống để ghi đè thiết bị dựa trên thông báo.

## Cấu trúc thư mục cấp cao nhất

```text
<Thư mục gốc của kho mã nguồn mod>/
  mod.json
  icon.png
  sprites/
  bundles/
    bundle.properties
    bundle_zh_CN.properties
  scripts/
    main.js
    platform/
    store/
    archive/
    player/
    game/
    cloud/
    ui/
    debug/
  README.md / AGENTS.md / doc/   (Tài liệu phát triển, không ảnh hưởng đến việc nạp mod)
```

`scripts/main.js` là điểm vào của script. Khi Mindustry nạp mod, `main.js` đăng ký UI và khởi tạo cấu hình sao lưu cũng như đồng bộ. Lúc khởi động và lúc thoát chiến dịch, mod căn cứ vào cấu hình để kiểm tra đám mây hoặc hỏi có tải lên hay không.

## Thư mục dữ liệu khi chạy

Các đường dẫn được định nghĩa tập trung trong `scripts/store/paths.js`.

```text
Vars.saveDirectory                         Thư mục bản lưu gốc của Mindustry
Vars.saveDirectory/../maps                 Thư mục bản đồ Mindustry
Vars.saveDirectory/../schematics           Thư mục sơ đồ Mindustry
Vars.saveDirectory/../betterSave           Thư mục gốc dữ liệu BetterSave
Vars.saveDirectory/../betterSave/config    Cấu hình BetterSave
Vars.saveDirectory/../betterSave/saves     Bản sao lưu .smsf trên thiết bị
Vars.saveDirectory/../betterSave/players   Hồ sơ người chơi
Vars.saveDirectory/../betterSave/tmp       Tệp tạm
```

Các tệp cấu hình quan trọng

```text
betterSave/config/cloudsave.json   Cấu hình đồng bộ chứa token, chỉ được lưu trên thiết bị
betterSave/config/sync.json        Siêu dữ liệu đồng bộ cục bộ
betterSave/config/editor.json      Trạng thái dọn tệp tạm của trình chỉnh sửa bản đồ
betterSave/config/player.json      Trạng thái hồ sơ người chơi
betterSave/config/options.json     Tùy chọn mod gồm giới hạn bản sao lưu và khoảng thời gian tự lưu
```

`cloudsave.json`, `sync.json` và `editor.json` không tham gia đồng bộ đám mây. Tuyệt đối không tải `cloudsave.json` lên kho đám mây vì tệp này chứa token.

## Luồng khởi động

Sau `ClientLoadEvent`, `main.js` đợi một lúc rồi khởi tạo.

1. Gọi `editor.removeFiles()` để dọn tệp tạm còn sót từ lần chỉnh sửa trước.
2. Gọi `ui.register()` để đăng ký UI trong menu cài đặt và gọi `debug.register()` để đăng ký mục gỡ lỗi.
3. Khởi tạo mô-đun sao lưu cục bộ bằng `save.init()`. Gọi `save.applyAutoSave()` để bật tự lưu theo tùy chọn.
4. Đăng ký xử lý sự kiện thoát chiến dịch.
   - Dọn tệp tạm của trình chỉnh sửa khi thoát chiến dịch.
   - Khởi tạo cấu hình đám mây.
   - Nếu lưu trữ đám mây đã bật và game không chạy ở chế độ máy khách nhiều người chơi, kiểm tra trạng thái đồng bộ trong luồng nền. Chỉ hỏi có tải lên hay không nếu thiết bị có cập nhật. Nếu hai bản đã đồng bộ hoặc chỉ đám mây có cập nhật, bỏ qua hộp thoại.
5. Bật `control.listen()` để theo dõi lúc thoát chiến dịch.
6. Khởi tạo cấu hình đám mây.
7. Nếu lưu trữ đám mây đã bật và game không chạy ở chế độ máy khách nhiều người chơi, kiểm tra trạng thái đồng bộ trong luồng nền. Chỉ hỏi có tải xuống hay không nếu đám mây có cập nhật. Nếu hai bản đã đồng bộ hoặc chỉ thiết bị có cập nhật, bỏ qua hộp thoại.

Chạy các tác vụ tốn thời gian trong luồng nền để tránh chặn luồng chính. Những tác vụ này gồm yêu cầu HTTP tới đám mây, đọc blob từ xa, quét tệp cục bộ và tính mã băm. Thao tác UI, đóng bản đồ và nạp lại sau khi thay dữ liệu cục bộ phải thực hiện trên luồng chính.

## Trách nhiệm của từng mô-đun

### `main.js`

Điểm vào của mod.

- In thông tin phiên bản.
- Đăng ký UI.
- Khởi tạo sao lưu và đồng bộ đám mây.
- Kiểm tra cập nhật đám mây khi khởi động.
- Xử lý câu hỏi tải lên sau khi thoát chiến dịch.
- Cung cấp màn hình tải, nút Hủy và tiến độ cho thao tác tải lên hoặc tải xuống khi khởi động hay thoát chiến dịch.

### `cloud/sync.js`

Điểm vào công khai và tầng điều phối đồng bộ đám mây.

API công khai

```js
cloud.uploadSavesAsync({ force, cancelToken, onProgress }, onSuccess, onError, onConflict);
cloud.downloadSavesAsync({ force, cancelToken, onProgress }, onSuccess, onError, onConflict);
cloud.clearCloudAsync(onSuccess, onError);
cloud.testAsync(conf, onSuccess, onError);
cloud.inspectSyncAsync(conf, onSuccess, onError);
cloud.checkRemoteUpdateAsync(onSuccess, onError);
cloud.createCancelToken();
cloud.isCancelled(e);
```

- Đọc cấu hình đồng bộ.
- Kiểm tra xung đột.
- Chạy tác vụ mạng và tệp trong luồng nền, chạy callback UI và thay thế tệp cục bộ trên luồng chính.
- Điều phối tải lên, tải xuống, xóa dữ liệu đám mây, kiểm tra kết nối và kiểm tra trạng thái.
- Tạo và truyền token hủy.
- Tính và chuyển tiếp tiến độ tải lên, tải xuống.

### `cloud/config.js`

Đọc và ghi cấu hình đồng bộ đám mây.

Các trường cấu hình

```js
{
  token: '',
  owner: '',
  repo: '',
  branch: 'main',
  enable: false,
  provider: 'github',
  lastSaveTime: ''
}
```

`provider` hiện hỗ trợ `github` và `gitee`. `cloud/sync.js` dùng trường này để chọn phần triển khai Git API tương ứng.

### `cloud/snapshot.js`

Tầng tạo ảnh chụp dữ liệu đồng bộ cục bộ.

- Quét các thư mục đồng bộ cục bộ `config/`, `saves/` và `players/`.
- Bỏ qua các tệp riêng của thiết bị `config/cloudsave.json`, `config/sync.json` và `config/editor.json` khi tải lên, kiểm tra thời điểm cập nhật cục bộ và ghi tệp tải xuống.
- Mặc định đồng bộ `config/options.json`. Khi tắt `syncSettings`, tệp chỉ còn trên thiết bị. Nếu đám mây không có `config/options.json`, giữ tệp cục bộ khi tải xuống để bảo toàn cài đặt.
- Lọc `../bettersave/config/cloudsave.json` còn sót từ các phiên bản cũ khỏi hồ sơ người chơi `.smsf` trước khi tải lên.
- Tính SHA-256 của tệp.
- Tạo danh mục tệp phiên bản 2 cho `meta/sync.json`.
- Đọc danh mục tệp thực tế trên thiết bị để xác định tệp nào cần tải trong chế độ tăng dần.
- Giữ `config/cloudsave.json` khi thay thế dữ liệu cục bộ bằng dữ liệu tải xuống.
- Dựa vào danh mục từ xa để xóa tệp đồng bộ cục bộ đã biến mất khỏi đám mây.

Nguồn dữ liệu để tính mã băm phụ thuộc vào chiều đồng bộ.

- Khi tải lên, tính từ dữ liệu sắp gửi. Với hồ sơ người chơi, loại bỏ token trước.
- Khi tải xuống, tính từ tệp thực tế trên thiết bị để tránh giữ nhầm tệp đã bị sửa cục bộ trong lần tải xuống cưỡng bức.

### `cloud/gameVersion.js`

Kiểm tra phiên bản game.

- Dùng `Packages.mindustry.core.Version.buildString()` để đọc phiên bản game hiện tại.
- Lấy phiên bản của bản lưu đám mây từ `meta/sync.json` từ xa.
- So sánh bằng phép so sánh bằng nghiêm ngặt. Nếu đám mây không ghi phiên bản, coi hai phiên bản không khớp.

`ui/cloudActions.js` dùng kết quả này để soạn nội dung xác nhận lần hai trước khi tải lên hoặc tải xuống.

### `cloud/providers/github.js`

Lớp bọc GitHub Git Data API.

Các API GitHub được dùng

```text
GET  /repos/{owner}/{repo}
GET  /repos/{owner}/{repo}/git/ref/heads/{branch}
GET  /repos/{owner}/{repo}/git/commits/{sha}
POST /repos/{owner}/{repo}/git/blobs
POST /repos/{owner}/{repo}/git/trees
POST /repos/{owner}/{repo}/git/commits
POST https://api.github.com/graphql      updateRef
GET  /repos/{owner}/{repo}/git/trees/{sha}?recursive=1
GET  /repos/{owner}/{repo}/git/blobs/{sha}
```

- Lấy HEAD, commit và tree của nhánh.
- Tạo blob, tree và commit.
- Dùng GraphQL `updateRef` để chuyển nhánh sang commit mới.
- Đọc `meta/sync.json` từ xa.
- Đọc tree từ xa và tải blob theo đường dẫn.
- Khi tải lên, dùng lại `blobSha` sẵn có để tránh gọi `createBlob` cho tệp không đổi.
- Khi tải xuống, chỉ đọc blob cần thiết và bỏ qua `meta/sync.json`.
- Xử lý tree Git rỗng `4b825dc642cb6eb9a060e54bf8d69288fbee4904`.

Tránh phụ thuộc vào `DELETE` hoặc `PATCH` trong phần đồng bộ chính vì những phương thức này có tính tương thích kém với Mindustry/Arc/Rhino.

### `cloud/providers/gitee.js`

Lớp bọc API Gitee.

Các API Gitee được dùng

```text
GET  /v5/repos/{owner}/{repo}
GET  /v5/repos/{owner}/{repo}/branches/{branch}
GET  /v5/repos/{owner}/{repo}/commits/{sha}
GET  /v5/repos/{owner}/{repo}/git/trees/{sha}?recursive=1
GET  /v5/repos/{owner}/{repo}/git/blobs/{sha}
POST /v5/repos/{owner}/{repo}/commits
```

- Kiểm tra có truy cập được kho và nhánh hay không.
- Đọc tree, blob và `meta/sync.json` từ xa.
- Khi tải xuống, đọc các blob cần thiết theo đường dẫn và bỏ qua `meta/sync.json`.
- Khi tải lên, đọc tree từ xa và tạo các action `create`, `update` và `delete` cho đường dẫn đồng bộ.
- Gửi thay đổi của nhiều tệp trong một lần gọi `POST /commits` để thực hiện đồng bộ ghi đè.
- Tính `blobSha` cho dữ liệu cục bộ sắp tải lên theo quy tắc Git blob SHA. Ghi giá trị vào `meta/sync.json` để dùng lại khi đồng bộ tăng dần.
- Khi xóa dữ liệu đám mây, chỉ xóa `config/`, `saves/`, `players/` và `meta/sync.json`. Giữ các tệp khác trong kho.

Gitee gửi dữ liệu bằng một yêu cầu POST thay cho quy trình `createBlob/createTree/updateRef` của GitHub. Tiến độ tải lên đếm số tệp mới hoặc đã thay đổi được chuẩn bị đưa vào commit. Khi gửi commit, không thể báo tiến độ truyền từng tệp.

### `store/paths.js`

Định nghĩa đường dẫn và tạo thư mục.

- Định nghĩa các thư mục liên quan đến BetterSave và Mindustry.
- Khởi tạo thư mục và kiểm tra đã khởi tạo hay chưa bằng `init()` và `isInited()`.

### `store/jsonStore.js`

Đọc và ghi cấu hình JSON trong `betterSave/config/*.json`.

### `store/localSyncState.js`

Đánh dấu trạng thái đồng bộ cục bộ đã thay đổi.

- `markLocalChanged()` ghi thời điểm thêm, xóa hoặc sửa dữ liệu đồng bộ cục bộ để phát hiện xung đột do thao tác xóa. Mô-đun thuộc tầng thấp nên `archive/`, `player/` và `cloud/` đều có thể dùng.

### `store/options.js`

Đọc và ghi tùy chọn mod.

Các trường

```js
{
  maxSaves: 20,          // 0 nghĩa là không giới hạn
  autoSaveMinutes: 0     // 0 nghĩa là tắt tự lưu
}
```

Tệp lưu tùy chọn là `betterSave/config/options.json`. `saveArchive` đọc các giá trị tại đây khi dọn bản sao lưu và tự lưu.

### `archive/saveArchive.js`

Tầng xử lý bản sao lưu `.smsf`.

- Sao lưu trạng thái game hiện tại.
- Đọc, ghi, áp dụng và xóa bản sao lưu `.smsf`.
- Khi khôi phục, đóng bản đồ hiện tại, dọn thư mục bản lưu gốc và sơ đồ, ghi các tệp trong bản sao lưu, khôi phục thiết lập chiến dịch rồi nạp lại trạng thái Mindustry.
- `displayName(obj)` phân giải tên hiển thị. Tên trống dùng tên mặc định «Chưa đặt tên». `@bundleKey` được dịch theo ngôn ngữ hiện tại.
- `pruneOldSaves()` xóa các bản sao lưu cũ nhất theo giới hạn.
- `applyAutoSave()` dùng `Time.run` để lên lịch tự lưu định kỳ trên luồng chính theo tùy chọn.

Nội dung bản sao lưu

- Tệp bản lưu game trong `Vars.saveDirectory`.
- Tệp sơ đồ từ `schematics/`, lưu trong bản sao lưu dưới đường dẫn `../schematics/...`.
- Khối đặc biệt `$setting` chứa thiết lập chiến dịch.

### `archive/smsf.js`

Đọc và ghi định dạng nhị phân SMSF.

Cấu trúc định dạng

```text
magic: SMSF
version: 100
name
time: year/month/day/hour/minute/second
fileNum
files:
  name
  length
  data
```

`readMeta()` chỉ đọc siêu dữ liệu. `read()` đọc toàn bộ nội dung bản sao lưu.

### `archive/settingsArchive.js`

Đóng gói và khôi phục các thiết lập chiến dịch trong `Core.settings`.

- Lọc các khóa liên quan đến tiến độ chiến dịch, cây công nghệ, thông tin khu vực và cấu hình phóng.
- Tuần tự hóa các kiểu boolean, int, long, float, string và binary.
- Khi khôi phục bản sao lưu, xóa các khóa liên quan rồi ghi lại thiết lập từ bản sao lưu.

### `player/profiles.js`

Quản lý hồ sơ người chơi.

- Lưu trạng thái của người chơi hiện tại.
- Thêm, đổi tên, chuyển và xóa hồ sơ người chơi.
- Khi chuyển người chơi, thực hiện các bước sau.
  - Đóng gói trạng thái game hiện tại thành `.smsf` và lưu trong `betterSave/players`.
  - Đưa các bản sao lưu trong `betterSave/saves` vào gói hồ sơ.
  - Dọn hết `betterSave/saves` hiện tại.
  - Áp dụng hồ sơ đích hoặc đặt về trạng thái trống.
  - Cập nhật `player.json` và hồ sơ đang dùng trên UI.

### `game/control.js`

Tiện ích điều khiển trạng thái chạy của Mindustry.

- Kiểm tra người chơi có đang ở trong bản đồ hay không.
- Kiểm tra game có đang chạy ở chế độ máy khách nhiều người chơi hay không.
- Lưu bản đồ hiện tại.
- Đóng bản đồ hiện tại.
- Theo dõi lúc thoát chiến dịch.
- Nạp lại bản lưu, sơ đồ, cây công nghệ, thông tin khu vực trên hành tinh và UI nghiên cứu.

### `game/editor.js`

Cầu nối với trình chỉnh sửa bản đồ.

- Ghi bản đồ từ bản lưu hiện tại hoặc bản sao lưu ra tệp tạm.
- Mở bản đồ trong trình chỉnh sửa của Mindustry.
- Thu lại dữ liệu bản đồ sau khi chỉnh sửa.
- Ghi danh sách tệp tạm cần dọn vào `config/editor.json`.
- Dọn tệp còn sót khi khởi động hoặc trước khi chỉnh sửa.

`config/editor.json` chỉ dùng để theo dõi dọn tệp tạm. Bỏ qua tệp này khi đồng bộ đám mây và phát hiện cập nhật cục bộ.

### `archive/map.js`

Phân tích tên tệp bản đồ.

- Phân tích tên tệp bản lưu Mindustry thành thông tin hiển thị trên UI.
- Hỗ trợ tên tệp của khu vực chiến dịch, bản đồ tùy chỉnh và bản sao lưu (`backup`).
- Dùng `setting.read()` để đọc tên hiển thị của bản đồ tùy chỉnh.

### `platform/file.js`

Tiện ích đọc và ghi tệp.

- Đọc mảng byte (`byte[]`).
- Ghi mảng byte (`byte[]`).
- Tạo thư mục.
- Xóa tệp.
- Xóa các tệp trong một thư mục.
- Kiểm tra đường dẫn có tồn tại và có phải thư mục hay không.

### `platform/http.js`

Tiện ích HTTP GET/POST.

- Bọc các thao tác GET và POST của Arc HTTP.
- Thử Arc HTTP trước khi gửi POST.
- Dùng Java `URLConnection` để dự phòng nếu Arc POST trả mã trạng thái `0` hoặc ném lỗi.
- Phương án dự phòng dùng reflection gọi qua lớp cha công khai, tránh lỗi truy cập mô-đun khi Rhino chạm tới lớp triển khai HTTPS nội bộ của JDK.

Tránh đổi lại sang `contentStream`. Trước đây các yêu cầu POST tới GitHub từng trả về `status 0`.

### `platform/types.js`

Chuyển đổi chuỗi UTF-8 và mảng byte Java (`byte[]`).

### `platform/version.js`

Đọc thông tin phiên bản mod.

### `ui/register.js`

Điểm đăng ký UI và nơi duy nhất khởi tạo hộp thoại.

- Thêm mục Bản lưu vào menu cài đặt Mindustry.
- Đăng ký các nút theo thứ tự Lưu nhanh / Tải nhanh / Tải lên / Tải xuống / Quản lý bản lưu / Cài đặt lưu trữ đám mây / Hồ sơ người chơi / Cài đặt / Giới thiệu.
- Khởi tạo các hộp thoại và hiện hồ sơ đang dùng khi mở UI hành tinh.

### `ui/dialogs/main.js`

Hộp thoại quản lý bản lưu.

- Hiển thị mục bản lưu hiện tại.
- Sao lưu bản lưu hiện tại.
- Khôi phục bản sao lưu.
- Chỉnh sửa bản đồ trong bản lưu hiện tại hoặc bản sao lưu.
- Xóa bản sao lưu.
- Hiện nút tải lên và tải xuống khi bật lưu trữ đám mây.

### `ui/dialogs/cloud.js`

Hộp thoại cài đặt lưu trữ đám mây.

- Sửa token, owner, repo và branch.
- Bật hoặc tắt lưu trữ đám mây.
- Lưu cấu hình.
- Kiểm tra kết nối GitHub hoặc Gitee theo nhà cung cấp đang chọn và hiển thị trạng thái đồng bộ.
- Tải lên, tải xuống và xóa dữ liệu đám mây.
- Dùng nút Hủy có sẵn của `loadfrag` khi kiểm tra, tải lên hoặc tải xuống.
- Hiện tiến độ truyền trên màn hình tải lên hoặc tải xuống, ví dụ `Đang tải bản lưu lên đám mây 1/3`.

### `ui/dialogs/player.js`

Hộp thoại quản lý hồ sơ người chơi.

- Thêm hồ sơ.
- Đổi tên hồ sơ đang dùng hoặc hồ sơ khác.
- Đổi hồ sơ.
- Xóa hồ sơ không dùng hiện tại.

### `ui/dialogs/about.js`

Hộp thoại Giới thiệu, hiển thị biểu tượng, tên, phiên bản và mô tả.

### `ui/dialogs/options.js`

Hộp thoại cài đặt mod.

- Thanh trượt số bản lưu tối đa có phạm vi 0–100. Giá trị 0 bỏ giới hạn.
- Thanh trượt thời gian tự lưu có phạm vi 0–90 phút. Giá trị 0 tắt tự lưu.
- Khi đóng hộp thoại, ghi tùy chọn và áp dụng ngay bằng `options.write(...)`, `save.pruneOldSaves()` và `save.applyAutoSave()`.

### `ui/cloudActions.js`

Tầng xử lý thao tác đồng bộ đám mây trên UI.

- Dùng chung cách hiển thị màn hình tải, nút Hủy và tiến độ qua `loadfrag`.
- Cung cấp các thao tác `upload`, `download`, `clearCloud` và `test`.
- Cung cấp `uploadButton` và `downloadButton` cho giao diện quản lý bản lưu và cài đặt đám mây dùng chung.
- Cung cấp `checkConfigured` để kiểm tra cấu hình đám mây đã lưu có dùng được cho tải lên hoặc tải xuống hay không.

Hai hộp thoại lấy nút tải lên và tải xuống từ mô-đun dùng chung này, giúp hộp thoại quản lý bản lưu không còn phụ thuộc vào hộp thoại cài đặt đám mây.

### `ui/components/*`

Các thành phần UI dùng chung

```text
listView.js   Hộp thoại danh sách có biểu tượng và nút thao tác
input.js      Hộp thoại nhập văn bản
icons.js      Nạp biểu tượng tùy chỉnh
table.js      Tiện ích dựng nút và bảng bằng Arc
metrics.js    Tính kích thước theo màn hình
```

### `debug/*`

Công cụ gỡ lỗi có công tắc chung.

- `debug/index.js` cung cấp công tắc `exports.enabled`. `register()` thêm mục Gỡ lỗi vào menu cài đặt.
- `debug/iconViewer.js` hiển thị toàn bộ `Icon.icons` dạng lưới và in tên biểu tượng khi bấm.

## Bản lưu cục bộ, thao tác nhanh và cài đặt

### Tên bản lưu hiển thị

`displayName(obj)` trong `archive/saveArchive.js` phân giải tên hiển thị theo các quy tắc sau.

- Tên trống dùng `saveMgr.untitled` (Chưa đặt tên).
- Tên bắt đầu bằng `@` là khóa bundle và được dịch theo ngôn ngữ hiện tại.
- Các tên khác được trả về nguyên văn.

Tên mặc định được lưu dưới dạng `@bundleKey` để khi hiển thị có thể đổi theo ngôn ngữ game.

- Lưu nhanh dùng `@saveMgr.name.quickSave`.
- Bản sao lưu cục bộ cho đồng bộ đám mây dùng `@saveMgr.name.cloudSave`.
- Bản lưu tự động dùng `@saveMgr.name.autoSave`.

Danh sách quản lý bản lưu và các hộp thoại xác nhận đều gọi hàm này.

### Số bản sao lưu tối đa

`options.maxSaves` mặc định là 20. Giá trị 0 bỏ giới hạn. `save.pruneOldSaves()` xóa các bản sao lưu cũ nhất khi vượt giới hạn. Gọi hàm trên mọi luồng tạo bản sao lưu trong `saves`.

- Trong `writeToSavePath()` khi lưu nhanh, sao lưu thủ công, tự lưu hoặc tạo bản sao lưu cục bộ trước khi tải lên đám mây.
- Sau khi tải từ đám mây xong (`cloud/sync.js`).
- Sau khi đổi người chơi và khôi phục bản sao lưu (`player/profiles.js`).

`config/options.json` được đồng bộ theo mặc định và có thể tắt trong cài đặt. Nếu danh mục từ xa thiếu tệp, giữ tệp cục bộ khi tải xuống để bảo toàn cài đặt.

### Tự động lưu

`save.applyAutoSave()` đăng ký `Events.run(Trigger.update, ...)` và dùng đồng hồ hệ thống để tính khoảng thời gian `options.autoSaveMinutes` phút. Giá trị mặc định là 0, tức tắt tự lưu. Khi ở ngoài bản đồ, dời thời điểm lưu tiếp theo. Tránh dùng `Time.run` vì `Logic.reset()` gọi `Time.clear()` và xóa tất cả tác vụ đã hẹn giờ.

## Cơ chế đồng bộ đám mây

Đồng bộ đám mây hoạt động theo cơ chế ghi đè.

### Tải lên

- Kết quả trên đám mây phản ánh dữ liệu đồng bộ hiện có trên thiết bị.
- Xóa các tệp thuộc phạm vi đồng bộ trên đám mây nếu chúng không có trong dữ liệu đồng bộ cục bộ.
- Dùng lại Git blob từ xa cho các tệp không đổi để giảm số yêu cầu tải lên.

### Tải xuống

- Kết quả trên thiết bị phản ánh dữ liệu đồng bộ hiện có trên đám mây.
- Xóa tệp đồng bộ trên thiết bị nếu tệp không có trong danh mục từ xa.
- Giữ các tệp không đổi trên thiết bị để tránh tải lại.
- Luôn giữ `config/cloudsave.json` cục bộ.

Mod không tự hợp nhất. Mod dùng thời điểm cập nhật và dấu hiệu thay đổi cục bộ để báo xung đột cho người dùng.

## Siêu dữ liệu đồng bộ đám mây

Hai tệp lưu trạng thái đồng bộ.

```text
Cục bộ    betterSave/config/sync.json
Từ xa     meta/sync.json
```

`version` là phiên bản định dạng siêu dữ liệu đồng bộ và độc lập với phiên bản mod. Định dạng hiện tại là `version: 2`.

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

Ý nghĩa các trường

- `version` ghi phiên bản định dạng siêu dữ liệu đồng bộ.
- `updatedAt` ghi thời điểm cập nhật dữ liệu đồng bộ trên đám mây để xác định bản từ xa có mới hơn mốc đồng bộ trên thiết bị hay không.
- `localSyncedAt` ghi thời điểm thiết bị lưu trạng thái đồng bộ để xác định tệp cục bộ có bị sửa sau lần đồng bộ gần nhất hay không.
- `localDirtyAt` đánh dấu thay đổi chỉ trên thiết bị như xóa, đổi tên hoặc dọn thư mục mà việc quét thời điểm sửa tệp (mtime) không phát hiện được. Sau khi tải lên hoặc tải xuống thành công, mod xóa giá trị này.
- `deviceId` là ID thiết bị cục bộ.
- `deviceName` là tên thiết bị, hiện mặc định là `Mindustry`.
- `fileCount` là số tệp dữ liệu đồng bộ, không tính `meta/sync.json`.
- `files` là danh mục các tệp thực sự đồng bộ trong `config/`, `saves/` và `players/`.
- `hash` là SHA-256 của tệp.
- `size` là kích thước tệp.
- `blobSha` là SHA của Git blob, dùng lại khi tải lên tệp không đổi.

Quy tắc tương thích

- Nếu từ xa thiếu `meta/sync.json`, coi đám mây chưa có dữ liệu.
- Nếu từ xa dùng định dạng cũ `version: 1` hoặc thiếu `files`, khi tải xuống phải tải toàn bộ. Sau khi tải lên thành công, ghi siêu dữ liệu mới `version: 2`.
- Khi xóa dữ liệu đám mây, mod xóa `meta/sync.json` và các đường dẫn dữ liệu đồng bộ. Lần tải lên tiếp theo phải gửi toàn bộ dữ liệu đồng bộ vì không còn danh mục để dùng lại.
- Bỏ `meta/sync.json` khỏi danh mục `files` để tránh việc siêu dữ liệu tự mô tả làm mã băm thay đổi.

## Phát hiện xung đột

### Trước khi tải lên

- Nếu `updatedAt` từ xa mới hơn `updatedAt` cục bộ, báo bản trên thiết bị đã cũ.
- Sau khi người dùng xác nhận, có thể tải lên cưỡng bức để ghi đè dữ liệu đám mây bằng dữ liệu cục bộ.

### Trước khi tải xuống

- Nếu `updatedAt` cục bộ mới hơn `updatedAt` từ xa, báo bản trên đám mây đã cũ.
- Cũng báo bản trên đám mây đã cũ nếu có tệp đồng bộ bị sửa sau `localSyncedAt` hoặc `localDirtyAt` muộn hơn `localSyncedAt`.
- Sau khi người dùng xác nhận, có thể tải xuống cưỡng bức để ghi đè dữ liệu cục bộ bằng dữ liệu đám mây.

### Khi khởi động

- Luồng nền đọc `meta/sync.json` từ xa. Chỉ hỏi có tải xuống hay không nếu đám mây có cập nhật (`remoteTime > localBaseTime`).
- Nếu hai bản đã đồng bộ hoặc chỉ bản cục bộ có cập nhật, bỏ qua hộp thoại.

### Khi thoát chiến dịch

- Kiểm tra đám mây trước. Chỉ hỏi có tải lên hay không nếu thiết bị có cập nhật (kết quả khác `synced` và `localExpired`).
- Nếu hai bản đã đồng bộ hoặc chỉ đám mây có cập nhật, bỏ qua hộp thoại.

### Kết luận của nút Kiểm tra

- `localExpired` nghĩa là bản đám mây mới hơn mốc đồng bộ trên thiết bị.
- `remoteExpired` nghĩa là bản cục bộ mới hơn bản đám mây hoặc có thay đổi chưa tải lên.
- `bothChanged` nghĩa là đám mây mới hơn mốc đồng bộ trên thiết bị và thiết bị có thay đổi chưa tải lên.
- `synced` nghĩa là không phát hiện cập nhật ở bên nào.

## Luồng tải lên

1. UI hỏi xác nhận tải lên.
2. Luồng chính hiển thị `loadfrag` và tạo token hủy.
3. Luồng nền kiểm tra xung đột.
4. Nếu đám mây có cập nhật, quay về luồng chính để báo bản trên thiết bị đã cũ.
5. Khi người dùng xác nhận, luồng chính gọi `save.make('cloudsave').writeToSavePath()` để lưu trạng thái hiện tại.
6. Luồng nền quét thư mục đồng bộ cục bộ.
7. Lọc dữ liệu trước khi tải lên.
   - Bỏ qua `config/cloudsave.json`.
   - Bỏ qua `config/sync.json`.
   - Bỏ qua `config/editor.json`.
   - Bỏ qua `config/options.json` nếu đã tắt `syncSettings`.
   - Loại bỏ cấu hình token còn sót từ các phiên bản cũ trong hồ sơ người chơi `.smsf`.
8. Tính SHA-256 của dữ liệu đã lọc.
9. Đọc `meta/sync.json` từ xa.
10. Dùng lại blob nếu mã băm của tệp cùng đường dẫn trùng khớp và từ xa có `blobSha`.
11. Với GitHub, chỉ gọi `createBlob` cho tệp mới hoặc đã thay đổi. Với Gitee, chỉ đưa các tệp mới hoặc đã thay đổi vào danh sách action của commit.
12. GitHub báo tiến độ khi tạo xong mỗi blob dữ liệu thực. Gitee chuẩn bị xong các action của commit rồi báo tiến độ theo từng tệp dữ liệu đã thay đổi.
13. Tạo `meta/sync.json` mới.
14. Với GitHub, tạo tree đầy đủ và commit rồi dùng GraphQL `updateRef` để chuyển nhánh sang commit mới.
15. Với Gitee, gửi các action create/update/delete trong một lần gọi `POST /commits`.
16. Ghi `config/sync.json` cục bộ.
17. Cập nhật `lastSaveTime` trong cấu hình đám mây.
18. Quay về luồng chính để báo tải lên thành công.

Quy tắc tính tiến độ tải lên

- Tổng số chỉ tính tệp dữ liệu đồng bộ cần truyền hoặc đưa thay đổi vào commit lần này.
- Bỏ qua các tệp dùng lại blob.
- Bỏ `meta/sync.json` khỏi tiến độ hiển thị.
- Nếu tổng bằng 0, chỉ hiện trạng thái tải lên và bỏ bộ đếm `0/0`. Các bước tree, commit, updateRef hoặc gửi commit Gitee vẫn có thể chạy.

## Luồng tải xuống

1. UI hỏi xác nhận tải xuống.
2. Luồng chính hiển thị `loadfrag` và tạo token hủy.
3. Luồng nền đọc siêu dữ liệu từ xa và kiểm tra trạng thái cục bộ.
4. Nếu thiết bị có cập nhật, quay về luồng chính để báo bản trên đám mây đã cũ.
5. Khi người dùng xác nhận, luồng nền đọc tree và `meta/sync.json` từ xa.
6. Tính lại danh mục của các tệp thực tế thuộc phạm vi đồng bộ trên thiết bị.
7. Nếu danh mục từ xa dùng định dạng mới:
   - Chỉ tải tệp mới trên đám mây hoặc tệp có mã băm khác.
   - Giữ các tệp cục bộ có cùng mã băm.
8. Nếu danh mục từ xa cũ hoặc thiếu, tải toàn bộ.
9. Báo tiến độ sau mỗi lần tải thành công một blob dữ liệu thực.
10. Luồng chính đóng bản đồ hiện tại.
11. Luồng chính thay thế tệp cục bộ bằng tệp đã tải xuống.
12. Luồng chính xóa các tệp đồng bộ cục bộ không có trong danh mục từ xa.
13. Giữ `config/cloudsave.json` cục bộ.
14. Ghi `config/sync.json` cục bộ.
15. Gọi `control.reloadSave()` để nạp lại trạng thái game.
16. Quay về luồng chính để báo tải xuống thành công.

Quy tắc tính tiến độ tải xuống

- Với danh mục mới, tổng là số đường dẫn có thay đổi.
- Với chế độ tương thích cũ, tổng là số tệp dữ liệu đồng bộ trong tree từ xa.
- Xử lý riêng `meta/sync.json` và bỏ tệp khỏi bộ đếm tiến độ.
- Nếu không có tệp cần tải, bỏ bộ đếm `0/0`. Chỉ thực hiện xóa tệp cục bộ, ghi siêu dữ liệu và nạp lại.

## Luồng xóa dữ liệu đám mây

Mod xóa các đường dẫn thuộc phạm vi quản lý của BetterSave trên đám mây gồm `config/`, `saves/`, `players/` và `meta/sync.json`. Các tệp khác trong kho được giữ lại.

- Cấu hình cục bộ vẫn được giữ sau khi xóa dữ liệu đám mây.
- `meta/sync.json` không còn trên đám mây sau khi xóa.
- Lần tải lên tiếp theo sẽ gửi toàn bộ dữ liệu vì không còn danh mục để dùng lại.

## Cơ chế hủy

Kiểm tra, tải lên và tải xuống đều dùng `Vars.ui.loadfrag` có sẵn của Mindustry.

### Quy tắc chung

- Phải gọi `Vars.ui.loadfrag.show(text)` trước rồi gọi `Vars.ui.loadfrag.setButton(...)`.
- `show(text)` đặt lại màn hình tải và ẩn nút tích hợp.
- Nếu gọi lại `show(text)` để cập nhật tiến độ, phải gọi lại `setButton(...)` ngay sau đó.
- Tránh đặt thêm `BaseDialog` lên màn hình tải.

### Hủy kiểm tra

- Chỉ kết thúc việc chờ trên UI. Yêu cầu HTTP đã gửi vẫn tiếp tục chạy.
- `ui/cloudActions.js` dùng `testLoadingId` và `cancelled` để bỏ qua callback hết hiệu lực.

### Hủy tải lên hoặc tải xuống

- Dùng `cloud.createCancelToken()`.
- Khi người dùng bấm Hủy, UI đặt trạng thái đã hủy trên token và hiện «Đang hủy đồng bộ».
- Luồng nền gọi `throwIfCancelled()` ở các thời điểm có thể dừng an toàn.
- Kiểm tra xem đã hủy hay chưa vào các thời điểm sau.
  - Trước và sau khi lưu `cloudsave` cục bộ.
  - Trước và sau khi quét tệp cục bộ.
  - Trước và sau khi tạo từng blob.
  - Trước khi tạo tree/commit.
  - Trước GitHub `updateRef`.
  - Trước Gitee `POST /commits`.
  - Trước khi đọc tree từ xa.
  - Trước và sau khi tải từng blob.
  - Trước khi đóng bản đồ.
  - Trước khi thay thế tệp cục bộ.
- Khi GitHub `updateRef` hoặc Gitee `POST /commits` thành công, đám mây đã chuyển sang commit mới. Nếu hủy sau đó, thao tác tải lên vẫn được coi là thành công.

## Cách báo tiến độ

Tải lên và tải xuống báo tiến độ qua callback `options.onProgress`.

`cloud/sync.js` đảm nhiệm các việc sau.

- Tính tổng số tệp cần truyền.
- Gửi tiến độ từ luồng nền về luồng chính bằng `Core.app.post`.
- Bỏ qua tiến độ hết hiệu lực sau khi hủy.

`cloud/providers/github.js` cập nhật bộ đếm như sau.

- Khi tải lên, tăng sau khi `createBlob` thành công cho blob thực sự cần tạo.
- Khi tải xuống, tăng sau khi tải xong từng blob.

`cloud/providers/gitee.js` cập nhật bộ đếm như sau.

- Khi tải lên, sau khi chuẩn bị các action cho commit, tăng theo từng tệp dữ liệu mới hoặc đã thay đổi.
- Khi tải xuống, tăng sau khi tải xong từng blob.

UI hiển thị tiến độ trong dòng chữ của `loadfrag` và thiết lập lại nút Hủy sau mỗi lần cập nhật.

Ví dụ hiển thị

```text
Đang tải bản lưu lên đám mây 1/3
Đang tải bản lưu từ đám mây về 1/3
Uploading to cloud 1/3
Downloading from cloud 1/3
```

## Cấu hình nhạy cảm và giới hạn an toàn

Token lưu trữ đám mây nằm trong tệp sau.

```text
betterSave/config/cloudsave.json
```

Yêu cầu bảo vệ dữ liệu

- Loại `config/cloudsave.json` khỏi dữ liệu tải lên.
- Loại `config/sync.json` khỏi dữ liệu tải lên.
- Loại `config/editor.json` khỏi dữ liệu tải lên.
- Mặc định tải lên `config/options.json`. Bỏ qua tệp khi tắt `syncSettings`.
- Trước khi tải hồ sơ người chơi `.smsf` lên, lọc bỏ `../bettersave/config/cloudsave.json` còn sót từ các phiên bản cũ.
- Khi tải xuống thay thế cấu hình cục bộ, giữ `config/cloudsave.json` của thiết bị.
- Kiểm tra đường dẫn từ xa trước khi ghi cục bộ. Từ chối đường dẫn chứa `..` hoặc đường dẫn tuyệt đối.

Nếu GitHub trả lỗi `422 Secret detected in content`, có thể dữ liệu nghi là token đã lọt vào tệp tải lên. Ưu tiên kiểm tra hồ sơ người chơi và logic tạo ảnh chụp dữ liệu cục bộ.

## Điểm vào trên UI

Trong menu cài đặt Mindustry, mở mục sau.

```text
Cài đặt -> Bản lưu
```

Các nút xuất hiện theo thứ tự sau.

- Lưu nhanh / Tải nhanh / Tải lên / Tải xuống (thao tác nhanh)
- Quản lý bản lưu
- Cài đặt lưu trữ đám mây
- Hồ sơ người chơi
- Cài đặt
- Giới thiệu

Mod cũng có thể kích hoạt đồng bộ ở hai thời điểm sau. Cả hai đều kiểm tra đám mây trước và bỏ qua hộp thoại nếu hai bản đã đồng bộ.

- Sau khi khởi động game, chỉ hỏi có tải xuống hay không nếu đám mây có cập nhật.
- Sau khi thoát chiến dịch, chỉ hỏi có tải lên hay không nếu thiết bị có cập nhật.

## Phân chia công việc giữa các luồng

Luồng chính xử lý các việc sau.

- Hiển thị UI và thông báo.
- Hiển thị hộp thoại xác nhận.
- Lưu trạng thái game hiện tại trong `save.make('cloudsave').writeToSavePath()`.
- Đóng bản đồ hiện tại.
- Thay thế tệp cục bộ.
- Gọi `control.reloadSave()`.

Luồng nền xử lý các việc sau.

- Gửi yêu cầu HTTP tới GitHub hoặc Gitee.
- Đọc tree, blob và siêu dữ liệu từ xa.
- Tạo blob, tree và commit rồi gọi updateRef, hoặc chuẩn bị và gửi action của commit Gitee.
- Quét tệp đồng bộ cục bộ.
- Lọc hồ sơ người chơi `.smsf`.
- Tính SHA-256.

Mọi callback từ luồng nền phải quay về luồng chính qua `Core.app.post` trước khi thao tác với UI.

## Kiểm tra khi chạy

Kiểm tra cú pháp

```powershell
Get-ChildItem -Path scripts -Recurse -Filter *.js | ForEach-Object { node --check $_.FullName }
```

Kiểm tra tham chiếu cũ

```powershell
rg "bettersave/core/cloud" scripts
rg "cloud\.writeSave|cloud\.getSave|cloud\.removeSave|cloud\.test\(" scripts
```

Kết quả dự kiến là không có đầu ra.

Nên chạy các lệnh sau trước khi commit.

```powershell
git diff --stat
git diff --name-only
git diff --check
```

### Kiểm tra thủ công

1. Điền token, owner, repo và branch của GitHub hoặc Gitee. Xác nhận đã chọn đúng nhà cung cấp.
2. Bấm Kiểm tra và xác nhận UI hiển thị thời điểm cục bộ và đám mây, thiết bị và kết luận.
3. Tải lên lần đầu. Kiểm tra kho có `config/`, `saves/`, `players/` và `meta/sync.json`.
4. Xác nhận kho không có `config/cloudsave.json`.
5. Xác nhận `meta/sync.json` có `version: 2` và danh mục `files`.
6. Tải lên lần hai mà không sửa tệp. Xác nhận mod không tải lại từng tệp dữ liệu.
7. Sửa một bản sao lưu rồi tải lên. Xác nhận chỉ có ít tệp được tính vào tiến độ tải lên.
8. Thử tải xuống lần đầu trong môi trường khác. Xác nhận có thể khôi phục trạng thái cục bộ.
9. Tải xuống lần hai mà không sửa tệp. Xác nhận mod không tải lại toàn bộ blob.
10. Xóa dữ liệu đám mây rồi tải lên lại. Xác nhận tải được toàn bộ, không còn lỗi đọc tree rỗng và các tệp ngoài phạm vi đồng bộ vẫn còn trong kho.
11. Bấm Hủy khi đang tải lên và khi đang tải xuống. Xác nhận màn hình tải đóng hoặc hiện trạng thái đang hủy và callback cũ không hiện thông báo thành công hay thất bại.

## Giới hạn đã biết

- GitHub và Gitee dùng cách ghi dữ liệu khác nhau. Gitee không thể báo tiến độ truyền mạng của từng tệp khi gửi commit.
- Đồng bộ luôn ghi đè. Mod không tự hợp nhất dữ liệu.
- Lần đồng bộ đầu tiên, lần tải lên sau khi xóa dữ liệu đám mây và chế độ tương thích với siêu dữ liệu cũ đều phải truyền toàn bộ.
- Tiến độ tải lên và tải xuống chỉ tính các tệp thực sự truyền. Các giai đoạn tree, commit và updateRef nằm ngoài bộ đếm.
- Điện thoại có thể chậm hơn máy tính do chi phí xử lý mạng, HTTPS, Base64, JSON, Rhino và thao tác đọc ghi tệp.
- Trên Windows, cây làm việc có thể hiện `LF will be replaced by CRLF`. Khi commit, căn cứ vào diff thực tế.

## Đề xuất phát triển tiếp

Dự án đã chia tầng theo chiều `main.js → ui → cloud → archive/player/game → store → platform`. Tầng dưới không được nạp mô-đun ở tầng trên. Có thể tiếp tục như sau.

1. Thêm tùy chọn tên thiết bị rõ ràng hơn cho trạng thái đồng bộ.
2. Thêm thông báo lỗi chi tiết hơn và giải thích cụ thể các lỗi API GitHub, Gitee.
3. Nếu sau này hỗ trợ dịch vụ Git khác, thêm phần triển khai trong `cloud/providers/` rồi khai báo cách chọn trong `providers/index.js`.
4. Nếu mở rộng UI, có thể thêm hàm tạo `create()` cho các hộp thoại để bỏ `init()` dùng chung ở cấp mô-đun.

Nên chia tái cấu trúc thành các commit nhỏ. Với thay đổi về đồng bộ đám mây, thay thế bản lưu hoặc lọc token, hãy kiểm tra tải lên và tải xuống trong game sau mỗi bước.
