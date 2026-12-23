# Гарын авлагын чиглүүлэг

## Гарын авлагын үндсэн хэсгүүд

- [TMS](../tms/index.md): бүлгийн тоймоос үйлдлийн заавар руу орно.
- [RPT](../reports/index.md): тайлангийн баримтжуулалтын хүрээ.
- [SYS](../sys/index.md): системийн удирдлага.
- [Mini App](../mini-app/index.md): Driver App / Store App.
- [Бусад](../other/index.md): нэр томьёо, End-to-End процесс, FAQ, Test Case, Known Issues.

Компьютер дээр дээд tab-аас хэсгээ сонгож, зүүн цэсээр дэд бүлэгт орно. Гар утсанд цэсний товчоор шаталсан navigation-ийг нээнэ. Лого эсвэл Бусад хэсгийн тойм дахь Системийн ерөнхий танилцуулга холбоосоор [нүүр хуудас](../index.md) руу буцна.

## Ажлын дараалал

1. [Үндсэн өгөгдөл бэлтгэх](overview.md): [захиалагч, ачих цэг, хүргэх цэг](../tms/customer-information.md), [тээвэрлэгч, машин, жолооч](../tms/carrier-information.md).
2. [Тээврийн захиалгыг шалгах](../transportation-order/overview.md).
3. [Төлөвлөх аргаа сонгож](../planning/choose-scheduling.md), захиалгыг машинд хуваарилах.
4. [Тээврийн төлөвлөгөөнд](../planning/overview.md) машин, жолооч оноож нийтлэх.
5. [Хүргэлтийн даалгаврыг](../dispatch/publish.md) шалгаж нийтлэх.
6. [Жолоочийн аппаар ачилт, хүргэлт, сав буцаан татах ажлыг гүйцэтгэх](../execution/index.md).
7. [Дэлгүүрийн аппаар хүлээн авалт, үнэлгээг шалгах](../execution/store-app.md).
8. [Төлбөр тооцоо хийж, зардлын баримт батлах](../reference/cost-settlement.md).

Диспетчерийн өдөр тутмын ажлын дарааллыг [Тээвэрлэлтийн удирдлага](../tms/transportation-management.md#daily-workflow) хуудаснаас харна.

## Батлагдсан цэсний зам

| Орчин | Цэсний зам | Зориулалт |
|---|---|---|
| Driver App | Current | Нийтэлсэн даалгаврыг харах |
| Driver App | Task List → Completed | Дууссан даалгавруудыг харах |
| Store App | Receipt List → Received | Хүлээн авсан хүргэлтийн мэдээллийг харах |
| Web TMS | TMS → Customer Information | Захиалагч, ачих цэг, хүргэх цэг, тогтмол маршрут, бүсийн 5 дэлгэц. [Ерөнхий ойлголт](../tms/customer-information.md) |
| Web TMS | TMS → Vehicle Type Management | Машины төрлийн даац, эзлэхүүн, зардлыг бүртгэх дэлгэц. [Машины төрөл](../tms/vehicle-type-management.md) |
| Web TMS | TMS → Carrier Information | Тээвэрлэгч, зогсоол, машин, ажилтан, түлшний карт, ээлж, шалгах ажлын 9 дэлгэц. [Ерөнхий ойлголт](../tms/carrier-information.md) |
| Web TMS | TMS → Transportation Management | Захиалга, төлөвлөлт, даалгавар, үнэлгээний 9 дэлгэц. [Ерөнхий ойлголт](../tms/transportation-management.md) |
| Web TMS | Transportation Management → Transportation Evaluation | Дэлгүүрийн аппаас илгээсэн үнэлгээг шалгах |

Бусад үйлдлийн дэлгэцийн нэрийг холбогдох зааварт дурдсан. Эх сурвалжид байхгүй цэсний шатлал, товчны нэрийг нэмж оруулаагүй.
