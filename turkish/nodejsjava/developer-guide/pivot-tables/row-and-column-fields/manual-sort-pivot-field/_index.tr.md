---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for Node.js via Java kullanarak, göreceli taşıma, mutlak konumlar, öğe takasları ve üst-düğüm hareketleri ile PivotTable alan öğelerini manuel olarak sıralayın.
keywords: Aspose.Cells, Node.js via Java, pivot tablosu, pivot alanı, manuel sıralama, pivot öğeleri, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /tr/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanındaki öğeleri herhangi bir konuma sürüklemelerine izin verir. Oluşan özel sıralama, hem kaynak veri sıralamasından hem de alfabetik sıralamadan farklı olabilir.
Aspose.Cells for Node.js via Java 26.11, manuel öğe sırası oluşturmak için birkaç güncel API sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreceli konum sayısına göre yukarı ya da aşağı hareket ettirir.
- `PivotItem.getPosition` ve `PivotItem.setPosition(int)`, bir öğenin alanı içindeki sıfır tabanlı konumunu alır ve ayarlar.
- `PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi mevcut konumlarında değiştirir.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` birden fazla alan satır veya sütun bölgesinde iç içe yerleştirildiğinde, öğeyi üst düğüm içinde hareket ettirir.
Alan öğelerine, alanın `getPivotItems()` koleksiyonu üzerinden erişilir. Örneğin, `productField.getPivotItems().get("cherry")` `product` alanının `cherry` öğesini döndürür.
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerli olur. Öğelerin sırasını değiştirmek, PivotTable'ın öğe koleksiyonunu günceller. `pivotTable.calculateData()` çağrıldıktan sonra, görüntülenen PivotTable satırları yeni sıralamayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler eskimiştir ve yeni kodda kullanılmamalıdır:
- `PivotItem.getPositionInSameParentNode` eski bir üyedir. Bir öğeyi üst düğüm içinde hareket ettirmek için `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` kullanın.
- `PivotItem.move(int offset, boolean isSameParent)` eski bir üyedir. Diğer tüm hareketler için mevcut tek parametreli `PivotItem.move(int)` ve üst düğüm içindeki hareketler için `pivotTable.moveItem(...)` kullanın.
- `PivotItem.getIndex` eski bir üyedir. `PivotItem.getPosition` kullanın.
- `PivotItemCollection.changeitemsOrder(int, int)` eski bir üyedir. `PivotItemCollection.swapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi iş sırasına göre okunur; bu sıralama ne alfabetik ne de kaynak veri sıralamasıdır.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket sırasını takip etmelidir.
- Sadece bir öğe yanlış yerde olabilir; örneğin yeni bir öğe en üstte ya da en altta olmalı ve bu öğeyi hareket ettirmek, tüm alanı sıralamaktan daha verimlidir.
- İki alan satır bölgesinde iç içe yerleştirilmiştir ve iç alanın öğeleri, dış gruplardan birinin içinde farklı bir sıralamaya ihtiyaç duyar.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin konumunu mevcut konumuna göre değiştirir:
- Negatif bir ofset öğeyi yukarı hareket ettirir.
- Pozitif bir ofset öğeyi aşağı hareket ettirir.
- `0` ofset öğeyi mevcut konumunda tutar.
- Eğer bir ofset öğeyi ilk ya da son konumun dışına taşımaya çalışırsa, öğe bir istisna fırlatmak yerine bu sınıra durur.
Tüm örnekler aşağıdaki kaynak verileri kullanır. Her örnek, `aspose.cells` paketini `require("aspose.cells")` ile yükleyen, Aspose.Cells API sınıflarını paket kökünde ortaya çıkaran, kaynak verileri yeniden oluşturan, kendi çalışma kitabını ve PivotTable'ı oluşturan ve başka bir örneğe bağımlı olmayan bağımsız bir tam programdır.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Göreceli ofset ile öğeleri taşımak için aşağıdaki adımları izleyin:
1. Bir çalışma kitabı oluşturun ve `A1:C6` hücrelerini ortak örnek veriyle doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak doğrudan bir PivotTable oluşturun.
3. `addFieldToArea` metodunu kullanarak `product` öğesini satır alanına ve `amount` öğesini veri alanına ekleyin, ardından `pivotTable.calculateData()` çağırın.
4. `pivotTable.getRowFields().get(0)` aracılığıyla `product` alanını alın.
5. `productField.getPivotItems().get("cherry").move(-4)` ile `cherry` öğesini en üste taşıyın.
6. `productField.getPivotItems().get("banana").move(2)` ile `banana` öğesini iki konum aşağı taşıyın.
7. `pivotTable.calculateData()` metodunu tekrar çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.getPivotItems().get("banana").getPosition()` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. `banana` öğesinin sıfır tabanlı konumu `4`'tür.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.getPosition` ve `PivotItem.setPosition(int)`, bir öğenin alanındaki tüm öğeler arasındaki sıfır tabanlı konum özelliğini okur ve yazar. Bir konum ayarlandığında, öğe o konuma taşınır ve eski ile yeni konumları arasındaki öğeler bir birim kayar.
`0`'ın altındaki bir değer ilk konum olarak, geçerli son konumun üzerindeki bir değer ise son konum olarak kabul edilir.
`PivotField.getItems()` öğe başlıklarını mevcut sıralarında listeler. `PivotField.getOriginalItems()` kaynak veri sırasını korur ve mevcut ile orijinal dizileri karşılaştırmaya olanak tanır.
Mutlak öğe konumlarını ayarlamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve PivotTable'ı oluşturun.
2. `addFieldToArea` kullanarak `product` öğesini satır alanına ve `amount` öğesini veri alanına ekleyin, ardından PivotTable'ı hesaplayın.
3. `product` alanını ve onun `cherry` öğesini alın.
4. `cherry` öğesinin ilk konumunu okuyun ve yazdırın; bu konum `4`'tür.
5. `cherry.setPosition(0)` kullanarak `cherry` öğesini ilk konuma ayarlayın.
6. `productField.getPivotItems().get("apple").setPosition(4)` ile `apple` öğesini son konuma ayarlayın.
7. `pivotTable.calculateData()` metodunu çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple`, orijinal kaynak sırası ise `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`'dır.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi tek bir çağrıda değiştirir. `SwapItem`'ın tek aşırı yüklemesidir.
Her iki argüman da alanın mevcut sırasındaki sıfır tabanlı konumlardır. Bunlar orijinal kaynak verideki indekslere referans vermez. Koleksiyon dışındaki bir indeks `java.lang.IndexOutOfBoundsException` hatasına neden olur. Aynı indeks iki kez verilirse sıralama değişmez.
PivotTable öğelerini takas etmek için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve `product` öğesini satır alanına, `amount` öğesini veri alanına ekleyerek PivotTable oluşturun.
2. PivotTable'ı hesaplayın ve `productField.getPivotItems()` sonucunu bir `PivotItemCollection` olarak alın.
3. `0` ve `4` konumlarını takas edin.
4. `1` ve `3` konumlarını takas edin.
5. `pivotTable.calculateData()` metodunu çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple` şeklindedir.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden fazla alan iç içe yerleştirildiğinde, iç alanın her öğesi üzerindeki üst öğeye ait olur. `PivotItem.move` ve `PivotItem.getPosition`, üst düğümden bağımsız olarak alanın tüm öğeleri arasındaki konumları sayar. Sonuç olarak, `1` gibi bir relatif ofset başka bir düğüme ait öğeleri atlayabilir.
`pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` metodunu bir üst düğüm içinde öğeleri sıralamak için kullanın:
- `region`, alan bölgesini tanımlar ve `AsposeCells.PivotFieldType.ROW` ya da `AsposeCells.PivotFieldType.COLUMN` değerlerinden biridir.
- `nodes`, taşınan öğeye kadar dış öğeden başlayarak öğe başlıklarının yoludur.
- `fruit`, `cherry` gibi bir yol, `fruit` düğümü içinde `cherry` öğesini tanımlar.
- Tek bir başlık içeren bir yol, dış alanın bir öğesini adresler.
- `absolute` `true` olduğunda, `offset` düğüm içindeki hedef konumu belirtir: `0` ilk konum, negatif bir değer son konum, ve son kardeşin ötesindeki bir değer en son konumda durur.
- `absolute` `false` olduğunda, `offset` göreceli bir konum sayısıdır. Negatif bir değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk veya son kardeşin dışına bir ofset ya da hedef konum, bu sınırda durur.
- Yol belirtilen alana ait bir öğeyi tanımlamazsa, sıralama değişmez.
`pivotTable.moveItem`, bu metodun tek aşırı yüklemesidir.
İç içe satır alanı düğümlerinde öğeleri yeniden sıralamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun ve `A1:C6` hücrelerine ortak örnek veriyi doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` ile PivotTable oluşturun.
3. `addFieldToArea` kullanarak `category` ve ardından `product` öğelerini satır alanına, `amount` öğesini ise veri alanına ekleyin.
4. `pivotTable.calculateData()` metodunu çağırın.
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)` ile `fruit` düğümü içinde `cherry` öğesini ilk konuma taşıyın.
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)` ile `vegetable` düğümü içinde `potato` öğesini bir konum yukarı taşıyın.
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)` ile `vegetable` dış düğümünü en üste taşıyın.
8. `pivotTable.calculateData()` metodunu çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` ile bu çalışma kitabını yeniden yükleyin.
12. Yeniden yüklenen PivotTable'ı alın, `calculateData()` metodunu çağırın, etiketleri yeniden okuyun ve manuel sıralamanın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yüklemeden önce ve sonra görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` veya `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` çağrısı manuel sıralamaya geri döner.
Sütun alanları, satır alanlarıyla aynı `pivotTable.moveItem` çağrılarını kullanır. Örneğin, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` `Q2` öğesini onu takip eden öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/nodejs-java/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/nodejs-java/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}