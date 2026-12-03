---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir alanı etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve Aspose.Cells for Node.js via C++ kullanarak otomatik sıralama ayarlarını nasıl geri okuyacağınızı öğrenin.
keywords: Aspose.Cells, Node.js via C++, özet tablosu, otomatik sıralama, PivotField, sortBy, SortOrder, PivotFieldSortSetting, genel toplam, JavaScript, Excel özet tablosu
type: docs
weight: 110
url: /tr/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir özet tablo alanının öğeleri kaynak sırasında tutulur. Aspose.Cells, Excel özet tablosunun **Otomatik Sıralama** seçenekleriyle eşleşen `PivotField.sortBy` yöntemleriyle bir özet tablo alanının öğelerini otomatik olarak sıralayabilir:
- `PivotField.sortBy(SortOrder)`, öğeleri etiketlerine göre sıralar; bu, etiket sıralamasıdır.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. Öğeleri genel toplamlara göre sıralamak için `cellName` argümanına `null` geçirin veya öğeleri yalnızca seçili sütuna veya satıra göre sıralamak üzere değer sütunu veya değer satırı içindeki bir hücrenin adını geçirin.
- `PivotField.getSortSetting()`, uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak geri okur.
`fieldSortedBy` argümanı, değerleriyle öğeleri sıralanan veri alanının sıfırdan başlayan dizinidir. Dolayısıyla `0`, veri bölgesindeki ilk alana ve `1` ise ikinci alana karşılık gelir. `SortOrder`, `Ascending`, `Descending` ve `Natural` değerlerini sunar; `Natural` öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, özet tablonun görüntülenen bölümü yeni öğe sırasını yansıtsın diye `pivotTable.calculateData()` çağrısını yapın. Alanın kendi `pivotField.getPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablonun görüntülenen hücrelerini okur.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` ve `PivotField.nonAutoSortDefault` kullanımdan kaldırılmıştır. `sortBy(SortOrder, number)` iki argümanlı aşırı yüklemesi ile `sortBy(SortOrder, number, PivotLineType, string)` dört argümanlı aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine tek argümanlı ve üç argümanlı `sortBy` yöntemlerini `PivotField.getSortSetting()` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu incelemek zordur. Satır alanını etiketlerine göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra oluşturur.
- En iyi performans gösterenler başta geldiğinde satış raporu daha kolay okunur. Bir satır alanını bir veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı üste taşır.
- Bir özet tablo bir alanı sütun bölgesine yerleştirdiğinde, önemli sıralama genellikle yalnızca tek bir satıra özgüdür; örneğin tek bir çeyreğin veya bölgenin değerlerine göre yapılan sıralama.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `PivotField.getSortSetting()` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.sortBy(SortOrder)`, bir özet tablo alanının öğelerini etiketlerine göre sıralar. Bir satır alanına uygulandığında, `pivotTable.calculateData()` çağrıldıktan sonra satır etiketleri alfabetik olarak artan düzende görünür.
Örnek veri, alfabetik olmayan bir kaynak sırasında bulunan üç bölgeyi içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etiketine göre sıralamak için aşağıdaki işlem sırasını kullanın:
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` ile örnek özet tabloyu oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır bölgesine ve `sales` alanını veri bölgesine ekleyin.
3. Özet tablo gövdesinin oluşmasını sağlamak için `pivotTable.calculateData()` çağrısını bir kez yapın.
4. Satır alanı üzerinde `regionField.sortBy(SortOrder.Ascending)` çağrısını yapın.
5. `pivotTable.calculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` şeklindeki kaynak sırasından aşağıda gösterilen alfabetik sıraya değişir.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırmasına sahipse, tek argümanlı `sortBy(SortOrder)` çağrısı yalnızca bu sıralamanın yönünü değiştirir; alanı etiket sıralamasına geri almaz. Etkin modu doğrulamak için `PivotField.getSortSetting().getIsSortByLabels()` yöntemini çağırın.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)`, bir özet tablo alanının öğelerini etiketlerine göre değil, bir veri alanının değerlerine göre sıralar. `cellName` değeri `null` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veride bölge toplamları `West` için `60`, `East` için `70` ve `North` için `80` olarak hesaplanır. Bu nedenle genel toplamlara göre azalan düzende sıralama `North` öğesini üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki işlem sırasını kullanın:
1. `region` alanını satır bölgesine yerleştirerek ve `sales` alanını tek veri alanı olarak kullanarak aynı örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşmasını sağlamak için `pivotTable.calculateData()` çağrısını bir kez yapın.
3. `0` dizinindeki veri alanının genel toplamlarına göre bölgeleri sıralamak için `regionField.sortBy(SortOrder.Descending, 0, null)` çağrısını yapın.
4. `pivotTable.calculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` sırasından aşağıdaki sıralamaya değişir.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Üç argümanlı aşırı yükleme, `cellName` sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir. Bu hücre gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olabilir; çünkü Aspose.Cells hücrenin ait olduğu sütunu belirler. Aynı durum, sütun alanı için değer satırı açısından da geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablonun dışındaki bir hücre, aralık dışı hata oluşturur.
Örnek veri artık `quarter` alanını sütun bölgesine yerleştirir. Görüntülenen özet tablo `E2` hücresinden başlar; bu nedenle çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` satırları arasında yer alır ve genel toplam satırı `7` satırıdır. `G` sütunu `Q2` değerlerini içerir; dolayısıyla `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki işlem sırasını kullanın:
1. `region` alanını satır bölgesine, `quarter` alanını sütun bölgesine ve `sales` alanını veri bölgesine yerleştirerek örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşmasını sağlamak için `pivotTable.calculateData()` çağrısını bir kez yapın.
3. Bölgeleri `Q2` sütununun değerlerine göre sıralamak için `regionField.sortBy(SortOrder.Descending, 0, "G7")` çağrısını yapın.
4. `pivotTable.calculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan azalan düzende sıralama aşağıdaki sırayı oluşturur.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Bir sütun alanı da aynı şekilde sıralanır; ancak seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunudur ve `West` satırı `4` satırıdır; bu nedenle `H4`, `West` satırının genel toplam hücresidir. `West` satırı `Q1` için `40` ve `Q2` için `20` değerlerini içerdiğinden, bu satıra göre azalan düzende sıralama `Q1` öğesini `Q2` önüne yerleştirir.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Otomatik Sıralama Ayarlarını Alma**
Bir özet tablo alanının `sortSetting` özelliği (ayrıca `getSortSetting()` yöntemiyle de erişilebilir), alana hâlihazırda uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın nasıl sıralandığını bildirir:
- `sortType`, sıralama yönünü döndürür: `Ascending` için `0`, `Descending` için `1` ve öğeleri kaynak sırasında tutan `Natural` için `2`. Yeni bir alan `2` değerini bildirir.
- `isSortByLabels`, öğeler etiketlerine göre sıralandığında `true` döndürür.
- `sortBy`, öğeleri sıralayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlerine göre sıralandığında ise `-1` değerini döndürür.
- `cell`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etiket sıralamalarında ve genel toplam sıralamalarında ise boş bir dize (`""`) döndürür. Bu nedenle aşağıdaki `cell == null` kontrolü `false` yazdırır.
- `lineTypeSortedBy`, öğeler genel toplamlara göre sıralandığında `2` (`GrandTotal`), seçili bir satır veya sütuna göre sıralandığında `0` (`Regular`) döndürür. Bir etiket sıralaması da `2` bildirdiğinden, modları ayırt etmek için `isSortByLabels` üyesi kullanılır.
- `isSimpleSort`, yeni bir alan için `true` döndürür ve `sortBy` yöntemleri uygulandıktan sonra da `true` kalır.
Yapılandırma, özet tabloyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablo Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/nodejs-cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Göster veya Filtrele](/cells/tr/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}