---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Python via .NET ile Excel pivot tablosundaki pivot alanı öğelerini genişletme veya daraltmayı, tüm pivot alanına ait ayrıntıları yönetmeyi ve genişletme/daraltma düğmelerini kontrol etmeyi öğrenin.
keywords: Aspose.Cells, Python via .NET, özet tablo, genişlet, daralt, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel özet tablosu
type: docs
weight: 100
url: /tr/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir PivotTable, bir anahat görüntüler. Dış `category` alanı ile iç `product` alanının bulunduğu bir anahatta her kategori öğesi, altında kendisine karşılık gelen ürün öğelerini içerir.
Aspose.Cells bu anahati yönetmek için birbirinden ayrı üç denetim sağlar:
- `PivotItem.is_detail_hidden`, tek bir pivot öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.show_all_details()` ve `PivotField.hide_all_details()`, bir alandaki her öğenin ayrıntılarını denetler.
- `PivotTable.show_drill`, genişletme ve daraltma `+` ve `-` düğmelerinin satır etiketi alanında görünüp görünmeyeceğini denetler.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsızdır. `show_drill` değerini `false` yaptığınızda genişletme/daraltma düğmeleri gizlenir; ancak hiçbir pivot öğesi genişletilmez veya daraltılmaz.

{{% alert color="primary" %}}
`PivotField.show_all_details()` ve `PivotField.hide_all_details()` parametresiz metotlardır ve amaçlanan `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan bulunan bir PivotTable, her dış kategori öğesinin altında ilgili iç ürün öğelerini görüntüler.
- Büyük anahatlar taranması zor hâle gelebilir. Seçili öğeleri daraltmak, kullanıcıların gerektiğinde ilgili öğeleri genişletmesine olanak tanıyan ve özetleri öncelikli gösteren bir rapor oluşturur.
- Aspose.Cells, `PivotItem.is_detail_hidden` aracılığıyla öğe düzeyinde, `PivotField.show_all_details()` ve `PivotField.hide_all_details()` aracılığıyla alan genelinde, `PivotTable.show_drill` aracılığıyla ise genişletme/daraltma düğmelerinin görünürlüğü üzerinde denetim sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.is_detail_hidden`, ayarlanabilir bir Boolean özelliktir. Bir öğeyi daraltmak ve iç satır alanının sağladığı satırları gizlemek için bu özelliği `true` değerine ayarlayın. Öğeyi genişletmek ve bu satırları yeniden göstermek için özelliği `false` değerine ayarlayın.
Örnek anahatta dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` dize indeksleyicisi aracılığıyla alın; örneğin `field.pivot_items["fruit"]`.
Tek bir öğeyi denetlemek için aşağıdaki sırayı izleyin:
1. `sheet.pivot_tables.add("=A1:C6", 1, 4)` ile örnek PivotTable oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category`, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. `category` PivotField nesnesini PivotTable nesnesinin satır alanları koleksiyonundan alın.
4. Yalnızca `fruit` öğesini daraltmak için `field.pivot_items["fruit"].is_detail_hidden` değerini `true` yapın.
5. Görüntülenen PivotTable düzenini yenilemek için `pivot_table.calculate_data()` çağırın.
6. `field.pivot_items["fruit"].is_detail_hidden` değerini yeniden okuyun ve değerin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `is_detail_hidden` özelliğini `false` yapın ve `pivot_table.calculate_data()` metodunu yeniden çağırın.
`fruit` öğesini daraltmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` değerindedir ve `apple` (`50`), `banana` (`30`) ile `cherry` (`25`) öğeleri görüntülenir.
- `vegetable` öğesinin alt toplamı `60` değerindedir ve `carrot` (`20`) ile `potato` (`40`) öğeleri görüntülenir.
- `Grand Total` `165` değerindedir.
Yalnızca `fruit` öğesi daraltıldıktan sonra:
- `fruit` alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` genişletilmiş durumda kalır ve `60` değerini gösterir; `carrot` `20`, `potato` `40` değerlerini gösterir.
- `Grand Total` `165` değerinde kalır.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hide_all_details()` seçili alandaki tüm öğeleri daraltır; `PivotField.show_all_details()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
İşlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivot_table.calculate_data()` metodunu çağırın.
Tüm alanı denetlemek için aşağıdaki sırayı izleyin:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek PivotTable oluşturun.
2. `category` PivotField nesnesini satır alanları koleksiyonundan alın.
3. `category_field.hide_all_details()` metodunu parametresiz olarak çağırın.
4. `pivot_table.calculate_data()` metodunu çağırın.
5. Yalnızca `fruit` (`105`), `vegetable` (`60`) ve `Grand Total` (`165`) değerlerinin kaldığını doğrulayın.
6. `category_field.show_all_details()` metodunu parametresiz olarak çağırın.
7. `pivot_table.calculate_data()` metodunu yeniden çağırın.
8. Anahatın tamamen geri yüklendiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen anahat şunları içerir: `fruit` (`105`), `apple` (`50`), `banana` (`30`), `cherry` (`25`), `vegetable` (`60`), `carrot` (`20`), `potato` (`40`) ve `Grand Total` (`165`).

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.show_drill`, varsayılan değeri `true` olan standart bir Boolean özelliktir. Bu, Excel’in PivotTable Seçenekleri bölümündeki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `show_drill` değerini `false` yapın. Bu özellik, PivotTable tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
`show_drill` yalnızca düğme görünürlüğünü denetler. Hangi pivot öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. Bunu, kaynak satırlarına çift tıklayarak ayrıntı düzeyinde gitme davranışını denetleyen `enable_drilldown` ile karıştırmayın; `enable_drilldown`, anahattaki genişletme/daraltma denetimlerinin görüntülenmesini denetlemez.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı izleyin:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek PivotTable oluşturun.
2. Yeni PivotTable'in `show_drill` değerinin `true` olduğunu doğrulayın.
3. `enable_drilldown` değerini değiştirmeden `pivot_table.show_drill` değerini `false` yapın.
4. PivotTable düzenini yenilemek için `pivot_table.calculate_data()` metodunu çağırın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk PivotTable nesnesini inceleyin ve `show_drill` değerinin `false` olarak kaldığını doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Pivot öğeleri mevcut genişletme/daraltma durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığından, varsayılan olarak genişletilmiş anahat bu şekilde kalır.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/python-net/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Kaydını Göster veya Filtrele](/cells/tr/python-net/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenile](/cells/tr/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}