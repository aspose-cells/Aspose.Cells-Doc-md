---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir pivot alanını etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve Java üzerinden Aspose.Cells for Node.js ile otomatik sıralama ayarlarını nasıl okuyacağınızı öğrenin.
keywords: Aspose.Cells, Java üzerinden Node.js, özet tablosu, otomatik sıralama, PivotField, sortBy, SortOrder, getSortSetting, genel toplam, JavaScript, Excel özet tablosu
type: docs
weight: 110
url: /tr/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında tutar. Aspose.Cells, bir pivot alanının öğelerini Excel özet tablosunun **AutoSort** seçeneklerine karşılık gelen `PivotField.sortBy` metotları aracılığıyla otomatik olarak sıralayabilir:
- `PivotField.sortBy(SortOrder)` öğeleri etiketlerine göre sıralar; bu, etikete göre sıralamadır.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` öğeleri bir veri alanının değerlerine göre sıralar. `cellName` argümanına `null` iletildiğinde öğeler genel toplamlara göre sıralanır; yalnızca seçili sütuna veya satıra göre sıralamak için değer sütunu veya değer satırı içindeki bir hücre adı belirtin.
- `PivotField.getSortSetting()` uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak okur.
`fieldSortedBy` argümanı, öğeleri sıralayan veri alanının sıfır tabanlı indeksidir. Dolayısıyla `0`, veri alanlarındaki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrder`, `ASCENDING`, `DESCENDING` ve `NATURAL` değerlerini sağlar; `NATURAL` öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablosu bölgesinin yeni öğe sırasını yansıtması için `pivotTable.calculateData()` çağırın. Alanın kendi `getPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablosunun görüntülenen hücrelerini okur.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` ve `PivotField.getNonAutoSortDefault()` kullanımdan kaldırılmıştır. İki argümanlı `sortBy(SortOrder, int)` aşırı yüklemesi ve dört argümanlı `sortBy(SortOrder, int, PivotLineType, String)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine, tek argümanlı ve üç argümanlı `sortBy` metotlarını `PivotField.getSortSetting()` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Kaynak sırasında bölgeleri listeleyen bir özet tablosunu incelemek zordur. Satır alanındaki öğeleri etiketlerine göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra sağlar.
- En iyi performans gösterenler önde geldiğinde satış raporu daha iyi okunur. Bir satır alanını veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı üste taşır.
- Bir özet tablosu bir alanı sütun alanına yerleştirdiğinde, genellikle yalnızca tek bir satırla ilgili bir sıralama gerekir; örneğin tek bir çeyreğin veya tek bir bölgenin değerleri dikkate alınır. Seçili bir satıra veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan mevcut otomatik sıralama yapılandırmasını `PivotField.getSortSetting()` aracılığıyla doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.sortBy(SortOrder)`, bir pivot alanının öğelerini etiketlerine göre sıralar. Bu metot bir satır alanına uygulandığında, `pivotTable.calculateData()` çağrıldıktan sonra satır etiketleri artan alfabetik sırada görünür.
Örnek veriler, alfabetik olmayan bir kaynak sırasında bulunan üç bölgeyi içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için aşağıdaki sırayı kullanın:
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` ile örnek özet tablosunu oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına ve `sales` alanını veri alanına ekleyin.
3. Özet tablosunun gövdesinin oluşması için `pivotTable.calculateData()` metotunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.sortBy(SortOrder.ASCENDING)` metotunu çağırın.
5. `pivotTable.calculateData()` metotunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sıradaki `West`, `East`, `North` düzeninden aşağıdaki alfabetik düzene değişir.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırmasına sahipse, tek argümanlı `sortBy(SortOrder)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı etikete göre sıralamaya geri almaz. Etkin modu doğrulamak için `PivotField.getSortSetting().getIsSortByLabels()` metotunu çağırın.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)`, bir pivot alanının öğelerini etiketleri yerine bir veri alanının değerlerine göre sıralar. `cellName` değeri `null` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veriler, bölge toplamlarını `West` için `60`, `East` için `70` ve `North` için `80` olarak üretir. Bu nedenle genel toplamlara göre azalan sıralama `North` bölgesini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanı satır alanında ve `sales` alanı tek veri alanı olarak bulunacak şekilde aynı örnek özet tablosunu oluşturun.
2. Özet tablosunun gövdesinin oluşması için `pivotTable.calculateData()` metotunu bir kez çağırın.
3. Bölgeleri, `0` indeksindeki veri alanının genel toplamlarına göre sıralamak için `regionField.sortBy(SortOrder.DESCENDING, 0, null)` metotunu çağırın.
4. `pivotTable.calculateData()` metotunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` düzeninden aşağıdaki sıralamaya değişir.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç argümanlı aşırı yükleme, `cellName` ilgili sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir. Bu hücre bir gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olabilir; Aspose.Cells hücrenin ait olduğu sütunu belirler. Aynı durum, bir sütun alanı için değer satırında da geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablosu alanının dışındaki bir hücre, `IllegalArgumentException` hatasını fırlatır.
Bu örnekte `quarter` alanı sütun alanına yerleştirilir. Görüntülenen özet tablosu `E2` hücresinden başlar; dolayısıyla çeyrek başlıkları `3` numaralı satırda, bölge satırları `4` ile `6` numaralı satırlarda ve genel toplam satırı `7` numaralı satırdadır. `G` sütunu `Q2` değerlerini içerir; bu nedenle `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanı satır alanında, `quarter` alanı sütun alanında ve `sales` alanı veri alanında bulunacak şekilde örnek özet tablosunu oluşturun.
2. Özet tablosunun gövdesinin oluşması için `pivotTable.calculateData()` metotunu bir kez çağırın.
3. Bölgeleri `Q2` sütununun değerlerine göre sıralamak için `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` metotunu çağırın.
4. `pivotTable.calculateData()` metotunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki düzeni üretir.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Bir sütun alanı da aynı şekilde sıralanır; ancak bu durumda seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunudur ve `West` satırı `4` numaralı satır olduğundan `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40` ve `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralama `Q1` değerini `Q2` değerinden önce yerleştirir.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.getSortSetting()`, şu anda alana uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak döndürür. Metotları, alanın nasıl sıraladığını bildirir:
- `getSortType()` sıralama yönünü döndürür: `SortOrder.ASCENDING` için `0`, `SortOrder.DESCENDING` için `1` ve öğeleri kaynak sırasında tutan `SortOrder.NATURAL` için `2`. Yeni bir alan `2` bildirir.
- `isSortByLabels()`, öğeler etiketlerine göre sıralanıyorsa `true` döndürür.
- `getSortBy()`, öğeleri sıralayan veri alanının sıfır tabanlı indeksini döndürür veya alan etiketlere göre sıralanıyorsa `-1` döndürür.
- `getCell()`, seçili değer sütununu veya satırını belirten hücrenin adını döndürür veya etikete göre ve genel toplama göre sıralamalarda `null` döndürür.
- `getLineTypeSortedBy()`, öğeler genel toplamlara göre sıralandığında `2` (`PivotLineType.GRAND_TOTAL`), seçili bir satıra veya sütuna göre sıralandığında ise `0` (`PivotLineType.REGULAR`) döndürür. Etikete göre sıralama da `2` bildirdiğinden, modları ayırt etmek için `isSortByLabels()` metotu kullanılmalıdır.
- `isSimpleSort()` yeni bir alan için `true` döndürür ve `sortBy` metotları uygulandıktan sonra da `true` olarak kalır.
Yapılandırma, özet tablosuyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerini Ayrık Gruplandırma](/cells/tr/nodejs-java/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Sonucu Gösterme veya Filtreleme](/cells/tr/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}