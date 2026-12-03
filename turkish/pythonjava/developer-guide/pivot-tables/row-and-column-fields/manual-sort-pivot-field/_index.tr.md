---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for Python via Java'da PivotTable alanı öğelerini göreli hareketler, mutlak konumlar, öğe takasları ve üst düğüm hareketleri kullanarak manuel olarak sıralayın.
keywords: Aspose.Cells, Python via Java, Pivot Tablosu, Pivot Alanı, manuel sıralama, Pivot Öğeleri, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /tr/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini istediği konuma sürüklemesine izin verir. Görüntülenen özel sıra, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for Python via Java 26.11, manuel öğe sırası oluşturmak için birkaç güncel API sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreli bir konum sayısı kadar yukarı ya da aşağı taşır.
- `PivotItem.getPosition()` bir öğenin alanı içindeki sıfır-tabanlı konumunu alır; `PivotItem.setPosition(int)` konumu ayarlar.
- `PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi mevcut konumlarında birbirleriyle değiştirir.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` birden fazla alan satır veya sütun bölgesinde iç içe olduğunda bir öğeyi üst düğüm içinde taşır.
Alan öğelerine, alanın `getPivotItems()` koleksiyonu üzerinden erişilir. Örneğin, `product_field.getPivotItems().get("cherry")` **product** alanının **cherry** öğesini döndürür.
Manuel bir sıra, alan otomatik olarak sıralanmadığı sürece uygulanır. Öğe sırasını değiştirmek özet tablonun öğe koleksiyonunu günceller. Görüntülenen özet tablo satırları, `pivot_table.calculateData()` çağrıldıktan sonra yeni sırayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler eski ve yeni kodda kullanılmamalıdır:
- `PivotItem.getPositionInSameParentNode()` eski olmuştur. Bir öğeyi üst düğüm içinde taşımak için `pivot_table.moveItem(PivotFieldType, list, boolean, int)` kullanın.
- `PivotItem.move(int offset, boolean isSameParent)` eski olmuştur. Diğer tüm hareketler için tek-parametreli `PivotItem.move(int)` ve üst düğüm içinde hareketler için `pivot_table.moveItem(...)` kullanın.
- `PivotItem.getIndex()` eski olmuştur. `PivotItem.getPosition()` / `PivotItem.setPosition(int)` kullanın.
- `PivotItemCollection.changeitemsOrder(int, int)` eski olmuştur. `PivotItemCollection.swapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi alfabetik ya da kaynak veri sırası olmayan bir iş sırasında en iyi okunur.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket sırasını takip etmelidir.
- Sadece bir öğe yanlış konumda olduğunda, örneğin yeni bir öğe en üstte ya da en altta olmalıysa, o öğeyi taşımak tüm alanı sıralamaktan daha verimlidir.
- Satır bölgesinde iki alan iç içe olduğunda, iç alanın öğelerinin dış grubun bir birimi içinde farklı bir sıraya ihtiyaçı olabilir.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin konumunu mevcut konumuna göre değiştirir:
- Negatif bir ofset öğeyi yukarı taşır.
- Pozitif bir ofset öğeyi aşağı taşır.
- `0` ofset öğeyi aynı konumda tutar.
- Bir ofset öğeyi ilk ya da son konumun ötesine taşıyacaksa, öğe sınırda durur ve istisna atılmaz.
Tüm örnekler aşağıdaki kaynak veriyi kullanır. Her örnek, `jpype` ve `asposecells` kütüphanelerini içe aktarır, `asposecells.api` sınıflarını çeker, kaynak veriyi yeniden oluşturur, kendi çalışma kitabını ve özet tabloyu yaratır ve başka bir örneğe bağımlı değildir.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Göreli ofsetle öğeleri taşımak için aşağıdaki adımları izleyin:
1. Ortak örnek verileriyle `A1:C6` hücrelerini dolduran bir çalışma kitabı oluşturun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak özet tabloyu doğrudan oluşturun.
3. `addFieldToArea` kullanarak `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından `pivot_table.calculateData()` çağırın.
4. `pivot_table.getRowFields().get(0)` ile `product` alanını elde edin.
5. **cherry** öğesini üstteki konuma taşımak için `product_field.getPivotItems().get("cherry").move(-4)` çağırın.
6. **banana** öğesini iki konum aşağıya taşımak için `product_field.getPivotItems().get("banana").move(2)` çağırın.
7. `pivot_table.calculateData()` tekrar çağırın ve özet tablo aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `product_field.getPivotItems().get("banana").getPosition()` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. **banana** öğesinin sıfır-tabanlı konumu `4` dır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.getPosition()` bir öğenin alanındaki sıfır-tabanlı konumunu okur ve `PivotItem.setPosition(int)` bu konumu yazar. Konum ayarı, öğeyi belirtilen konuma taşır; eski ve yeni konumlar arasındaki öğeler bir konum kaydırılır.
`0` dan küçük bir değer ilk konum olarak, geçerli son konumun ötesindeki bir değer ise son konum olarak değerlendirilir.
`PivotField.getItems()` öğe başlıklarını mevcut sırada liste verir. `PivotField.getOriginalItems()` kaynak veri sırasını korur, böylece mevcut ve özgün diziler karşılaştırılabilir.
Mutlak öğe konumlarını ayarlamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek verileriyle doldurun ve özet tabloyu yaratın.
2. `addFieldToArea` kullanarak `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından özet tabloyu hesaplayın.
3. `product` alanını ve **cherry** öğesini alın.
4. **cherry** öğesinin başlangıç konumunu okuyun ve yazdırın; bu değer `4`tür.
5. `cherry.setPosition(0)` ile **cherry** öğesini ilk konuma taşıyın.
6. `product_field.getPivotItems().get("apple").setPosition(4)` ile **apple** öğesini son konuma taşıyın.
7. `pivot_table.calculateData()` çağırın.
8. Mevcut öğe sırasını ve özgün kaynak sırasını yazdırın.
9. **cherry** öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple` şeklindedir. Özgün kaynak sırası `apple banana carrot potato cherry` olarak kalır ve **cherry** öğesinin son konumu `0` dır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi tek bir çağrıda değiştirir. Bu, `swapItem` metodunun tek aşırı yüklemesidir.
Her iki argüman da alanın mevcut sırasındaki sıfır-tabanlı konumlardır; özgün kaynak verideki indeksleri temsil etmezler. Koleksiyon dışı bir indeks `java.lang.IndexOutOfBoundsException` oluşturur. Aynı indeks iki kez verilirse sıra değişmez.
PivotTablo öğelerini takaslamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek verileriyle doldurun ve `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyerek özet tabloyu yaratın.
2. Özet tabloyu hesaplayın ve `product_field.getPivotItems()` koleksiyonunu bir `PivotItemCollection` olarak alın.
3. `product_field.getPivotItems().swapItem(0, 4)` ile konum `0` ve `4` öğelerini takaslayın.
4. `product_field.getPivotItems().swapItem(1, 3)` ile konum `1` ve `3` öğelerini takaslayın.
5. `pivot_table.calculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple` şeklindedir.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden fazla alan iç içe olduğunda, iç alanın her öğesi, üzerinde görüntülenen üst öğeye aittir. `PivotItem.move` ve `PivotItem.setPosition` konumları, üst düğüm ne olursa olsun alanın tüm öğeleri arasında sayar. Bu nedenle, `1` göreli ofset başka bir düğümün öğelerini atlayabilir.
`pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` metodu bir üst düğüm içinde öğeleri sıralamak için kullanılır:
- `region` alan bölgesini tanımlar; `PivotFieldType.ROW` veya `PivotFieldType.COLUMN` olabilir.
- `nodes` dış öğeden taşınan öğeye kadar olan öğe başlıkları yolunu belirtir.
- `fruit`, `cherry` gibi bir yol, **cherry** öğesini **fruit** düğümü içinde tanımlar.
- Tek bir başlık içeren bir yol, dış alanın bir öğesini adresler.
- `absolute` **true** olduğunda, `offset` düğüm içindeki hedef konumu gösterir: `0` ilk konum, negatif değer son konum, son konumun ötesi ise son konumda durur.
- `absolute` **false** olduğunda, `offset` göreli konum sayısıdır. Negatif değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden çıkmaz.
- Ofset ya da hedef konum ilk ya da son kardeşin ötesine giderse sınırda durur.
- Belirtilen alanın bir öğesini tanımlamayan bir yol verilirse, sıra değişmez.
`pivot_table.moveItem` bu metodun tek aşırı yüklemesidir.
İç içe satır-alan düğümleri içinde öğeleri yeniden sıralamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun ve `A1:C6` aralığını ortak örnek verilerle doldurun.
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` ile özet tabloyu oluşturun.
3. `addFieldToArea` kullanarak önce `category`, ardından `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin.
4. `pivot_table.calculateData()` çağırın.
5. `pivot_table.moveItem(PPivotFieldType.ROW, ["fruit", "cherry"], True, 0)` ile **cherry** öğesini **fruit** düğümünün içinde ilk konuma taşıyın.
6. `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` ile **potato** öğesini **vegetable** düğümünde bir konum yukarı taşıyın.
7. `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)` ile **vegetable** dış düğümünü en üste taşıyın.
8. `pivot_table.calculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. Bu çalışma kitabını `Workbook("outputManualSortInNode.xlsx")` ile yeniden yükleyin.
12. Yeniden yüklenen özet tabloyu alın, `calculateData()` çağırın, etiketleri tekrar okuyun ve manuel sıralamanın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yükleme öncesi ve sonrası görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Manuel bir sıra, alan otomatik olarak sıralanmadığı sürece uygulanır. `PivotField.sortBy(SortOrder.ASCENDING)` veya `PivotField.sortBy(SortOrder.DESCENDING)` çağrıları manuel sıralamayı geçersiz kılar. `PivotField.sortBy(SortOrder.NATURAL)` çağrısı manuel sıralamaya geri döner.
Sütun alanları da satır alanları gibi aynı `pivot_table.moveItem` çağrılarını kullanır. Örneğin, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` **Q2** öğesini bir önceki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/python-java/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/python-java/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}