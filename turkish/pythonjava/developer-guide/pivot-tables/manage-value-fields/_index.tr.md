---
title: Aspose.Cells for Python via Java ile Özet Tablosu Değer Alanlarını Yönetme
description: Aspose.Cells for Python via Java ile bir özet tablosunun veri bölgesine temel alanları nasıl ekleyeceğinizi, özet işlevini PivotField.Function ile nasıl değiştireceğinizi ve değer alanını Satır veya Sütun eksenine nasıl yerleştireceğinizi öğrenin.
linktitle: Değer Alanları
keywords: Aspose.Cells, Python via Java, özet tablosu, değer alanı, PivotField, PivotField.Function, veri alanı, PivotTable.ValuesField, Toplam, Ortalama
type: docs
weight: 230
url: /tr/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Veri Bölgesine Alan Ekleme
Kaynak verilerin bir özet tablosunda hangi toplulaştırma işlemlerine tabi tutulacağını belirleyen ilk adım, veri (değer) bölgesine temel bir alan eklemektir. Aspose.Cells, `PivotTable.addFieldToArea(PivotFieldType, str)` yöntemini sunar. Bu yöntemin, `PivotFieldType.DATA` sabitini ve kaynak sütun adını kabul eden bir aşırı yüklemesi vardır. Alan veri bölgesine eklendiğinde, API bu alanı `PivotTable.getDataFields()` koleksiyonunda, alanların eklenme sırasına göre sunar. Varsayılan olarak, sayısal kaynak sütunlar `ConsolidationFunction.SUM` ile özetlenir; sayısal olmayan sütunlarda ise `COUNT` kullanılır.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.calculateData()
workbook.save("output_drag.xlsx")
jpype.shutdownJVM()
```

## Özet İşlevini Değiştirme
Alan veri bölgesine eklendikten sonra, Aspose.Cells bu alanı `PivotTable.getDataFields()` içindeki `PivotField` nesnesi aracılığıyla sunar. Her `PivotField`, alanın temel değerlerine uygulanan özetleme işlemini kontrol eden `ConsolidationFunction` türünde bir `Function` ayarına sahiptir. Bu ayar `getFunction()` ile okunur ve `setFunction(...)` ile yazılır. `ConsolidationFunction`, `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` ve `VARP` üyelerinden oluşan bir enum türüdür; ilk altı üye gerçek dünyadaki kullanım durumlarının büyük çoğunluğunu karşılar, son dört üye ise varyans analizinde yararlı olan istatistiksel toplamları sunar.

{{% alert color="primary" %}}
`Function` değerini değiştirmek yalnızca özetleme işlemini etkiler; kaynak sütun ve özet tablosunun satır/sütun yapısı değiştirilmez. Mevcut bir veri alanının özetleme işlemini değiştirmek için `pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` çağrısı yapın ve ardından özet tablosunu yeniden oluşturmak için `pivot_table.calculateData()` çağrısı yapın.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.calculateData()
workbook.save("output_function.xlsx")
jpype.shutdownJVM()
```

## Değer Alanlarını Satır veya Sütun Eksenine Yerleştirme
Bir özet tablosu iki veya daha fazla veri alanı içerdiğinde, Aspose.Cells `PivotTable.getValuesField()` adlı ek bir sanal alan sunar. Bu sanal alan, veri bölgesinde bulunan her veri alanının özet değerini temsil eder. Bunu temel bir özet tablosu alanı olarak Satır veya Sütun bölgesine sürükleyebilirsiniz. Bu yaklaşım, birden fazla ölçünü yan yana yerleştirmek için yararlıdır.

{{% alert color="primary" %}}
`PivotTable.getValuesField()`, değer alanı yoksa veya yalnızca bir değer alanı varsa çalışmaz.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.addFieldToArea(PivotFieldType.COLUMN, pivot_table.getValuesField())
pivot_table.calculateData()
workbook.save("output_plot.xlsx")
jpype.shutdownJVM()
```

{{< app/cells/assistant language="python" >}}