# AWS Setup – Project 1 (aws-ec2-ops-platform)

> Tài liệu ghi lại toàn bộ phần thiết lập tài khoản AWS cho Project 1, kèm các lỗi đã gặp và cách xử lý.
> Cập nhật: 17/12/2026 – Tuần 1, Buổi 1.
>
> ⚠️ Repo public: **không** ghi account ID, email, số thẻ, mật khẩu, mã MFA, access key. Dùng placeholder `<...>`.

---

## 1. Mục tiêu Buổi 1

Chuẩn bị một tài khoản AWS **an toàn, kiểm soát được chi phí** trước khi tạo bất kỳ tài nguyên nào:

- Bảo vệ tài khoản root (MFA), không dùng root cho công việc hằng ngày.
- Làm việc trong tài khoản **member** riêng cho lab, không chạy workload ở tài khoản Management.
- Mở region **Singapore (ap-southeast-1)** – region chính của project.
- Đăng nhập CLI bằng **credential tạm thời** (`aws login`), không tạo access key dài hạn.
- Cảnh báo chi phí: Budgets + Cost Anomaly Detection.
- Kết nối **Red Hat Cloud Access** để dùng RHEL gold image (license từ subscription Red Hat, không trả phí PAYG).

---

## 2. Cấu trúc AWS Organization

| Tài khoản | Vai trò | Dùng để |
|---|---|---|
| `<MGMT_ACCOUNT_ID>` – Management | Tài khoản quản lý tổ chức (payer) | Organizations, SCP/RCP, Billing, Budgets. **Không chạy workload** |
| `<SECOND_ACCOUNT_ID>` | Tài khoản thành viên khác của tổ chức | Không dùng cho project |
| `<LAB_ACCOUNT_ID>` – **Quyet Le** | Member account | **Toàn bộ lab Project 1** (EC2, VPC, IAM role cho Red Hat…) |

**Vì sao không chạy lab ở Management?**
- SCP **không áp dụng** lên tài khoản Management → không có hàng rào bảo vệ.
- Management giữ quyền cao nhất của cả tổ chức (billing, policy); lỡ lộ credential ở đây thì mất cả tổ chức.
- Best practice của AWS: Management chỉ dùng để quản trị.

---

## 3. Bảo mật đăng nhập

### 3.1 Root user
- Bật **MFA** cho root (ứng dụng Authenticator; passkey làm phương án dự phòng).
- Root chỉ dùng cho các việc bắt buộc phải là root (đổi email root, đóng tài khoản…).

### 3.2 Đăng nhập Console vào tài khoản lab
- Từ Management, **Switch role** sang tài khoản Quyet Le với role `AccountFullAccessRole`.
- Không tạo IAM user riêng → không có mật khẩu/access key dài hạn nào nằm ở tài khoản lab.

### 3.3 Đăng nhập CLI – `aws login` (credential tạm thời)

Yêu cầu: AWS CLI ≥ 2.32.0.

```powershell
aws --version
aws login --profile lab
```

- Khi được hỏi region, nhập `ap-southeast-1` (không để mặc định `us-east-1`).
- Credential tạm thời, tự làm mới tối đa 12 giờ; hết hạn → báo `ExpiredToken` → chạy lại `aws login --profile lab`.
- Đăng xuất: `aws logout --profile lab`.

Dùng profile mặc định cho cả phiên PowerShell:

```powershell
$env:AWS_PROFILE = "lab"
```

Kiểm tra đang đứng đúng tài khoản, đúng role:

```powershell
aws sts get-caller-identity
aws ec2 describe-availability-zones --region ap-southeast-1 --output table
```

✅ Kết quả mong đợi: `Arn` dạng `arn:aws:sts::<LAB_ACCOUNT_ID>:assumed-role/AccountFullAccessRole/...`; liệt kê được các AZ `ap-southeast-1a/b/c`.

**Vì sao `aws login` thay vì access key?**

| | Access key (IAM user) | `aws login` |
|---|---|---|
| Thời hạn | Vĩnh viễn đến khi xóa | Tạm thời, tự hết hạn |
| Lộ lên GitHub | Kẻ xấu dùng được ngay, lâu dài | Hết hạn sau vài giờ |
| Phải xoay vòng (rotate) | Có | Không |

> Quy tắc: **không bao giờ** gửi mật khẩu, mã MFA, access key, secret access key qua chat, email, Zalo, Git hay trang web bên thứ ba.

---

## 4. Giới hạn region – SCP và Visible Regions

### 4.1 Hiện tượng
Menu region chỉ có `us-east-1`, `us-west-2`, `ap-southeast-2`; Singapore báo **Restricted**.

### 4.2 Nguyên nhân 1 – SCP chặn region
SCP `AdvancedModeRegionRestrictionSecurityControlPolicy` (customer managed, gắn ở Root) dùng `NotAction` + `aws:RequestedRegion` để **Deny mọi hành động ngoài danh sách region cho phép**.

Đã sửa: **chỉ thêm** `ap-southeast-1` vào danh sách, không xóa gì khác.

```json
"Condition": {
  "StringNotEquals": {
    "aws:RequestedRegion": [
      "ap-southeast-2",
      "unspecified",
      "us-east-1",
      "us-west-2",
      "ap-southeast-1"
    ]
  }
}
```

Giải thích các thành phần:
- `NotAction`: liệt kê các dịch vụ **toàn cầu** (IAM, Organizations, STS, Billing…) được miễn trừ, vì chúng không thuộc region nào.
- `us-east-1`: nhiều dịch vụ toàn cầu thực chất chạy ở N. Virginia → gỡ là hỏng IAM, Billing…
- `unspecified`: request không mang thông tin region (một số API toàn cầu) → phải cho qua.

### 4.3 Nguyên nhân 2 – Visible Regions của Console
Sau khi sửa SCP, Console vẫn ẩn Singapore → menu region → **Edit visible Regions** → bật Singapore.

| | SCP | Visible Regions |
|---|---|---|
| Bản chất | Chính sách bảo mật thật | Tùy chọn hiển thị Console |
| Tác dụng | **Chặn API** (kể cả CLI, Terraform) | Chỉ ẩn/hiện trong menu |
| Ai đặt | Tài khoản Management | Từng người dùng |

> ⚠️ Region **hiện trong menu** chưa chắc **được dùng**: SCP vẫn chỉ cho 4 region. Chọn nhầm region khác → `AccessDenied` (đây là chủ ý).

### 4.4 Ghi chú về menu region
- Ở các dịch vụ **toàn cầu** (IAM, Organizations, Billing) mọi region đều hiện 🔒 – bình thường, vì không có gì để chọn. Mở EC2/VPC thì chọn region được.
- **Disabled Regions: 18** = các region opt-in (Hong Kong, Jakarta, Bahrain…) AWS tắt sẵn. Project không cần.

### 4.5 Nguyên tắc khi sửa SCP
- **Sao lưu JSON trước khi sửa.**
- Không detach/xóa `FullAWSAccess` (mất nó = Deny toàn bộ).
- Không xóa policy giới hạn region; chỉ **thêm** region cần.

---

## 5. Kiểm soát chi phí

### 5.1 Budget (đặt ở tài khoản Management – thấy chi phí toàn tổ chức)

| Trường | Giá trị |
|---|---|
| Tên | `monthly-15usd` |
| Loại | Recurring budget (lặp hằng tháng) |
| Budgeting method | Fixed – 15 USD/tháng |
| Scope | All AWS services |
| Cảnh báo 1 | 50% – Actual |
| Cảnh báo 2 | 80% – Actual |
| Cảnh báo 3 | 100% – **Forecasted** (trường *Trigger*; nếu không có thì dùng Actual) |

### 5.2 Cost Anomaly Detection
Tạo subscription gửi email khi chi phí tăng bất thường.

> ⚠️ Budget **chỉ cảnh báo**, không tự dừng tài nguyên. Kỷ luật bắt buộc: **stop EC2 sau mỗi buổi học** (`scripts/lab.ps1 stop`).

---

## 6. Red Hat Cloud Access (RHEL gold image)

### 6.1 Mục đích
Dùng AMI RHEL chính chủ với subscription Red Hat (Developer) thay vì RHEL PAYG trả thêm phí license theo giờ.

### 6.2 Cấu hình trên Red Hat Hybrid Cloud Console
- **Integrations** → Add integration → **Amazon Web Services**
- Tên: `aws-quyetle-devops-lab`
- Chọn **Manual configuration** (KHÔNG chọn *Account authorization* – cách đó yêu cầu đưa access key cho Red Hat).
- Ứng dụng: **RHEL management**.

### 6.3 IAM policy (tài khoản Quyet Le)
Tên: `RedHatCloudAccessPolicy` – quyền tối thiểu, chỉ cho Red Hat xác minh danh tính tài khoản.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudigradePolicy",
      "Effect": "Allow",
      "Action": ["sts:GetCallerIdentity"],
      "Resource": "*"
    }
  ]
}
```

### 6.4 IAM role cross-account (tài khoản Quyet Le)
IAM → Roles → Create role → **AWS account → Another AWS account**:
- Account ID: tài khoản của Red Hat (lấy từ wizard Red Hat – hiện là `998366406740`).
- **Require external ID**: dán External ID từ wizard Red Hat (dùng nút copy, không gõ tay).
- Không bật Require MFA.
- Gắn policy `RedHatCloudAccessPolicy`.
- Dán **Role ARN** (`arn:aws:iam::<LAB_ACCOUNT_ID>:role/<ROLE_NAME>`) vào wizard Red Hat.

Trust policy kết quả:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::998366406740:root" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "sts:ExternalId": "<EXTERNAL_ID_FROM_RED_HAT>" }
      }
    }
  ]
}
```

**External ID dùng để làm gì?** Chống tấn công *confused deputy*: Red Hat dùng chung một tài khoản để phục vụ mọi khách hàng. Không có External ID, khách hàng khác có thể khai ARN role của mình vào integration của họ và Red Hat sẽ mượn được role đó. External ID là mã riêng cho từng integration nên chặn được việc này.

### 6.5 Lỗi "Unavailable – Could not verify cloud account" → nguyên nhân là RCP

Tổ chức có **Resource Control Policy (RCP)** kiểu *data perimeter*: `DenyAnyoneOutsideMyOrgAndAWS` – Deny `sts:*` (cùng S3, KMS, Secrets Manager…) với mọi principal **ngoài tổ chức**. Red Hat là principal ngoài tổ chức → `sts:AssumeRole` bị Deny tường minh, dù trust policy đúng.

**Cách sửa** (tài khoản Management → Organizations → Policies → Resource control policies → Edit): sao lưu JSON, rồi chỉ thêm ngoại lệ `aws:PrincipalAccount` vào **Statement 1**:

```json
"Condition": {
  "StringNotEqualsIfExists": {
    "aws:PrincipalOrgID": "${aws:ResourceOrgID}",
    "aws:PrincipalAccount": ["998366406740"]
  },
  "Null": {
    "aws:PrincipalARN": "false"
  },
  "BoolIfExists": {
    "aws:PrincipalIsAWSService": "false"
  }
}
```

- Các key trong cùng một khối điều kiện nối bằng **VÀ** → Deny chỉ xảy ra khi người gọi ngoài tổ chức **và** không phải tài khoản Red Hat.
- Mọi tài khoản ngoài khác vẫn bị chặn → hàng rào giữ nguyên.
- Red Hat vẫn chỉ mượn được đúng role có trust policy + External ID, và role đó chỉ có `sts:GetCallerIdentity`.
- Không sửa Statement 2 (`aws:SourceAccount` – chỉ liên quan tới dịch vụ AWS hành động thay mặt).

Sau 2–5 phút → Red Hat Integrations → ⋮ → **Check availability** → ✅ **Available**.

| | SCP | RCP |
|---|---|---|
| Giới hạn ai | Principal **trong** tổ chức | Truy cập **vào tài nguyên** của tổ chức (kể cả từ người ngoài) |
| Câu hỏi trả lời | "Người nhà được làm gì?" | "Người ngoài được chạm vào đồ nhà mình tới đâu?" |

### 6.6 Kiểm tra gold image đã được chia sẻ

```powershell
aws ec2 describe-images --owners 309956199498 --filters "Name=name,Values=RHEL-9*Access2*" --query "sort_by(Images,&CreationDate)[-3:].[Name,ImageId]" --output table --region ap-southeast-1 --profile lab
```

- `309956199498`: tài khoản phát hành AMI chính thức của Red Hat (tránh AMI giả mạo).
- `Access2` trong tên = gold image (Cloud Access); không có = PAYG.
- AMI theo region → ID ở Singapore khác Sydney.
- Bảng trống: đợi vài giờ rồi thử lại. Quá 24h → kiểm tra Cloud Access trên Red Hat; phương án dự phòng: RHEL PAYG hoặc Rocky Linux 9.

---

## 7. Nhật ký lỗi đã gặp

| # | Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|---|
| 1 | "Multi-session is not supported" khi tạo tài khoản | Đã có tài khoản AWS từ trước | Dùng tổ chức sẵn có |
| 2 | Singapore bị *Restricted* | SCP giới hạn region + Visible Regions | Thêm `ap-southeast-1` vào SCP; Edit visible Regions |
| 3 | CloudShell: "account verification is in progress" | Phía AWS chưa cập nhật trạng thái xác minh (thẻ đã verified) | Dùng AWS CLI trên máy; mở support case (Account and billing). **Đang theo dõi** |
| 4 | `aws login` hỏi region | Profile mới chưa có region | Nhập `ap-southeast-1` |
| 5 | Wizard Red Hat đòi Access key / Secret key | Chọn nhầm *Account authorization* | Chọn **Manual configuration** |
| 6 | Integration Red Hat "Unavailable" | **RCP data perimeter** Deny `sts:*` từ ngoài tổ chức | Thêm ngoại lệ `aws:PrincipalAccount` cho Red Hat |
| 7 | Menu region toàn 🔒 | Đang ở dịch vụ toàn cầu (IAM) | Mở EC2/VPC để chọn region |

**Cách debug lỗi cross-account (áp dụng chung):**
1. ARN role nằm đúng tài khoản chưa?
2. Trust policy: `Principal` và `sts:ExternalId` khớp từng ký tự?
3. Role đã gắn permission policy?
4. CloudTrail → Event history → `AssumeRole` (xem cả us-east-1) → đọc `errorCode`/`errorMessage`.
5. Chính sách cấp tổ chức: **SCP** (người trong) và **RCP** (người ngoài).
6. IAM/Organizations cần vài giây–vài phút để thay đổi có hiệu lực.

---

## 8. Điểm nhấn cho CV / phỏng vấn

- Thiết lập tài khoản theo multi-account: lab chạy ở member account, Management chỉ quản trị.
- Không dùng access key dài hạn; CLI dùng credential tạm thời qua role.
- Hiểu và sửa **SCP** (giới hạn region) theo nguyên tắc thay đổi tối thiểu, có sao lưu.
- Debug tích hợp bên thứ ba: role cross-account + External ID bị **RCP data perimeter** chặn → thêm ngoại lệ đúng tài khoản thay vì gỡ hàng rào.
- Có Budgets + Cost Anomaly Detection trước khi tạo tài nguyên đầu tiên.

---

## 9. Trạng thái Buổi 1

- [x] MFA root
- [x] Sửa SCP + Visible Regions → Singapore dùng được
- [x] Red Hat Cloud Access integration – **Available**
- [ ] Gold image RHEL 9 xuất hiện ở ap-southeast-1
- [ ] Budget `monthly-15usd` + Cost Anomaly email
- [ ] `aws sts get-caller-identity` ra `assumed-role/AccountFullAccessRole`
- [ ] Repo `aws-ec2-ops-platform` + `.gitignore` + commit/push tài liệu này
- [x] Trả lời 5 câu hỏi tự kiểm tra
- [ ] CloudShell: chờ phản hồi support

---

## 10. Câu hỏi tự kiểm tra Buổi 1 – Đáp án

### Câu 1. Vì sao không chạy workload (EC2, VPC…) ở tài khoản Management?

- **SCP không áp dụng lên tài khoản Management.** Mọi hàng rào (giới hạn region, chặn dịch vụ) đặt ở Root đều không có tác dụng ở đây → tạo nhầm tài nguyên ở region nào cũng được, không ai chặn.
- **Bán kính ảnh hưởng (blast radius) lớn nhất.** Management có quyền quản lý cả tổ chức: tạo/xóa account, sửa SCP/RCP, xem billing. Một credential của workload (ví dụ role trên EC2) bị lộ ở đây có thể dẫn tới mất quyền kiểm soát toàn bộ tổ chức.
- **Tách biệt chi phí và quyền.** Workload ở member account → dễ theo dõi chi phí, dễ xóa sạch cả account khi xong lab mà không ảnh hưởng phần quản trị.
- Best practice AWS: Management chỉ dùng cho Organizations, billing, policy; mọi workload ở member account.

### Câu 2. SCP khác IAM policy như thế nào?

| | IAM policy | SCP |
|---|---|---|
| Gắn vào đâu | User, group, role (identity) hoặc tài nguyên | Root, OU, account trong Organizations |
| Có **cấp quyền** không | **Có** – `Allow` trong IAM policy là thứ cho phép hành động | **Không** – chỉ đặt **giới hạn tối đa** (guardrail) |
| Áp dụng cho | Principal được gắn policy | Mọi principal trong account, **kể cả root** của member account (trừ Management account) |
| Ai quản lý | Admin của từng account | Tài khoản Management / delegated admin |

- Một hành động chỉ được thực hiện khi **IAM policy Allow** và **SCP cũng cho phép** (không bị Deny, nằm trong phạm vi Allow của SCP).
- Ví dụ: role `AccountFullAccessRole` có `AdministratorAccess`, nhưng SCP Deny ngoài 4 region → tạo EC2 ở Tokyo vẫn `AccessDenied`.
- Ví von: SCP là **trần nhà**, IAM policy là **cái thang** – thang cao mấy cũng không vượt qua trần.

### Câu 3. Vì sao dùng `aws login` thay vì tạo access key?

- **Access key là credential dài hạn**: tồn tại vĩnh viễn đến khi bị xóa. Nếu lỡ commit lên GitHub (repo public), bot quét được trong vài phút và dùng ngay → đào coin, hóa đơn hàng nghìn USD.
- **`aws login` cấp credential tạm thời** qua role `AccountFullAccessRole`: tự hết hạn (làm mới tối đa 12 giờ), lỡ lộ thì thiệt hại bị giới hạn theo thời gian.
- **Không phải rotate (xoay vòng) key**, không phải lưu secret trong `~/.aws/credentials`.
- **Không cần tạo IAM user** → ít danh tính hơn để quản lý và bảo vệ.
- Ngoài thực tế cũng theo nguyên tắc này: người dùng đăng nhập qua SSO/IAM Identity Center; CI/CD dùng **OIDC** (Project 2: GitHub Actions OIDC) thay vì lưu access key trong secret.

### Câu 4. Trong SCP giới hạn region, vì sao phải giữ `us-east-1`, `unspecified` và dùng `NotAction`?

- **`NotAction`** liệt kê các dịch vụ **toàn cầu** (IAM, Organizations, STS, CloudFront, Route 53, Billing, Support…) để **miễn trừ** khỏi lệnh Deny. Các dịch vụ này không thuộc region cụ thể; nếu Deny cả chúng thì không tạo được role, không xem được billing → khóa chính mình.
  - Đọc policy: "Deny **mọi hành động trừ các dịch vụ toàn cầu** nếu region không nằm trong danh sách".
- **`us-east-1`**: nhiều dịch vụ toàn cầu thực chất có endpoint đặt ở N. Virginia (IAM, Billing, Organizations, ACM cho CloudFront…). Gỡ `us-east-1` dễ làm hỏng các chức năng này dù project không chạy EC2 ở đó.
- **`unspecified`**: một số request không mang thông tin region (`aws:RequestedRegion` rỗng). Không cho qua thì các API đó bị Deny oan.
- Kết quả: chỉ khóa **tài nguyên theo region** (EC2, VPC, RDS…) vào 4 region cho phép, còn dịch vụ quản trị toàn cầu vẫn hoạt động.

### Câu 5. SCP và "Visible Regions" của Console khác nhau thế nào?

| | SCP | Visible Regions |
|---|---|---|
| Bản chất | **Chính sách bảo mật** của tổ chức | **Tùy chọn hiển thị** của giao diện Console |
| Tác dụng | Chặn **API thật** – áp dụng cho Console, CLI, SDK, Terraform | Chỉ ẩn/hiện region trong **menu Console** |
| Ai thiết lập | Tài khoản Management | Từng người dùng, cho trải nghiệm của mình |
| Bỏ qua được không | Không – mọi request đều bị kiểm tra | Có – CLI/Terraform không quan tâm tới thiết lập này |

- Trường hợp Buổi 1: sửa SCP xong (được phép gọi API ở Singapore) nhưng Console vẫn ẩn Singapore vì Visible Regions chưa bật → phải sửa **cả hai**.
- Ngược lại: region **hiện** trong menu chưa chắc **dùng được** – SCP vẫn có thể Deny.
- Bài học: Visible Regions là **tiện ích**, không phải **bảo mật**. Muốn chặn thật phải dùng SCP.

### Câu hỏi thêm. SCP khác RCP như thế nào? (từ lỗi Red Hat)

- **SCP** giới hạn những gì **principal trong tổ chức** được làm ("người nhà được làm gì").
- **RCP** giới hạn ai được truy cập **tài nguyên của tổ chức**, kể cả **principal bên ngoài** ("người ngoài được chạm vào đồ nhà mình tới đâu").
- SCP không thể chặn Red Hat (Red Hat không thuộc tổ chức), nhưng RCP thì chặn được – đó là lý do `sts:AssumeRole` của Red Hat bị Deny.
- Cả hai đều chỉ giới hạn, không cấp quyền; cách sửa đúng là thêm **ngoại lệ hẹp nhất** (`aws:PrincipalAccount` của Red Hat), không gỡ cả policy.