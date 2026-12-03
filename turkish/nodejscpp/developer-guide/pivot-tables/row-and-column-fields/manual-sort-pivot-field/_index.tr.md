---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for Node.js via C++ içinde PivotTable alan öğelerini, göreli hareketler, mutlak konumlar, öğe takasları ve üst düğüm hareketleri kullanarak manuel olarak sıralayın.
keywords: Aspose.Cells, Node.js via C++, Pivot Tablosu, Pivot Alanı, manuel sıralama, Pivot Öğeleri, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /tr/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanındaki öğeleri herhangi bir konuma sürüklemelerine izin verir. Oluşan özel sıra, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for Node.js via C++ 26.11, manuel öğe sırası oluşturmak için çeşitli mevcut API'ler sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreli bir pozisyon sayısı kadar yukarı ya da aşağı hareket ettirir.
- `PivotItem.position` bir öğenin alanı içindeki sıfır-tabanlı konumunu alır veya ayarlar.
- `PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi mevcut konumlarında değiştirir.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` birden çok alan satır veya sütun bölgesinde iç içe olduğunda, bir öğeyi üst düğüm içinde hareket ettirir.
Alan öğelerine, alanın `getPivotItems()` koleksiyonu aracılığıyla erişilir. Örneğin, `productField.getPivotItems().get("cherry")` `product` alanının `cherry` öğesini döndürür.
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece uygulanır. Öğelerin sırasını değiştirmek, PivotTable'ın öğe koleksiyonunu günceller. `pivotTable.calculateData()` çağrıldıktan sonra görüntülenen PivotTable satırları yeni sıralamayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler artık kullanılmamaktadır ve yeni kodda kullanılmamalıdır:
- `PivotItem.positionInSameParentNode` artık kullanılmamaktadır. Bir öğeyi üst düğüm içinde taşımak için `pivotTable.moveItem(PivotFieldType, string[], bool, int)` kullanın.
- `PivotItem.move(int offset, bool isSameParent)` artık kullanılmamaktadır. Diğer tüm hareketler için mevcut tek argümanlı `PivotItem.move(int)` ve üst düğüm içinde hareketler için `pivotTable.moveItem(...)` kullanın.
- `PivotItem.index` artık kullanılmamaktadır. `PivotItem.position` kullanın.
- `PivotItemCollection.changeitemsOrder(int, int)` artık kullanılmamaktadır. `PivotItemCollection.swapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi iş sırasında en iyi okunur; bu sıralama ne alfabetik ne de kaynak veri sırası olur.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket sırasını izlemelidir.
- Yalnız bir öğe yanlış konumdayken, örneğin başa ya da sona eklenmesi gereken yeni bir öğe, bu öğeyi taşımak tüm alanı sıralamaktan daha verimlidir.
- İki alan satır bölgesinde iç içe olduğunda, iç alanın öğeleri dış gruplardan birinde farklı bir sıralamaya ihtiyaç duyar.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin konumunu mevcut konumuna göre değiştirir:
- Negatif bir ofset, öğeyi yukarı hareket ettirir.
- Pozitif bir ofset, öğeyi aşağı hareket ettirir.
- `0` ofset, öğeyi mevcut konumunda tutar.
- Bir ofset, öğeyi ilk ya da son konumun dışına taşıyacaktıysa, öğe bir istisna atmak yerine bu sınıırda durur.
Tüm örnekler aşağıdaki kaynak veriyi kullanır. Her örnek, kaynak veriyi yeniden oluşturan, kendi çalışma kitabını ve PivotTable'ını oluşturan bağımsız bir tam programdır ve başka bir örneğe bağlı değildir.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Göreli ofset ile öğeleri taşımak için aşağıdaki adımları izleyin:
1. Bir çalışma kitabı oluşturun ve `A1:C6` hücrelerini ortak örnek veriyle doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak doğrudan bir PivotTable oluşturun.
3. `addFieldToArea` metodunu kullanarak `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından `pivotTable.calculateData()` metodunu çağırın.
4. `pivotTable.getRowFields().get(0)` aracılığıyla `product` alanını elde edin.
5. `productField.getPivotItems().get("cherry").move(-4)` ile `cherry` öğesini en üste taşıyın.
6. `productField.getPivotItems().get("banana").move(2)` ile `banana` öğesini iki konum aşağı taşıyın.
7. `pivotTable.calculateData()` metodunu tekrar çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.getPivotItems().get("banana").position` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana`'dır. `banana` öğesinin sıfır-tabanlı konumu `4`'tür.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.position`, bir alanındaki tüm öğeler arasında bir öğenin konumunu temsil eden sıfır-tabanlı, al/ayarla tamsayı özelliğidir. Bir konum atandığında öğe o konuma taşınır ve eski ve yeni konum arasındaki öğeler bir konum kayar.
`0`'ın altındaki bir değer ilk konum olarak, geçerli son konumun ötesindeki bir değer ise son konum olarak kabul edilir.
`PivotField.getItems()` öğe açıklamalarını mevcut sırada listeler. `PivotField.getOriginalItems()` kaynak veri sırasını korur, böylece mevcut ve orijinal diziler karşılaştırılabilir.
Bu adımları izleyerek mutlak öğe konumlarını ayarlayın:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve PivotTable oluşturun.
2. `addFieldToArea` metodunu kullanarak `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından PivotTable'ı hesaplayın.
3. `product` alanını ve onun `cherry` öğesini alın.
4. `cherry` öğesinin başlangıç konumunu okuyun ve yazdırın; bu değer `4`'tür.
5. `cherry.setPosition(0)` atayın.
6. `productField.getPivotItems().get("apple").position = 4` atayın.
7. `pivotTable.calculateData()` metodunu çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple`'dır. Orijinal kaynak sırası `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`'dır.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi tek bir çağrıyla değiştirir. `swapItem` metodunun tek aşırı yüklemesidir.
Her iki parametre de alanın mevcut sırasındaki sıfır-tabanlı konumlardır. Orijinal kaynak verideki indekslere referans vermezler. Koleksiyon dışındaki bir indeks düz bir `Error` oluşturur. Aynı indeks iki kez verilirse sıra değişmez.
Bu adımları izleyerek PivotTable öğelerini takas edin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyerek PivotTable oluşturun.
2. PivotTable'ı hesaplayın ve `productField.getPivotItems()` sonucunu bir `PivotItemCollection` olarak elde edin.
3. `productField.getPivotItems().swapItem(0, 4)` ile konumlar `0` ve `4`'ü takas edin.
4. `productField.getPivotItems().swapItem(1, 3)` ile konumlar `1` ve `3`'ü takas edin.
5. `pivotTable.calculateData()` metodunu çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple`'dır.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden fazla alan iç içe olduğunda, iç alanın her öğesi, üzerine gösterilen üst öğeye aittir. `PivotItem.move` ve `PivotItem.position`, üst düğümden bağımsız olarak alanın tüm öğeleri arasındaki konumları sayar. Bu nedenle, `1` gibi bir göreli ofset, başka bir düğüme ait öğeleri atlayabilir.
`pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` öğeleri bir üst düğüm içinde sıralamak için kullanılır:
- `region`, alan bölgesini tanımlar ve `AsposeCells.PivotFieldType.Row` ya da `AsposeCells.PivotFieldType.Column` değerlerinden biridir.
- `nodes`, dış öğeden taşınan öğeye kadar olan öğe açıklamaları yoludur.
- `fruit`, `cherry` gibi bir yol, `fruit` düğümündeki `cherry` öğesini tanımlar.
- Tek bir açıklama içeren bir yol, dış alanın bir öğesine işaret eder.
- `absolute` `true` olduğunda, `offset` düğüm içindeki hedef konumu belirtir: `0` ilk konum, negatif bir değer son konum, son kardeşin ötesindeki bir değer ise son konumda durur.
- `absolute` `false` olduğunda, `offset` göreli pozisyon sayısını belirtir. Negatif bir değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden çıkmaz.
- İlk ya da son kardeşin dışındaki bir ofset ya da hedef konum, o sınıra durur.
- Yol belirtilen alandaki bir öğeyi tanımlamazsa, sıra değişmez.
`pivotTable.moveItem`, bu metodun tek aşırı yüklemesidir.
Bu adımları izleyerek iç içe satır-alan düğümlerinde öğeleri yeniden sırala:
1. Çalışma kitabını oluşturun ve `A1:C6` aralığında ortak örnek veriyi doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` kullanarak PivotTable oluşturun.
3. `addFieldToArea` metodunu kullanarak önce `category`, ardından `product` alanını satır bölgesine ekleyin ve `amount` alanını veri bölgesine ekleyin.
4. `pivotTable.calculateData()` metodunu çağırın.
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)` kullanarak `fruit` düğümündeki `cherry` öğesini ilk konuma taşıyın.
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)` ile `vegetable` düğümündeki `potato` öğesini bir konum yukarı taşıyın.
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)` ile `vegetable` dış düğümünü en üste taşıyın.
8. `pivotTable.calculateData()` metodunu çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` ile bu çalışma kitabını yeniden yükleyin.
12. Yeniden yüklenen PivotTable'ı elde edin, `calculateData()` metodunu çağırın, etiketleri tekrar okuyun ve manuel sıranın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yüklemeden önce ve sonra görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana`'dır.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.sortBy(SortOrder.Ascending)` veya `PivotField.sortBy(SortOrder.Descending)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.sortBy(SortOrder.Natural)` çağrısı manuel sıralamaya geri dönmeyi sağlar.
Sütun alanları, satır alanlarıyla aynı `pivotTable.moveItem` çağrılarını kullanır. Örneğin, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` `Q2` öğesini ondan önceki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/nodejs-cpp/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/nodejs-cpp/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}