---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for Python via .NET kullanarak PivotTable alanı öğelerini göreli hareketler, mutlak konumlar, öğe takasları ve üst düğüm hareketleriyle manuel olarak sıralayın.
keywords: Aspose.Cells, Python via .NET, pivot tablosu, pivot alanı, manuel sıralama, pivot öğeleri, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /tr/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini istediği konuma sürüklemesine izin verir. Görüntülenen özel sıralama, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for Python via .NET 26.11, manuel öğe sıralaması oluşturmak için birkaç güncel API sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreli pozisyon sayısına göre yukarı ya da aşağı hareket ettirir.
- `PivotItem.position` bir öğenin alanı içindeki sıfır-tabanlı konumunu alır veya ayarlar.
- `PivotItemCollection.swap_item(int index1, int index2)` iki öğeyi mevcut konumlarında değiştirir.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` satır veya sütun alanında birden fazla alan iç içe olduğunda, öğeyi üst düğüm içinde hareket ettirir.
Alan öğelerine, alanın `pivot_items` koleksiyonu üzerinden erişilir. Örneğin, `product_field.pivot_items.get("cherry")` **product** alanının **cherry** öğesini döndürür.
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerli olur. Öğenin konumunun değiştirilmesi PivotTable'ın öğe koleksiyonunu günceller. `pivot_table.calculate_data()` çağrıldıktan sonra görüntülenen PivotTable satırları yeni sıralamayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler eski olup yeni kod için kullanılmamalıdır:
- `PivotItem.position_in_same_parent_node` artık kullanılmamaktadır. Bir öğeyi üst düğüm içinde hareket ettirmek için `PivotTable.move_item(PivotFieldType, list, bool, int)` kullanın.
- `PivotItem.move(int offset, bool is_same_parent)` artık kullanılmamaktadır. Diğer taşımalarda tek parametreli `PivotItem.move(int)` ve üst düğüm içindeki taşımalarda `PivotTable.move_item(...)` kullanın.
- `PivotItem.index` artık kullanılmamaktadır. `PivotItem.position` kullanın.
- `PivotItemCollection.changeitems_order(int, int)` artık kullanılmamaktadır. `PivotItemCollection.swap_item` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum ya da öncelik alanı, **Yüksek, Orta, Düşük** gibi alfabeye göre ya da kaynak veri sırasına göre olmayan iş sırası gerektirir.
- Bir rapor, satış bölgeleri ya da mali yıl sırasındaki aylar gibi sabit bir şirket sırasını izlemelidir.
- Sadece bir öğe yanlış konumda olduğunda, örneğin yeni bir öğe en başta ya da sonda yer almalıysa, tüm alanı sıralamaktan çok bu öğeyi taşımak daha verimlidir.
- Satır bölgesinde iki alan iç içe olduğunda, iç alanın öğeleri dış gruplardan birinin içinde farklı bir sıralamaya ihtiyaç duyar.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin mevcut konumuna göre konumunu değiştirir:
- Negatif bir ofset öğeyi yukarı taşır.
- Pozitif bir ofset öğeyi aşağı taşır.
- `0` ofseti öğeyi mevcut konumunda tutar.
- Bir ofset öğeyi ilk ya da son konumun ötesine taşıyacaksa, öğe sınırda durur ve bir istisna atmaz.
Tüm örnekler aşağıdaki ortak kaynak veriyi kullanır. Her örnek, `aspose.cells` ve `aspose.cells.pivot` modüllerini içe aktarır, kaynak veriyi yeniden oluşturur, kendi çalışma kitabını ve PivotTable'ını oluşturur ve başka bir örneğe bağımlı değildir.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Aşağıdaki adımları izleyerek öğeleri göreli ofset ile taşıyabilirsiniz:
1. Ortak örnek verilerle `A1:C6` hücre aralığını dolduran bir çalışma kitabı oluşturun.
2. `worksheet.pivot_tables.add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak PivotTable'ı doğrudan oluşturun.
3. `add_field_to_area` kullanarak `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından `pivot_table.calculate_data()` çağırın.
4. `pivot_table.row_fields[0]` aracılığıyla `product` alanını elde edin.
5. **cherry** öğesini en üste taşımak için `product_field.pivot_items.get("cherry").move(-4)` kodunu çalıştırın.
6. **banana** öğesini iki konum aşağı taşımak için `product_field.pivot_items.get("banana").move(2)` kodunu çalıştırın.
7. Tekrar `pivot_table.calculate_data()` çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `product_field.pivot_items.get("banana").position` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. **banana** öğesinin sıfır-tabanlı konumu `4`’tür.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.position` bir öğenin alanındaki tüm öğeler arasındaki konumunu temsil eden sıfır-tabanlı, alıcı/ayarlayıcı tamsayı özelliğidir. Bir konum atandığında öğe o konuma taşınır ve eski ve yeni konumları arasındaki öğeler bir konum kaydırılır.
`0`’dan düşük bir değer ilk konum olarak değerlendirilir. Geçerli son konumun ötesindeki bir değer ise son konum olarak kabul edilir.
`PivotField.items` mevcut sıralamadaki öğe başlıklarını listeler. `PivotField.original_items` kaynak veri sırasını korur, böylece mevcut ve orijinal diziler karşılaştırılabilir.
Aşağıdaki adımları izleyerek mutlak öğe konumlarını ayarlayabilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek verileri doldurun ve PivotTable'ı oluşturun.
2. `add_field_to_area` ile `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin ve ardından PivotTable'ı hesaplayın.
3. `product` alanını ve **cherry** öğesini alın.
4. **cherry** öğesinin başlangıç konumunu okuyun ve yazdırın; bu konum `4`’tür.
5. `cherry.position = 0` atamasını yapın.
6. `product_field.pivot_items.get("apple").position = 4` atamasını yapın.
7. `pivot_table.calculate_data()` çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. **cherry** öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple` şeklindedir. Orijinal kaynak sırası `apple banana carrot potato cherry` olarak kalır ve **cherry** öğesinin son konumu `0`’dır.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swap_item(int index1, int index2)` bir çağrıda iki öğeyi değiştirir. `swap_item` yalnız bu aşırı yüklemeye sahiptir.
Her iki argüman da alanın mevcut sırasındaki sıfır-tabanlı konumlardır. Orijinal kaynak verideki indekslere referans vermezler. Koleksiyon dışı bir indeks `RuntimeError` oluşturur. Aynı indeks iki kez verilirse sıralama değişmez.
Aşağıdaki adımları izleyerek PivotTable öğelerini takas edebilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek verileri doldurun ve `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyerek PivotTable'ı oluşturun.
2. PivotTable'ı hesaplayın ve `product_field.pivot_items` koleksiyonunu bir `PivotItemCollection` olarak alın.
3. Konum `0` ve `4`’ü takas edin.
4. Konum `1` ve `3`’ü takas edin.
5. `pivot_table.calculate_data()` çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple` şeklindedir.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden fazla alan iç içe olduğunda, iç alanın her öğesi üstünde görüntülenen üst öğeye aittir. `PivotItem.move` ve `PivotItem.position` alanın tüm öğeleri arasında konumları sayar, üst düğümden bağımsız olarak. Bu nedenle, `1` gibi bir göreli ofset başka bir düğüme ait öğeleri atlayabilir.
`pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` metodunu üst düğüm içinde öğeleri sıralamak için kullanın:
- `region` alan bölgesini belirler ve `PivotFieldType.ROW` ya da `PivotFieldType.COLUMN` olabilir.
- `nodes` dış öğeden taşınacak öğeye kadar olan öğe başlıklarının yoludur.
- `fruit`, `cherry` gibi bir yol **cherry** öğesini **fruit** düğümü içinde tanımlar.
- Tek bir başlık içeren bir yol dış alanın bir öğesini adresler.
- `absolute` `true` ise `offset` düğüm içindeki hedef konumdur: `0` ilk konum, negatif değer son konum, son konumun ötesi ise en son konumda durur.
- `absolute` `false` ise `offset` göreli pozisyon sayısıdır. Negatif değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk ya da son kardeşin ötesine bir ofset ya da hedef konum verilirse, öğe sınırda durur.
- Yol belirtilen alanda bir öğeyi tanımlamazsa, sıralama değişmez.
`pivot_table.move_item` bu metodun tek aşırı yüklemesidir.
Aşağıdaki adımları izleyerek iç içe satır-alan düğümlerinde öğeleri yeniden sıralayabilirsiniz:
1. `A1:C6` aralığında ortak örnek verileri dolduran bir çalışma kitabı oluşturun.
2. `worksheet.pivot_tables.add("=A1:C6", 1, 4)` ile PivotTable'ı oluşturun.
3. `add_field_to_area` kullanarak önce `category`, ardından `product` alanını satır bölgesine ekleyin ve `amount` alanını veri bölgesine ekleyin.
4. `pivot_table.calculate_data()` çağırın.
5. **cherry** öğesini **fruit** düğümünün ilk konumuna taşımak için `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)` kodunu çalıştırın.
6. **potato** öğesini **vegetable** düğümünde bir konum yukarı taşımak için `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` kodunu çalıştırın.
7. **vegetable** dış düğümünü en üst konuma taşımak için `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)` kodunu çalıştırın.
8. `pivot_table.calculate_data()` çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. `Workbook("outputManualSortInNode.xlsx")` ile bu çalışma kitabını yeniden yükleyin.
12. Yeniden yüklenen PivotTable'ı alın, `calculate_data()` çağırın, etiketleri tekrar okuyun ve manuel sıranın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yüklemeden önce ve sonra görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.sort_by(SortOrder.ASCENDING)` veya `PivotField.sort_by(SortOrder.DESCENDING)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.sort_by(SortOrder.NATURAL)` çağrısı manuel sıraya geri döner.
Sütun alanları, satır alanlarıyla aynı `pivot_table.move_item` çağrılarını kullanır. Örneğin, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` **Q2** öğesini önündeki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/python-net/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplaması](/cells/tr/python-net/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}