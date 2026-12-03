---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir pivot alanını etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve otomatik sıralama ayarlarını Aspose.Cells for Java ile nasıl okuyacağınızı öğrenin.
keywords: Aspose.Cells, Java, özet tablo, otomatik sıralama, PivotField, sortBy, SortOrder, SortSetting, genel toplam, Excel özet tablosu
type: docs
weight: 110
url: /tr/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasına göre tutar. Aspose.Cells, bir pivot alanının öğelerini `PivotField.sortBy` metotları aracılığıyla otomatik olarak sıralayabilir; bu metotlar, Excel özet tablosunun **AutoSort** seçeneklerine karşılık gelir:
- `PivotField.sortBy(SortOrder)`, öğeleri başlıklarına göre sıralar; bu, etiket sıralamasıdır.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. Öğeleri genel toplamlara göre sıralamak için `cellName` bağımsız değişkenine `null` geçirin; öğeleri yalnızca seçili sütuna veya satıra göre sıralamak içinse değer sütunu ya da değer satırı içindeki hücre adını geçirin.
- `PivotField.getSortSetting()`, uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür.
`fieldSortedBy` bağımsız değişkeni, öğelerin değerlerine göre sıralanmasını sağlayan veri alanının sıfırdan başlayan dizinidir; `0` veri alanındaki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrder`, `ASCENDING`, `DESCENDING` ve `NATURAL` değerlerini sunar; `NATURAL`, öğeleri kaynak sırasına göre tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo alanının yeni öğe sırasını yansıtması için `PivotTable.calculateData()` çağırın. İlgili pivot alanının `PivotField.getPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablo alanında oluşturulan hücreleri okur.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` ve `PivotField.getNonAutoSortDefault()` kullanımdan kaldırılmıştır. `sortBy(SortOrder, int)` iki bağımsız değişkenli aşırı yüklemesi ile `sortBy(SortOrder, int, PivotLineType, String)` dört bağımsız değişkenli aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine, tek ve üç bağımsız değişkenli `sortBy` metotlarını `PivotField.getSortSetting()` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasına göre listeleyen bir özet tabloyu incelemek zordur. Satır alanını etikete göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra sağlar.
- En güçlü sonuçları üreten kayıtların başta yer aldığı bir satış raporu daha kolay okunur. Bir satır alanını, veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı en üste taşır.
- Bir özet tablo bir alanı sütun alanına yerleştirdiğinde, aranan sıralama genellikle yalnızca tek bir satırla ilgilidir; örneğin tek bir çeyreğin veya tek bir bölgenin değerlerine göre sıralama yapılabilir. Seçili bir satır veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan mevcut otomatik sıralama yapılandırmasını `PivotField.getSortSetting()` ile doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.sortBy(SortOrder)`, bir pivot alanının öğelerini başlıklarına göre sıralar. Bir satır alanına uygulandığında, `PivotTable.calculateData()` çağrıldıktan sonra satır etiketleri alfabetik olarak artan düzende görünür.
Örnek veri, kaynak sırası alfabetik olmayan üç bölge içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için aşağıdaki sırayı kullanın:
1. Örnek özet tabloyu `worksheet.getPivotTables().add("=A1:C7", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına ve `sales` alanını veri alanına ekleyin.
3. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.sortBy(SortOrder.ASCENDING)` çağırın.
5. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` kaynak sırasından aşağıdaki alfabetik sıraya geçer.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırması içeriyorsa, tek bağımsız değişkenli `sortBy(SortOrder)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı etiket sıralamasına geri almaz. Etkin modu doğrulamak için `PivotField.getSortSetting().getIsSortByLabels()` metodunu kontrol edin.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)`, bir pivot alanının öğelerini başlıkları yerine bir veri alanının değerlerine göre sıralar. `cellName` `null` olduğunda, öğeler `fieldSortedBy` ile belirlenen veri alanının genel toplamlarına göre sıralanır.
Örnek veride bölge toplamları `West` için `60`, `East` için `70` ve `North` için `80` olur. Bu nedenle genel toplamlara göre azalan sıralama, `North` bölgesini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanının satır alanında, `sales` alanının ise tek veri alanı olarak bulunduğu aynı örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. `regionField.sortBy(SortOrder.DESCENDING, 0, null)` çağırarak bölgeleri `0` dizinindeki veri alanının genel toplamlarına göre sıralayın.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` sırasından aşağıdaki sıralamaya geçer.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç bağımsız değişkenli aşırı yükleme, `cellName` belirli bir sütun veya satır içindeki bir hücreyi belirttiğinde, öğeleri bu seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre çalışır; bu hücre gövde hücresi, genel toplam hücresi ya da sütun başlığı hücresi olabilir, çünkü Aspose.Cells hücreyi ilgili sütuna çözer. Sütun alanı için değer satırında da aynı durum geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo alanının dışındaki bir hücre, `IllegalArgumentException` fırlatır.
Örnek veri şimdi `quarter` alanını sütun alanına yerleştirir. Görüntülenen özet tablo `E2` hücresinden başlar; dolayısıyla çeyrek başlıkları 3. satırda, bölge satırları 4. ila 6. satırlarda bulunur ve genel toplam satırı 7. satırdadır. `G` sütunu `Q2` değerlerini içerir ve bu nedenle `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanının satır alanında, `quarter` alanının sütun alanında ve `sales` alanının veri alanında bulunduğu örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` çağırarak bölgeleri `Q2` sütununun değerlerine göre sıralayın.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki sırayı oluşturur.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Bir sütun alanı da aynı şekilde sıralanır; ancak seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunudur; `West` satırı ise `4` olduğundan `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralama `Q1` çeyreğini `Q2` çeyreğinden önce yerleştirir.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.getSortSetting()`, alana şu anda uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın sıralama biçimini belirtir:
- `getSortType()`, `SortOrder` yönünü, örneğin `ASCENDING` veya `DESCENDING` değerini döndürür. Yeni bir alan, öğeleri kaynak sırasına göre tutan `NATURAL` değerini bildirir.
- `isSortByLabels()`, öğeler başlıklarına göre sıralandığında `true` döndürür.
- `getSortBy()`, öğelerin değerlerine göre sıralanmasını sağlayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlere göre sıralandığında ise `-1` değerini döndürür.
- `getCell()`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etiket sıralamalarında ve genel toplam sıralamalarında `null` değerini döndürür.
- `getLineTypeSortedBy()`, öğeler genel toplamlara göre sıralandığında `GRAND_TOTAL`, seçili bir satır veya sütuna göre sıralandığında `REGULAR` değerini döndürür. Etiket sıralaması da `GRAND_TOTAL` bildirdiğinden, modları birbirinden ayırt eden üye `getIsSortByLabels()` olur.
- `isSimpleSort()`, yeni bir alanda `true` döndürür ve `sortBy` metotları uygulandıktan sonra da `true` kalır.
Java'da enum değeri döndüren erişim metotları, ilgili tamsayı sabitlerini döndürür: `SortOrder.ASCENDING` için `0`, `DESCENDING` için `1`, `NATURAL` için `2`; ayrıca `PivotLineType.REGULAR` için `0`, `SUBTOTAL` için `1`, `GRAND_TOTAL` için `2`. Aşağıdaki örnekte yazdırılan sayılar bu sabitlere karşılık gelir.
Yapılandırma, özet tabloyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendikten sonra da korunur.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerini Ayrık Gruplandırma](/cells/tr/java/discrete-group-pivot-fields/)
- [Özet Tabloda İlk 10 Sonucu Göster veya Filtrele](/cells/tr/java/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}