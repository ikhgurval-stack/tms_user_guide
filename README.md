# tms_user_guide

TMS хэрэглэгчийн Монгол хэл дээрх гарын авлага.

- [Гарын авлагын нүүр](docs/index.md)
- [B2C: захиалгаас төлбөр тооцоо хүртэл](docs/tutorials/order-to-delivery.md)
- [TC-B2C-E2E-001 тестийн бүртгэл](docs/testing/tc-b2c-e2e-001.md)

## Баримтжуулалтын хүрээ

Энэ шинэчлэл нь хэрэглэгчийн өгсөн TC-B2C-E2E-001 тестийн үр дүнд тулгуурласан. Системийн тестийг энэхүү documentation шинэчлэлийн хүрээнд дахин ажиллуулаагүй. Баталгаажаагүй үйлдлийг тусад нь тэмдэглэсэн.

TC-B2C-E2E-001-ийн 20 тайлбартай PNG зургийг `docs/assets/screenshots/tc-b2c-e2e-001/`-д байрлуулж, холбогдох алхмуудад оруулсан. Эх багц repository-ийн `assest/screenshots/tc-b2c-e2e-001/` хавтаст байсан. Тэндэх `README.md`, `markdown-snippets.md` нь дотоод ажлын материал тул MkDocs-ийн `docs/` хавтас болон navigation-д оруулаагүй. Эх зургуудыг өөрчлөөгүй.

[Зургийн mapping болон дутуу нотолгоо](docs/testing/tc-b2c-e2e-001.md)-г тестийн бүртгэлээс харна. Дутуу зургийг TODO, эх сурвалжийн зөрүүг REVIEW REQUIRED гэж тэмдэглэсэн.

## Бүтэц ба засварлах зарчим

Одоо байгаа файлын замыг хадгалсан. MkDocs Material нь TMS | RPT | SYS | Mini App | Бусад гэсэн таван tab болон дэд цэстэй. Лого болон Бусад хэсгээс үндсэн нүүр рүү орно. Mermaid тохируулаагүй; урсгалыг Markdown холбоосоор үзүүлсэн.

- `docs/getting-started/`: үндсэн өгөгдөл, нэвтрэлт, чиглүүлэг.
- `docs/transportation-order/`, `docs/planning/`, `docs/dispatch/`: захиалга, төлөвлөлт, оноолт, нийтлэх.
- `docs/execution/`: Driver App болон Store App.
- `docs/reference/`: төлөв, нэр томьёо, батлагдсан дүрэм, төлбөр тооцоо.
- `docs/testing/`: тестийн үр дүн, ажиглалт, нотолгооны бүртгэл.
- `docs/_templates/how-to-template.md`: шинэ зааврын загвар.

Үндсэн тайлбарыг Монгол хэлээр бичиж, UI дахь үйлдэл болон төлөвийн нэрийг хэвээр хадгална. Шинэ screenshot ашиглахын өмнө агуулгыг нь шалгаж, холбогдох алхмын дараа бодит relative path болон тайлбартай alt text оруулна.

## Локал шалгалт

MkDocs суулгасан орчинд `python -m mkdocs build --strict` ажиллуулна. Энэ нь documentation-ийн бүтцийг шалгах бөгөөд TMS-ийн ажиллагааг тестлэхгүй.


## Navigation засварлах

- docs/tms/, docs/sys/, docs/mini-app/, docs/other/: үндсэн хэсэг болон бүлгийн тойм.
- docs/reports/index.md: RPT-ийн нүүр; хуучин URL-ийг хадгалсан.
- Бүлгийн эхний nav entry нь тухайн тойм хуудас байна. Нэг зааврыг navigation-д нэг удаа оруулж, бусад бүлгээс Markdown холбоосоор холбоно.
- navigation.tabs нь үндсэн хэсгүүдийг, navigation.indexes нь index хуудсыг дэмжинэ. Дэд бүлгүүдийг эвхэж дэлгэх боломжтой хэвээр үлдээсэн.
- Grid cards нь attr_list, md_in_html өргөтгөл ашиглана. Custom CSS, JavaScript, template override нэмээгүй.
- Баримтгүй модулиудыг бүлгийн тойм дээр TODO гэж жагсаана; ажиллагааны алхам зохиохгүй.
- _templates нь navigation-д орохгүй боловч өмнөх URL-аар бүтээнэ.

Одоогийн орчинд build шалгах:

    .\.venv\Scripts\python.exe -m mkdocs build --strict --site-dir "$env:TEMP/tms-user-guide-build"

site/ нь repository-д бүртгэгдсэн build үр дүн тул шалгалтыг тусдаа хавтас руу гаргана. Vercel нь vercel.json дахь mkdocs build командыг ашиглан site/-ийг үүсгэнэ.


## SYS заавар ба нүүр хуудас

Business Organization → User Management → Role Management зааврыг docs/sys/ хавтаст холбоно. SYS-ийн 10 screenshot-аар жагсаалт, хэрэглэгч болон role үүсгэх маягт, хэрэглэгч сонгох цонх, дэлгэрэнгүй болон General Data тоймыг баримтжуулсан. Дутуу цонх, хадгалалтын үр дүн, бизнесийн дүрмийг тусад нь тэмдэглэсэн.

Үндсэн index.md нь module navigation-д харьяалагдахгүй, not_in_nav-д орсон. Зөвхөн нүүрийн metadata дахь hide: [navigation, toc] тохиргоогоор sidebar, TOC-ийг нууна. Нүүр дээр аль нэг tab идэвхжихгүй; модуль дотор тухайн tab идэвхтэй байна. Лого болон Бусад тойм дахь холбоос нүүр рүү очно.


## SYS screenshot эх сурвалж

SYS-ийн 10 зураг docs/assets/screenshots/sys/ дотор хадгалагдана. assest/screenshots/sys/ дахь давхардсан зургуудыг SHA-256-аар ижил болохыг шалгасны дараа устгасан. Зургийн агуулгыг өөрчлөөгүй. Цаашид docs/assets/screenshots/sys/ дахь зургийг ашиглаж шинэчилнэ.


TC-B2C-E2E-001-ийн 20 давхардсан зургийг мөн ижил байдлыг шалгасны дараа assest/screenshots/ хавтсаас устгасан. docs/assets/screenshots/ нь SYS болон TC-B2C-E2E-001-ийн өмнөх 30 зургийг хадгална. Хуучин тайлбар файлуудыг хадгалж, markdown-snippets.md-ийн холбоосуудыг шинэчилсэн.


## TMS үндсэн мэдээллийн заавар ба screenshot стандарт

[Машины төрөл](docs/tms/vehicle-type-management.md) болон [Тээвэрлэгчийн мэдээлэл](docs/tms/carrier-information.md)-ийн зааврыг 23 шинэ зурагт тулгуурлан боловсруулсан. Систем дээр хадгалалт болон бизнесийн урсгалыг дахин туршаагүй; зураггүй алхам, баталгаажаагүй дүрмийг заавар дотор тэмдэглэсэн. Тээвэрлэгчийн мэдээллийг 2026-12-21-нд, машины төрлийг 2026-12-22-нд шинэ багцаар сольсон. Доорх Vehicle Type Management, Carrier Information заавар хэсгээс харна.

Шинэ screenshot-ийн үндсэн байрлал нь **docs/assets/images/screenshots/**. Vehicle Type болон Carrier Information-ийн 23 зураг **docs/assets/images/screenshots/tms/** дотор модуль, үйлдлээрээ ангилагдана. Эх зургуудыг **assest/screenshots/tms/**-ээс агуулгыг өөрчлөхгүй хуулж, SHA-256-аар ижил болохыг болон зааврууд үндсэн байрлалыг ашиглаж байгааг шалгасны дараа гаднах 23 давхардсан зургийг устгасан. Шинэ Markdown холбоос бүр үндсэн байрлалыг ашиглана. Эдгээрээс Carrier Information хэсгийн 20 зургийг, Vehicle Type хэсгийн 3 зургийг шинэ багцаар сольж устгасан.

Өмнөх SYS болон B2C тестийн холбоосыг хэвээр ажиллуулахын тулд **docs/assets/screenshots/** дахь зургуудыг хуучин замд нь хадгалсан. SYS агуулгыг өөрчлөхгүй байх шаардлагын дагуу тэдгээрийг энэ ажлаар шилжүүлээгүй. Цаашдын шинэ зургийг **docs/assets/images/screenshots/** дотор нэмнэ.

Зургийн дугаарын тайлбарыг бодит хүрээний байрлалтай тааруулсан. Required буюу заавал бөглөх тэмдэглэгээг зөвхөн зураг дээр харагдах улаан одоор баталгаажуулсан.

**assest/screenshots/tc-b2c-e2e-001/** дахь тайлбар файлуудыг хадгалсан.


## Customer Information заавар

Customer Information хэсэг есөн хуудастай: [Ерөнхий ойлголт](docs/tms/customer-information.md), Захиалагч, Ачих цэг, Хүргэх цэг, Дэлгүүрийн хэрэглэгч ба замын сүлжээ, Тогтмол маршрут, Маршрут ба цэгийг тохируулах, Бүс, Шалгах зүйлс. 2026-12-18-нд tms-prod дээр шалгасан шинэ багцад тулгуурласан. Одоо байсан зургаан хуудасны URL-ийг хадгалж, гурван хуудас нэмсэн.

Зургийн байрлал: **docs/assets/screenshots/customer-information/**. 42 зургийг тус бүр нэг удаа ашигласан. Ижил дэлгэцийг харуулсан хуучин 22 зургийг (**docs/assets/images/screenshots/tms/customer-information/**) устгасан.

Нэр томьёо: Client = захиалагч, Loading point = ачих цэг, Delivery point = хүргэх цэг. Баталгаажаагүй мэдээллийг `<!-- ШАЛГАХ -->` далд тэмдэглэгээгээр үлдээсэн. Системийн ажиллагааг энэ шинэчлэлээр дахин туршаагүй.

## Vehicle Type Management заавар

Vehicle Type Management хэсэг хоёр хуудастай: [Машины төрөл](docs/tms/vehicle-type-management.md), Шалгах зүйлс. 2026-12-22-нд tms-prod дээр шалгасан шинэ багцад тулгуурласан.

Одоо байсан хуудасны хаягийг хадгалж, шинэ агуулгаар сольсон. Шалгах зүйлсийн хуудсыг **docs/tms/vehicle-type-management/** хавтсанд шинээр нэмсэн. Навигацид энэ бүлгийг Customer Information, Carrier Information хоёрын хооронд байрлуулсан.

Зургийн байрлал: **docs/assets/screenshots/vehicle-type-management/**. 7 зургийг тус бүр нэг удаа ашигласан. Ижил дэлгэцийг харуулсан хуучин 3 зургийг (**docs/assets/images/screenshots/tms/vehicle-type-management/**) устгасан.

Нэр томьёо: Vehicle type = машины төрөл, Load weight = даац. Баталгаажаагүй 6 мэдээллийг `<!-- ШАЛГАХ -->` далд тэмдэглэгээгээр үлдээсэн. Системийн ажиллагааг энэ шинэчлэлээр дахин туршаагүй.

## Carrier Information заавар

Carrier Information хэсэг есөн хуудастай: [Ерөнхий ойлголт](docs/tms/carrier-information.md), Тээвэрлэгч, Зогсоол, Машин, Ажилтан, Түлшний карт, Жолоочийн ээлж, Өдөр тутмын шалгах ажил, Шалгах зүйлс. 2026-12-21-нд tms-prod дээр шалгасан шинэ багцад тулгуурласан.

Одоо байсан хуудасны хаягийг хадгалсан. **Daily Schedule Board** хуудсыг Жолоочийн ээлж хуудсанд нэгтгэсэн. **Daily Task Execution Record** хуудсыг Өдөр тутмын шалгах ажил хуудсанд нэгтгэсэн. Энэ хоёр хуудсыг устгасан. Шалгах зүйлсийн хуудсыг шинээр нэмсэн.

Зургийн байрлал: **docs/assets/screenshots/carrier-information/**. 30 зургийг тус бүр нэг удаа ашигласан. Ижил дэлгэцийг харуулсан хуучин 20 зургийг (**docs/assets/images/screenshots/tms/carrier-information/**) устгасан.

Нэр томьёо: Carrier = тээвэрлэгч, Vehicle type = машины төрөл. Баталгаажаагүй 16 мэдээллийг `<!-- ШАЛГАХ -->` далд тэмдэглэгээгээр үлдээсэн. Системийн ажиллагааг энэ шинэчлэлээр дахин туршаагүй.

## Transportation Management заавар

[Transportation Management](docs/tms/transportation-management.md)-ийг ерөнхий ойлголт болон Pickup Order, Transport Order, Quick Scheduling, Route Scheduling, Smart Scheduling, Transport Plan, Delivery Task, Pickup Task, Transportation Evaluation гэсэн дарааллаар шинэчилсэн. Одоо байсан transportation-order/, planning/, dispatch/ хуудсуудын URL-ийг хадгалж, дутуу таван заавар нэмсэн. Гараар төлөвлөх өмнөх тестийн хүрээ planning/manual-plan.md замаар холбоосоос нээгдэнэ.

21 шинэ зургийг нэг бүрчлэн нээж шалган, тус бүр нэг зааварт ашигласан. Зургууд ажлын эхэнд docs/tms/transportation-management/ дотор байсан; үндсэн стандарт болох **docs/assets/images/screenshots/tms/transportation-management/** руу агуулгыг өөрчлөхгүй шилжүүлсэн. Шилжүүлэхийн өмнөх/дараах SHA-256-ыг тулгасан. Repository-д тусдаа transportation-management-image-map.md, manifest.csv, developer guide олдоогүй.

Зургийн эх сурвалж ба хуудасны mapping:

| Зургийн дэд хавтас | Тоо | Заавар |
|---|---|---|
| pickup-order | 3 | [Pickup Order](docs/tms/transportation-management/pickup-order.md) |
| transport-order | 3 | [Жагсаалт, дэлгэрэнгүй](docs/transportation-order/overview.md), [шинэ маягт](docs/transportation-order/create-order.md) |
| quick-scheduling | 2 | [Quick Scheduling](docs/planning/quick-scheduling.md) |
| route-scheduling | 2 | [Route Scheduling](docs/planning/route-scheduling.md) |
| smart-scheduling | 2 | [Smart Scheduling](docs/planning/smart-plan.md) |
| transport-plan | 2 | [Transport Plan](docs/planning/overview.md) |
| delivery-task | 4 | [Delivery Task](docs/dispatch/publish.md) |
| pickup-task | 2 | [Pickup Task](docs/tms/transportation-management/pickup-task.md) |
| transportation-evaluation | 1 | [Transportation Evaluation](docs/tms/transportation-management/transportation-evaluation.md) |

Quick Scheduling-ийн Save, Pickup Task-ийн No Data-гийн дараах Save/Publish, advanced actions болон алгоритмын мэдээлэл баталгаажаагүй хэвээр. Smart Scheduling төрлийн төлөвлөгөө, Route Scheduling төрлийн task detail, өмнөх TC-B2C-E2E-001-ийн Mini App гүйцэтгэлийг тусдаа жишээгээр тайлбарласан. Шинэ Web зургуудын ижил task дугааруудаар Initial → Publish task → Shipped (Scheduled) шилжилт батлагдсан.

SYS, Carrier Information болон Vehicle Type Management-ийн агуулгыг өөрчлөөгүй. Customer Information-ийн тойм дахь захиалгын маягт байхгүй гэсэн хуучирсан ганц өгүүлбэрийг шинэ зааврын холбоосоор зассан. TMS / RPT / SYS / Mini App / Бусад үндсэн tab хэвээр. Энэ нь баримтжуулалтын шинэчлэл; TMS дээр ажиллагааг дахин туршаагүй.

## Cost Management заавар

[Cost Management-ийн тойм](docs/tms/cost-management.md), [Carrier Freight Agreement](docs/tms/cost-management/carrier-freight-agreement.md), [Carrier Fee Bill](docs/reference/cost-settlement.md) гэсэн гурван хуудастай. Fee Bill-ийн одоогийн reference/cost-settlement.md замыг хадгалж өргөжүүлсэн; давхардсан заавар үүсгээгүй.

docs/assets/images/screenshots/tms/cost-management/ дахь бүх 7 зургийг нэг бүрчлэн нээж шалгасан. Carrier Freight Agreement-ийн 3 зургийг гэрээний зааварт, Carrier Fee Bill-ийн 4 зургийг баримтын зааварт тус бүр нэг удаа ашигласан. Тусдаа package README, cost-management-image-map.md, manifest.csv эсвэл developer guide repository-д олдоогүй. Зургийн marker болон заавал бөглөх улаан одоор тайлбарыг тулгасан; зургийн агуулгыг өөрчлөөгүй.

TEST02-ийн Starting quantity = 5000 unit нь өмнөх B2C тестийн нэг цэгийн 5,000 тариф биш. B2CEP260922000001 баримтын Task number, Freight agreement number, ¥10,000 дүн, Audited төлөв болон Create → Approved түүхийг шинэ зургаар тайлбарласан. Хуучин B2C 18–20 зургийн замыг хадгалж, Fee Bill зааврын нотолгооны холбоосоор нээх боломжтой.

Баталгаажаагүй Batch Create бүрэн урсгал, Renew, Void, тооцооны томьёо, гэрээ сонгох дараалал, автомат үүсэх нөхцөл, батлах эрх болон accounting/ERP холбоог тоймын төгсгөлд тэмдэглэсэн. TMS дээр ажиллагааг дахин туршаагүй. Carrier, Vehicle Type, Delivery Task зааварт зөвхөн холбоос нэмсэн; SYS, Customer Information, Mini App болон site/ агуулгыг өөрчлөөгүй.