# Төлөвийн лавлах

Эхний хүснэгтэд TC-B2C-E2E-001 тестийн эх сурвалжид дурдсан төлөвийг оруулсан. Системийн бүх төлөв, бүх шилжилтийн жагсаалт биш.

| Объект | Төлөв / харагдах хэсэг | Тестэд ажиглагдсан үе |
|---|---|---|
| Delivery Task | Current | Нийтэлсний дараа Driver App-ийн энэ хэсэгт харагдсан; төлөвийн нэр гэж баталгаажуулаагүй |
| Delivery Task | Awaiting Delivery | Ачилт, гарын үсгийн баталгаажуулалт дууссаны дараа |
| Delivery Task | Completed | Хоёр хүргэлтийн цэг дууссаны дараа |
| Pickup Task | Completed | Очих газарт Delivery Confirmation хийсний дараа |
| Pickup Order | Completed | Нэг сав татан авч, нэг сав хүргэсэн үр дүнтэй |
| Store Receipt | Completed / Received | Жолооч хүргэлт дуусгасны дараа Received хэсэгт харагдсан |
| Carrier Expense Bill | Initial | Баримт анх үүсэхэд |
| Carrier Expense Bill | Хянагдсан | Тестийн эх сурвалжид reviewed/approved гэж тэмдэглэсэн; 20 зураг дахь эцсийн UI төлөв |

Үйлдлийн заавар: [Driver App](../execution/index.md), [Store App](../execution/store-app.md), [зардлын баримт](cost-settlement.md).

## Тээвэрлэлтийн удирдлагын төлөв { #transportation-management }

| Бүртгэл | Төлөв | Утга |
|---|---|---|
| Transport Order | **Initial** | Төлөвлөөгүй шинэ захиалга. Жагсаалтаас засаж, цуцалж болно. |
| Transport Order | **Planning** | Тээврийн төлөвлөгөөнд орсон, төлөвлөгөөг нийтлээгүй. |
| Transport Order | **Planned** | Төлөвлөгөөг нийтэлж, даалгавар үүссэн. |
| Transport Order | **In Transit** | Тээвэрлэлт явагдаж буй захиалга. |
| Transport Plan | **Pending release** | Төлөвлөгөө үүссэн, нийтлээгүй. |
| Transport Plan | **Published** | Төлөвлөгөө нийтлэгдсэн. |
| Delivery Task | **Initial** | Даалгавар үүссэн, нийтлээгүй. |
| Delivery Task | **Shipped (Scheduled)** | Даалгаврыг **Publish task** товчоор нийтэлсэн. Хүргэлт дууссан гэсэн үг биш. |
| Delivery Task | **Cancelled** | Цуцлагдсан даалгавар. |
| Pickup Order | **Initial**, **Completed** | Шинэ авах захиалга, дууссан авах захиалга. |
| Pickup Task | **Initial**, **Completed** | Шинэ авах даалгавар, дууссан авах даалгавар. |

Хүргэлтийн даалгаврын төлөв: **Initial** → **Publish task** товч → **Shipped (Scheduled)**. Дэлгэрэнгүйг [Delivery Task](../dispatch/publish.md#publish-task) хуудаснаас харна.

Төлөвлөгөөний **Published** ба даалгаврын **Shipped (Scheduled)** нь өөр бүртгэлийн төлөв. Захиалгын төлөвийг [Тээвэрлэлтийн удирдлага](../tms/transportation-management.md#order-status) хуудаснаас харна.
