---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Bir Excel özet tablosundaki pivot alanını etiketlerine, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve otomatik sıralama ayarlarını Aspose.Cells for Python via .NET ile nasıl geri okuyacağınızı öğrenin.
keywords: Aspose.Cells, Python via .NET, özet tablo, otomatik sıralama, PivotField, sort_by, SortOrder, sort_setting, genel toplam, Python, Excel özet tablosu
type: docs
weight: 110
url: /tr/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında tutar. Aspose.Cells, `PivotField.sort_by` metotları aracılığıyla bir pivot alanının öğelerini otomatik olarak sıralayabilir. Bu metotlar, Excel özet tablosundaki **AutoSort** seçeneklerine karşılık gelir:
- `PivotField.sort_by(SortOrder)`, öğeleri etiketlerine göre sıralar; bu işlem etikete göre sıralamadır.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)`, öğeleri bir veri alanının değerlerine göre sıralar. Öğeleri genel toplamlara göre sıralamak için `cell_name` argümanına `None` iletin veya yalnızca seçili sütuna ya da satıra göre sıralamak için değer sütunu veya değer satırı içindeki hücrenin adını iletin.
- `PivotField.sort_setting`, uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak geri okur.
`field_sorted_by` argümanı, öğelerin sıralanmasında kullanılan veri alanının sıfırdan başlayan dizinidir. Dolayısıyla `0` veri bölgesindeki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrder`, `ASCENDING`, `DESCENDING` ve `NATURAL` sıralama seçeneklerini sunar; `NATURAL`, öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo alanının yeni öğe sırasını yansıtması için `pivot_table.calculate_data()` çağırın. Alanın kendisine ait `pivot_field.pivot_items` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örneklerde özet tablo alanının görüntülenen hücreleri okunur.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` ve `PivotField.non_auto_sort_default` kullanımdan kaldırılmıştır. İki argümanlı `sort_by(SortOrder, int)` aşırı yüklemesi ve dört argümanlı `sort_by(SortOrder, int, PivotLineType, str)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine tek argümanlı ve üç argümanlı `sort_by` metotlarını `PivotField.sort_setting` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu incelemek zordur. Satır alanını etikete göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir düzen sağlar.
- En iyi performans gösteren öğeler başta geldiğinde satış raporu daha kolay okunur. Bir satır alanını bir veri alanının genel toplamlarına göre azalan sırada sıralamak, en yüksek toplamı üste taşır.
- Bir özet tablo bir alanı sütun bölgesine yerleştirdiğinde, önemli sıralama çoğu zaman yalnızca tek bir satırla ilgilidir; örneğin tek bir çeyreğin veya bölgenin değerleri sıralanabilir. Seçili bir satır veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `PivotField.sort_setting` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.sort_by(SortOrder)`, bir pivot alanının öğelerini etiketlerine göre sıralar. Bu metot bir satır alanına uygulandığında, `pivot_table.calculate_data()` çağrıldıktan sonra satır etiketleri alfabetik olarak artan sırada görünür.
Örnek veri, kaynak sırası alfabetik olmayan üç bölge içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için şu sırayı kullanın:
1. Örnek özet tabloyu `worksheet.pivot_tables.add("=A1:C7", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır bölgesine ve `sales` alanını veri bölgesine ekleyin.
3. Özet tablo gövdesinin oluşması için `pivot_table.calculate_data()` metodunu bir kez çağırın.
4. Satır alanı için `region_field.sort_by(SortOrder.ASCENDING)` çağırın.
5. `pivot_table.calculate_data()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sırasındaki `West`, `East`, `North` düzeninden aşağıdaki alfabetik düzene geçer.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırması taşıyorsa, tek argümanlı `sort_by(SortOrder)` çağrısı yalnızca söz konusu yapılandırmanın yönünü değiştirir; alanı etikete göre sıralamaya geri döndürmez. Hangi modun etkin olduğunu doğrulamak için `PivotField.sort_setting.is_sort_by_labels` üyesini kontrol edin.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)`, bir pivot alanının öğelerini bir veri alanının değerlerine göre sıralar; etiketlerine göre sıralamaz. `cell_name` değeri `None` olduğunda, öğeler `field_sorted_by` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veri, `West` için `60`, `East` için `70` ve `North` için `80` olan bölge toplamlarını oluşturur. Bu nedenle genel toplamlara göre azalan sıralama, `North` etiketini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için şu sırayı kullanın:
1. Aynı örnek özet tabloyu `region` alanı satır bölgesinde, `sales` ise tek veri alanı olacak şekilde oluşturun.
2. Özet tablo gövdesinin oluşması için `pivot_table.calculate_data()` metodunu bir kez çağırın.
3. `region_field.sort_by(SortOrder.DESCENDING, 0, None)` çağırın; böylece `0` dizinindeki veri alanının genel toplamlarına göre bölgeler sıralanır.
4. `pivot_table.calculate_data()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` düzeninden aşağıdaki sıralamaya geçer.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç argümanlı aşırı yükleme, `cell_name` belirli bir sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri bu seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir; bunlar gövde hücresi, genel toplam hücresi ya da sütun başlığı hücresi olabilir. Aspose.Cells hücreyi ilgili sütuna çözdüğü için benzer şekilde, bir sütun alanı için değer satırındaki herhangi bir hücre de kullanılabilir. Örneklerde genel toplam hücresi kullanılır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo alanının dışındaki bir hücre, `ArgumentOutOfRangeException` istisnası oluşturur.
Bu örnekte `quarter` alanı sütun bölgesine yerleştirilir. Görüntülenen özet tablo `E2` hücresinden başlar; dolayısıyla çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` arasında yer alır ve genel toplam satırı `7` satırıdır. `G` sütunu `Q2` değerlerini içerir; bu nedenle `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için şu sırayı kullanın:
1. `region` alanını satır bölgesine, `quarter` alanını sütun bölgesine ve `sales` alanını veri bölgesine yerleştirerek örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivot_table.calculate_data()` metodunu bir kez çağırın.
3. `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` çağırarak bölgeleri `Q2` sütununun değerlerine göre sıralayın.
4. `pivot_table.calculate_data()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki düzeni oluşturur.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Bir sütun alanı da aynı şekilde sıralanır; ancak bu durumda seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunudur ve `West` satırı `4` satırıdır; bu nedenle `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunur; bu satıra göre azalan sıralama `Q1` etiketini `Q2` etiketinden önce getirir.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.sort_setting`, alana hâlihazırda uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın sıralama davranışını bildirir:
- `sort_type`, `SortOrder` yönünü, örneğin `SortOrder.ASCENDING` veya `SortOrder.DESCENDING` değerini döndürür. Yeni bir alan, öğeleri kaynak sırasında tutan `SortOrder.NATURAL` değerini bildirir.
- `is_sort_by_labels`, öğeler etiketlerine göre sıralandığında `True` döndürür.
- `sort_by`, öğeleri sıralayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlere göre sıralanıyorsa `-1` döndürür.
- `cell`, seçili değer sütununu veya değer satırını belirleyen hücrenin adını döndürür; etikete göre veya genel toplama göre sıralama modlarında `None` döndürür.
- `line_type_sorted_by`, öğeler genel toplamlara göre sıralandığında `PivotLineType.GRAND_TOTAL`, seçili bir satır veya sütuna göre sıralandığında `PivotLineType.REGULAR` döndürür. Etikete göre sıralama da `PivotLineType.GRAND_TOTAL` bildirdiği için, modları ayırt etmek amacıyla `is_sort_by_labels` üyesi kullanılmalıdır.
- `is_simple_sort`, yeni bir alanda `True` döndürür ve `sort_by` metotları uygulandıktan sonra da `True` kalır.
Bu enum değerli üyeler yazdırıldığında tamsayı değerleri olarak görünür: `SortOrder.ASCENDING` için `0`, `SortOrder.DESCENDING` için `1`, `SortOrder.NATURAL` için `2`, `PivotLineType.REGULAR` için `0`, `PivotLineType.SUBTOTAL` için `1` ve `PivotLineType.GRAND_TOTAL` için `2`. Aşağıdaki örnekteki yazdırılan sayılar bu sabitlere karşılık gelir.
Yapılandırma, özet tabloyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/python-net/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Öğeyi Göster veya Filtrele](/cells/tr/python-net/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}