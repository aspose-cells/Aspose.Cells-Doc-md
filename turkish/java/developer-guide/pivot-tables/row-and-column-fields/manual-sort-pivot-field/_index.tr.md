---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for Java kullanarak PivotTable alan öğelerini göreceli taşıma, mutlak konum, öğe takası ve üst düğüm hareketleriyle manuel olarak sıralayın.
keywords: Aspose.Cells, Java, Pivot Tablosu, Pivot Alanı, manuel sıralama, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /tr/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini istediği konuma sürüklemelerine izin verir. Oluşan özel sıralama, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for Java 26.11, manuel öğe sırası oluşturmak için birkaç mevcut API sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreceli konum sayısı kadar yukarı veya aşağı hareket ettirir.
- `PivotItem.getPosition()` bir öğenin sıfır-tabanlı konumunu alır veya `PivotItem.setPosition(int)` aynı alanda konumunu ayarlar.
- `PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi mevcut konumlarında takas eder.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` satır veya sütun alanında birden çok alan iç içe olduğunda öğeyi üst düğüm içinde taşır.
Alan öğelerine, alanın `PivotItems` koleksiyonu üzerinden erişilir. Örneğin, `productField.getPivotItems().get("cherry")` `product` alanının `cherry` öğesini döndürür.
Alan otomatik olarak sıralanmadığı sürece manuel sıralama uygulanır. Öğenin sırasını değiştirmek, PivotTable'ın öğe koleksiyonunu günceller. `pivotTable.calculateData()` çağrıldıktan sonra görüntülenen PivotTable satırları yeni sıralamayı gösterir.

{{% alert color="primary" %}}
İlgili üyeler eski olup yeni kodlarda kullanılmamalıdır:
- `PivotItem.getPositionInSameParentNode()` eski bir üyedir. Bir öğeyi üst düğüm içinde taşımak için `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` kullanın.
- `PivotItem.move(int offset, boolean isSameParent)` eski bir üyedir. Diğer tüm taşıma işlemleri için mevcut tek parametreli `PivotItem.move(int)` ve üst düğüm içinde taşıma için `PivotTable.moveItem(...)` kullanın.
- `PivotItem.getIndex()` eski bir üyedir. `PivotItem.getPosition()` kullanın.
- `PivotItemCollection.changeitemsOrder(int, int)` eski bir üyedir. `PivotItemCollection.swapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi iş sırasına göre en iyi okunur; bu sıralama ne alfabetik ne de kaynak veri sırasıdır.
- Bir rapor, satış bölgeleri veya mali yıl ayları gibi sabit bir şirket sırasını takip etmelidir.
- Yalnızca bir öğe yanlış konumda olduğunda, örneğin başta veya sonda bulunması gereken yeni bir öğe, bu öğeyi taşımak tüm alanı sıralamaktan daha verimlidir.
- İki alan satır alanında iç içe olduğunda, iç alanın öğeleri dış grup içinde farklı bir sıralama gerektirebilir.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin mevcut konumuna göre konumunu değiştirir:
- Negatif bir ofset öğeyi yukarı taşır.
- Pozitif bir ofset öğeyi aşağı taşır.
- `0` ofseti öğeyi mevcut konumunda bırakır.
- Bir ofset öğeyi ilk veya son konumun dışına taşımaya çalışırsa, öğe bir istisna fırlatmak yerine bu sınıra kadar durur.
Tüm örnekler aşağıdaki kaynak verileri kullanır. Her örnek, `com.aspose.cells.*` paketini içe aktarır, kaynak verileri yeniden oluşturur, kendi çalışma kitabını ve PivotTable'ı oluşturur ve başka bir örneğe bağımlı değildir.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Bu adımları izleyerek öğeleri göreceli ofsetle taşıyabilirsiniz:
1. Bir çalışma kitabı oluşturun ve `A1:C6` hücrelerini ortak örnek veri ile doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak PivotTable'ı doğrudan oluşturun.
3. `addFieldToArea` ile `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından `pivotTable.calculateData()` çağırın.
4. `pivotTable.getRowFields().get(0)` üzerinden `product` alanını alın.
5. `productField.getPivotItems().get("cherry").move(-4)` ile `cherry` öğesini en üstte konumlandırın.
6. `productField.getPivotItems().get("banana").move(2)` ile `banana` öğesini iki konum aşağı taşıyın.
7. `pivotTable.calculateData()` tekrar çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.getPivotItems().get("banana").getPosition()` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. `banana` öğesinin sıfır-tabanlı konumu `4`tür.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.getPosition()` ve `PivotItem.setPosition(int)` bir öğenin alanındaki tüm öğeler arasındaki sıfır-tabanlı konumunu okur ve yazar. Bir konum ayarlandığında öğe o konuma taşınır ve eski ve yeni konumları arasındaki öğeler bir konum kayar.
`0` değerinin altındaki bir değer ilk konum olarak, son geçerli konumun üzerindeki bir değer ise son konum olarak işlenir.
`PivotField.getItems()` öğe başlıklarını mevcut sıralarında listeler. `PivotField.getOriginalItems()` ise kaynak veri sırasını korur; böylece mevcut ve özgün diziler karşılaştırılabilir.
Bu adımları izleyerek mutlak öğe konumlarını ayarlayabilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve PivotTable'ı yaratın.
2. `addFieldToArea` ile `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından PivotTable'ı hesaplayın.
3. `product` alanını ve `cherry` öğesini alın.
4. `cherry` öğesinin başlangıç konumunu okuyup yazdırın; bu konum `4`tür.
5. `cherry.setPosition(0)` ile `cherry` öğesini ilk konuma taşıyın.
6. `productField.getPivotItems().get("apple").setPosition(4)` ile `apple` öğesini son konuma taşıyın.
7. `pivotTable.calculateData()` çağırın.
8. Mevcut öğe sırasını ve özgün kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple` şeklindedir. Özgün kaynak sırası `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`dır.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi tek bir çağrıda değiştirir. Bu, `swapItem` metodunun tek aşırı yüklemesidir.
Her iki parametre de alanın mevcut sırasındaki sıfır-tabanlı konumlardır; özgün kaynak verideki indeksler değildir. Koleksiyon dışı bir indeks `java.lang.IndexOutOfBoundsException` hatası üretir. Aynı indeks iki kez verilirse sıralama değişmez.
Bu adımları izleyerek PivotTable öğelerini takas edebilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve `product` satır bölgesinde, `amount` veri bölgesinde olacak şekilde PivotTable oluşturun.
2. PivotTable'ı hesaplayın ve `productField.getPivotItems()` sonucunu bir `PivotItemCollection` olarak alın.
3. `0` ve `4` konumlarını takas edin.
4. `1` ve `3` konumlarını takas edin.
5. `pivotTable.calculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıralama `cherry potato carrot banana apple` şeklindedir.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Birden çok alan satır veya sütun bölgesinde iç içe olduğunda, iç alanın her bir öğesi yukarıda gösterilen üst öğeye aittir. `PivotItem.move` ve `PivotItem.getPosition()` alanın tüm öğeleri arasında konum sayar; üst düğüm fark etmeksizin. Bu nedenle `1` gibi bir göreceli ofset, başka bir düğeme ait öğeleri atlayabilir.
`pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` metoduyla üst düğüm içinde öğeler sıralanabilir:
- `region` alan bölgesini belirler ve `PivotFieldType.ROW` ya da `PivotFieldType.COLUMN` olabilir.
- `nodes` taşınacak öğenin dış öğeden itibaren başlık yoludur.
- `fruit`, `cherry` gibi bir yol, `fruit` düğümü içinde `cherry` öğesini tanımlar.
- Tek bir başlık içeren bir yol, dış alanın bir öğesini adresler.
- `absolute` true ise `offset` düğüm içindeki hedef konumu belirtir: `0` ilk konum, negatif değer son konum, en son kardeşin ötesindeki değer son konumda durur.
- `absolute` false ise `offset` göreceli konum sayısıdır. Negatif değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk veya son kardeşin ötesine bir ofset veya hedef konum verilirse, öğe sınıra kadar durur.
- Belirtilen alanın bir öğesini tanımlamıyorsa, sıralama değişmez.
`pivotTable.moveItem` bu metodun tek aşırı yüklemesidir.
Bu adımları izleyerek iç içe satır-alan düğümlerindeki öğeleri yeniden sıralayabilirsiniz:
1. `A1:C6` aralığında ortak örnek veriyi doldurarak çalışma kitabını oluşturun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` ile PivotTable'ı oluşturun.
3. `addFieldToArea` kullanarak önce `category`, ardından `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin.
4. `pivotTable.calculateData()` çağırın.
5. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)` ile `fruit` düğümündeki `cherry` öğesini ilk konuma taşıyın.
6. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)` ile `vegetable` düğümündeki `potato` öğesini bir konum yukarı taşıyın.
7. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)` ile dış `vegetable` düğümünü en üste taşıyın.
8. `pivotTable.calculateData()` tekrar çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. `new Workbook("outputManualSortInNode.xlsx")` ile bu çalışma kitabını yeniden yükleyin.
12. Yeniden yüklenen PivotTable'ı alın, `calculateData()` çağırın, etiketleri yeniden okuyun ve manuel sıralamanın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yükleme öncesi ve sonrası görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.sortBy(SortOrder.ASCENDING)` veya `PivotField.sortBy(SortOrder.DESCENDING)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.sortBy(SortOrder.NATURAL)` çağrısı ise manuel sıralamaya geri döner.
Sütun alanları, satır alanlarıyla aynı `pivotTable.moveItem` çağrılarını kullanır. Örneğin, `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` `Q2` öğesini bir önceki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/java/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/java/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}