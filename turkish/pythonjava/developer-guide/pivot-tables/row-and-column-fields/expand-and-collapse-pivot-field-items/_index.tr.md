---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Python via Java ile Excel pivot tablosundaki pivot alan öğelerinin nasıl genişletileceğini veya daraltılacağını, bir pivot alanının tüm ayrıntılarının nasıl yönetileceğini ve genişletme/daraltma düğmelerinin nasıl kontrol edileceğini öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, özet tablo, genişlet, daralt, PivotItem, PivotField, showDrill, isDetailHidden, Python, Excel özet tablosu
type: docs
weight: 100
url: /tr/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir özet tablo, bir anahat görüntüler. Dış `category` alanını ve iç `product` alanını içeren bir anahatta her kategori öğesi, ilgili ürün öğelerini kendi altında barındırır.
Aspose.Cells bu anahati yönetmek için üç ayrı denetim sağlar:
- `PivotItem.isDetailHidden()` ve `PivotItem.setDetailHidden()`, tek bir pivot öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, bir alandaki tüm öğelerin ayrıntılarını denetler.
- `PivotTable.getShowDrill()` ve `PivotTable.setShowDrill()`, genişletme/daraltma `+` ve `-` düğmelerinin satır etiketi alanında görünüp görünmediğini denetler.
Öğe durumu ve düğme görünürlüğü birbirinden bağımsızdır. Genişletme/daraltma düğmesi değerini `False` yaptığınızda düğmeler gizlenir; ancak hiçbir pivot öğesi genişletilmez veya daraltılmaz.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` parametresiz metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir özet tablo, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Büyük anahatlar incelenmesi zor olabilir. Seçili öğeleri daraltmak, kullanıcıların gerektiğinde ilgili öğeleri genişletmesine olanak tanırken özeti öne çıkaran bir rapor oluşturur.
- Aspose.Cells, `PivotItem.isDetailHidden()` ve `PivotItem.setDetailHidden()` ile öğe düzeyinde, `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` ile alan genelinde, `PivotTable.getShowDrill()` ve `PivotTable.setShowDrill()` ile ise genişletme/daraltma düğmelerinin görünürlüğü üzerinde denetim sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.isDetailHidden()`, tek bir pivot öğesinin genişletilmiş veya daraltılmış olup olmadığını bildirir; `PivotItem.setDetailHidden()` ise durumunu günceller. Bir öğeyi daraltmak ve iç satır alanının sağladığı satırları gizlemek için `True` değerini geçin. Öğeyi genişletmek ve bu satırları yeniden göstermek için `False` değerini geçin.
Örnek anahatta dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` üzerinden alın; örneğin `field.getPivotItems().get("fruit")`.
Tek bir öğeyi denetlemek için aşağıdaki sırayı kullanın:
1. Örnek özet tabloyu `sheet.getPivotTables().add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category` alanını, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. Özet tablonun satır alanları koleksiyonundan `category` alanının `PivotField` nesnesini alın.
4. Yalnızca `fruit` öğesini daraltmak için `field.getPivotItems().get("fruit").setDetailHidden(True)` çağrısı yapın.
5. Görüntülenen özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısı yapın.
6. `field.getPivotItems().get("fruit").isDetailHidden()` çağrısını yeniden yapın ve değerinin `True` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `field.getPivotItems().get("fruit").setDetailHidden(False)` çağrısı yapın ve ardından `pivotTable.calculateData()` çağrısını tekrarlayın.
`fruit` öğesi daraltılmadan önce beklenen anahat şöyledir:
- `fruit` öğesinin alt toplamı `105` olup `apple` öğesi `50`, `banana` öğesi `30` ve `cherry` öğesi `25` değerleriyle gösterilir.
- `vegetable` öğesinin alt toplamı `60` olup `carrot` öğesi `20` ve `potato` öğesi `40` değerleriyle gösterilir.
- `Grand Total` değeri `165` olur.
Yalnızca `fruit` öğesi daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` öğesi genişletilmiş olarak kalır ve `60` değerini gösterir; `carrot` öğesi `20`, `potato` öğesi ise `40` değerini gösterir.
- `Grand Total` değeri `165` olarak kalır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hideAllDetails()`, seçilen alandaki tüm öğeleri daraltır; `PivotField.showAllDetails()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
Bu işlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları etkilenir. Görüntülenen düzeni her işlemden sonra yenilemek için `pivotTable.calculateData()` çağrısı yapın.
Bir alanın tamamını denetlemek için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını sırasıyla satır alanına, `amount` alanını veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Satır alanları koleksiyonundan `category` alanının `PivotField` nesnesini alın.
3. Argüman kullanmadan `categoryField.hideAllDetails()` çağrısı yapın.
4. `pivotTable.calculateData()` çağrısı yapın.
5. Yalnızca `105` değerli `fruit`, `60` değerli `vegetable` ve `165` değerli `Grand Total` öğelerinin kaldığını doğrulayın.
6. Argüman kullanmadan `categoryField.showAllDetails()` çağrısı yapın.
7. `pivotTable.calculateData()` çağrısını yeniden yapın.
8. Anahattın tamamen geri yüklendiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen anahat; `105` değerli `fruit`, `50` değerli `apple`, `30` değerli `banana`, `25` değerli `cherry`, `60` değerli `vegetable`, `20` değerli `carrot`, `40` değerli `potato` ve `165` değerli `Grand Total` öğelerini içerir.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable`, genişletme/daraltma düğmesi ayarını `getShowDrill()` ve `setShowDrill()` metotları aracılığıyla doğrudan bir Boolean değeri olarak sunar. Varsayılan değer `True` olur. Bu ayar, Excel'deki **Özet Tablosu Seçenekleri** penceresindeki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `pivotTable.setShowDrill(False)` çağrısı yapın. Bu ayar, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Genişletme/daraltma düğmesi ayarı yalnızca düğmelerin görünürlüğünü denetler. Hangi pivot öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. Bu ayarı, anahattaki genişletme denetimlerinin görüntülenmesini değil, çift tıklama yoluyla kaynak satırlara ayrıntıya inme işlevini denetleyen `PivotTable.getEnableDrilldown()` ve `PivotTable.setEnableDrilldown()` metotlarıyla karıştırmayın.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını sırasıyla satır alanına, `amount` alanını veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Yeni özet tablo için `pivotTable.getShowDrill()` çağrısının `True` değerini döndürdüğünü doğrulayın.
3. `getEnableDrilldown()` ve `setEnableDrilldown()` metotlarıyla sunulan ayrıntıya inme ayarını değiştirmeden `pivotTable.setShowDrill(False)` çağrısı yapın.
4. Özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısı yapın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk özet tabloyu inceleyin ve `pivotTable.getShowDrill()` çağrısının hâlâ `False` değerini döndürdüğünü doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Pivot öğeleri mevcut genişletme durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığından varsayılan olarak genişletilmiş anahat genişletilmiş durumda kalır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/python-java/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Öğeyi Gösterme veya Filtreleme](/cells/tr/python-java/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenileme](/cells/tr/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}