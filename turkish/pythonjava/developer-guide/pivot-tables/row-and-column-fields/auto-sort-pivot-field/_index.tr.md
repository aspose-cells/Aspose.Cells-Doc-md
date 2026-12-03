---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir alanı etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve Aspose.Cells for Python via Java ile otomatik sıralama ayarlarını nasıl okuyacağınızı öğrenin.
keywords: Aspose.Cells, Python via Java, özet tablo, otomatik sıralama, PivotField, sortBy, SortOrderType, getSortSetting, genel toplam, Python, Excel özet tablo
type: docs
weight: 110
url: /tr/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir özet tablo alanı öğelerini kaynak sırasında korur. Aspose.Cells, `PivotField.sortBy` metotları aracılığıyla bir özet tablo alanının öğelerini otomatik olarak sıralayabilir. Bu metotlar, bir Excel özet tablosundaki **AutoSort** seçeneklerine karşılık gelir:
- `PivotField.sortBy(SortOrderType)`, öğeleri etiketlerine göre sıralar. Bu işlem etikete göre sıralamadır.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. `cellName` argümanı olarak `None` iletildiğinde öğeler genel toplamlara göre sıralanır. Alternatif olarak, değer sütunu veya değer satırı içindeki bir hücrenin adını ileterek öğeleri yalnızca seçili sütuna veya satıra göre sıralayabilirsiniz.
- `PivotField.getSortSetting()`, uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak okur.
`fieldSortedBy` argümanı, öğeleri sıralamak için değerleri kullanılan veri alanının sıfırdan başlayan indeksidir. Dolayısıyla `0` veri alanı bölgesindeki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrderType`, `ASCENDING`, `DESCENDING` ve `NATURAL` değerlerini sunar; `NATURAL`, öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo alanının yeni öğe sırasını yansıtması için `PivotTable.calculateData()` çağırın. Alanın kendi `PivotField.getPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablo alanının görüntülenen hücrelerini okur.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` ve `PivotField.getNonAutoSortDefault()` kullanımdan kaldırılmıştır. İki argümanlı `sortBy(SortOrderType, int)` aşırı yüklemesi ve dört argümanlı `sortBy(SortOrderType, int, PivotLineType, String)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine bir argümanlı ve üç argümanlı `sortBy` metotlarını `PivotField.getSortSetting()` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu taramak zordur. Satır alanını etikete göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra sağlar.
- En güçlü performansı gösteren öğelerin başta yer aldığı bir satış raporu daha kolay yorumlanır. Bir satır alanını bir veri alanının genel toplamlarına göre azalan düzende sıralamak en yüksek toplamı üste taşır.
- Bir özet tabloda alan, sütun alanına yerleştirildiğinde, öğe sıralaması genellikle yalnızca tek bir satırla ilgilidir. Örneğin, sıralama tek bir çeyreğin veya tek bir bölgenin değerlerine dayanabilir. Seçili bir satıra veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, bir sıralamayı yeniden uygulamadan `PivotField.getSortSetting()` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.sortBy(SortOrderType)`, bir özet tablo alanının öğelerini etiketlerine göre sıralar. Bir satır alanına uygulandığında, `PivotTable.calculateData()` çağrıldıktan sonra satır etiketleri artan alfabetik sırada görünür.
Örnek veri, alfabetik olmayan bir kaynak sırasında üç bölge içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için aşağıdaki sırayı kullanın:
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` ile örnek özet tabloyu oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına, `sales` alanını veri alanına ekleyin.
3. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.sortBy(SortOrderType.ASCENDING)` çağrısını yapın.
5. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sırasındaki `West`, `East`, `North` düzeninden aşağıda gösterilen alfabetik düzene yeniden sıralanır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Alan zaten bir değere dayalı otomatik sıralama yapılandırması içeriyorsa, tek argümanlı `sortBy(SortOrderType)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı yeniden etikete göre sıralamaya geçirmez. Etkin modu doğrulamak için `PivotField.getSortSetting().isSortByLabels()` çağrısını yapın.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)`, bir özet tablo alanının öğelerini etiketleri yerine bir veri alanının değerlerine göre sıralar. `cellName` `None` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veride bölge toplamları `West` için `60`, `East` için `70` ve `North` için `80` olur. Bu nedenle genel toplamlara göre azalan sıralama `North` öğesini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanını satır alanı bölgesine ekleyerek ve `sales` alanını tek veri alanı olarak kullanarak aynı örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` çağrısını yapın; böylece `0` indisindeki veri alanının genel toplamlarına göre bölgeler sıralanır.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` düzeninden aşağıdaki sıralamaya yeniden sıralanır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç argümanlı aşırı yükleme, `cellName` belirli bir sütun veya satır içindeki bir hücreyi gösterdiğinde öğeleri seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir. Bu hücre gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olabilir; Aspose.Cells hücreyi ait olduğu sütuna çözümler. Sütun alanı için bir değer satırında da aynı durum geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo alanının dışındaki bir hücre, `IllegalArgumentException` istisnası oluşturur.
Bu örnekte `quarter` alanı sütun alanına yerleştirilir. Görüntülenen özet tablo `E2` hücresinde başlar; bu nedenle çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` arasındaki satırlarda yer alır ve genel toplam satırı `7` satırıdır. `G` sütunu `Q2` değerlerini içerir; dolayısıyla `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanını satır alanına, `quarter` alanını sütun alanına ve `sales` alanını veri alanına ekleyerek örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` çağrısını yapın; böylece bölgeler `Q2` sütununun değerlerine göre sıralanır.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki sırayı oluşturur.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Bir sütun alanı da aynı şekilde sıralanır; ancak seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunu, `West` satırı ise `4` satırıdır; bu nedenle `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralama `Q1` öğesini `Q2` öğesinden önce yerleştirir.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.getSortSetting()`, alana şu anda uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın nasıl sıralandığını bildirir:
- `getSortType()`, `SortOrderType` yönünü, örneğin `ASCENDING` veya `DESCENDING` değerini döndürür. Yeni bir alan, öğeleri kaynak sırasında tutan `NATURAL` değerini bildirir.
- `isSortByLabels()`, öğeler etiketlerine göre sıralandığında `True` döndürür.
- `getSortBy()`, öğeleri sıralamak için kullanılan veri alanının sıfırdan başlayan indeksini döndürür; alan etiketlere göre sıralanıyorsa `-1` döndürür.
- `getCell()`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etikete göre ve genel toplama göre sıralamalarda `None` döndürür.
- `getLineTypeSortedBy()`, öğeler genel toplamlara göre sıralandığında `PivotLineType.GRAND_TOTAL`, seçili bir satır veya sütuna göre sıralandığında `PivotLineType.REGULAR` döndürür. Etikete göre sıralama da `PivotLineType.GRAND_TOTAL` bildirdiğinden, modları birbirinden ayıran üye `isSortByLabels()` olur.
- `isSimpleSort()`, yeni bir alanda `True` döndürür ve `sortBy` metotları uygulandıktan sonra da `True` kalır.
Bu yapılandırma özet tabloyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablo Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/python-java/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Sonucu Gösterme veya Filtreleme](/cells/tr/python-java/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}