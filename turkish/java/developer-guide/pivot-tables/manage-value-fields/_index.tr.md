---
title: Aspose.Cells for Java ile Özet Tablosu Değer Alanlarını Yönetme
description: Aspose.Cells for Java ile bir özet tablosunun veri bölgesine temel alanlar eklemeyi, özet işlevini PivotField.Function ile değiştirmeyi ve değer alanını satır veya sütun eksenine yerleştirmeyi öğrenin.
linktitle: Değer Alanları
keywords: Aspose.Cells, Java, özet tablosu, değer alanı, PivotField, PivotField.Function, veri alanı, PivotTable.ValuesField, Toplam, Ortalama
type: docs
weight: 230
url: /tr/java/manage-value-fields/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Veri Bölgesine Alan Ekleme
Bir temel alanı veri (değer) bölgesine eklemek, özet tablosunda kaynak verilerin nasıl toplulaştırılacağını belirlemenin ilk adımıdır. Aspose.Cells, `PivotFieldType.DATA` sabitini ve kaynak sütun adını kabul eden bir aşırı yükleme olan `PivotTable.addFieldToArea(PivotFieldType, String)` metodunu sunar. Bir alan veri bölgesine eklendiğinde, API bu alanı alanların eklendiği sırayla `PivotTable.getDataFields()` koleksiyonu üzerinden sunar. Varsayılan olarak, sayısal bir kaynak sütun `ConsolidationFunction.SUM` ile özetlenirken sayısal olmayan sütun için `COUNT` kullanılır.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
// Headers in A1:D1
worksheet.getCells().get(0, 0).putValue("Category");
worksheet.getCells().get(0, 1).putValue("Item");
worksheet.getCells().get(0, 2).putValue("Year");
worksheet.getCells().get(0, 3).putValue("Amount");
// Data rows A2:D9 using nested loops branching on j
for (int i = 1; i <= 8; i++)
{
 for (int j = 0; j < 4; j++)
 {
 switch (j)
 {
 case 0:
 worksheet.getCells().get(i, j).putValue(i <= 4 ? "Fruit" : "Vegetable");
 break;
 case 1:
 if (i == 1 || i == 2) worksheet.getCells().get(i, j).putValue("Apple");
 else if (i == 3 || i == 4) worksheet.getCells().get(i, j).putValue("Banana");
 else if (i == 5 || i == 6) worksheet.getCells().get(i, j).putValue("Carrot");
 else worksheet.getCells().get(i, j).putValue("Daikon");
 break;
 case 2:
 worksheet.getCells().get(i, j).putValue(2020 + ((i - 1) % 2));
 break;
 case 3:
 if (i == 1) worksheet.getCells().get(i, j).putValue(100);
 else if (i == 2) worksheet.getCells().get(i, j).putValue(150);
 else if (i == 3) worksheet.getCells().get(i, j).putValue(80);
 else if (i == 4) worksheet.getCells().get(i, j).putValue(90);
 else if (i == 5) worksheet.getCells().get(i, j).putValue(50);
 else if (i == 6) worksheet.getCells().get(i, j).putValue(60);
 else if (i == 7) worksheet.getCells().get(i, j).putValue(40);
 else worksheet.getCells().get(i, j).putValue(45);
 break;
 }
 }
}
// Add pivot table at F3 with name PivotTable1
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
// Pivot layout: Category and Item on Row, Year on Column, Amount as data field
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## Özet İşlevini Değiştirme
Bir alan veri bölgesine yerleştirildiğinde, Aspose.Cells bu alanı `PivotTable.getDataFields()` içindeki `PivotField` nesnesi aracılığıyla sunar. Her `PivotField`, `ConsolidationFunction` türünde bir `Function` ayarına sahiptir; bu ayar `getFunction()` ile okunur, `setFunction(...)` ile yazılır ve alanın dayandığı değerlere uygulanan toplulaştırmayı denetler. `ConsolidationFunction`; `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` ve `VARP` üyelerinden oluşan bir enum'dur. İlk altı üye gerçek dünya kullanım senaryolarının büyük çoğunluğunu kapsarken, son dördü varyans analizi için yararlı istatistiksel toplulaştırmalardır.

{{% alert color="primary" %}}
`Function` değerini değiştirmek yalnızca toplulaştırmayı etkiler; kaynak sütun ve özet tablosunun satır/sütun yapısı değiştirilmez. Mevcut bir veri alanının toplulaştırma işlevini değiştirmek için `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` çağırın, ardından özet tablosunu yeniden işlemek üzere `pivotTable.calculateData()` çağırın.
{{% /alert %}}

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
String[] headers = { "Category", "Item", "Year", "Amount" };
for (int j = 0; j < headers.length; j++) {
 worksheet.getCells().get(0, j).putValue(headers[j]);
}
Object[][] data = {
 { "Fruit", "Apple", 2020, 100 },
 { "Fruit", "Apple", 2021, 150 },
 { "Fruit", "Banana", 2020, 80 },
 { "Fruit", "Banana", 2021, 90 },
 { "Vegetable", "Carrot", 2020, 50 },
 { "Vegetable", "Carrot", 2021, 60 },
 { "Vegetable", "Daikon", 2020, 40 },
 { "Vegetable", "Daikon", 2021, 45 }
};
for (int i = 0; i < data.length; i++) {
 for (int j = 0; j < data[i].length; j++) {
 worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
 }
}
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
PivotField countField = pivotTable.getDataFields().get(1);
countField.setFunction(ConsolidationFunction.COUNT);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## Değer Alanlarını Satır veya Sütun Eksenine Yerleştirme
Bir özet tablosu iki veya daha fazla veri alanı içerdiğinde, Aspose.Cells `PivotTable.getValuesField()` adlı ek bir sanal alan sunar. Bu sanal alan, veri bölgesinde bulunan tüm veri alanlarının toplulaştırmasını temsil eder. Bunu temel bir özet tablosu alanı olarak Satır veya Sütun bölgesine sürükleyebilirsiniz; bu, birden fazla ölçütü yan yana yerleştirmek için yararlıdır.

{{% alert color="primary" %}}
`PivotTable.getValuesField()`, hiç değer alanı yoksa veya yalnızca bir değer alanı varsa çalışmaz.
{{% /alert %}}

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
String[] headers = { "Category", "Item", "Year", "Amount" };
for (int j = 0; j < headers.length; j++) {
 worksheet.getCells().get(0, j).putValue(headers[j]);
}
Object[][] data = {
 { "Fruit", "Apple", 2020, 100 },
 { "Fruit", "Apple", 2021, 150 },
 { "Fruit", "Banana", 2020, 80 },
 { "Fruit", "Banana", 2021, 90 },
 { "Vegetable", "Carrot", 2020, 50 },
 { "Vegetable", "Carrot", 2021, 60 },
 { "Vegetable", "Daikon", 2020, 40 },
 { "Vegetable", "Daikon", 2021, 45 }
};
for (int i = 0; i < data.length; i++) {
 for (int j = 0; j < data[i].length; j++) {
 worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
 }
}
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT);
pivotTable.addFieldToArea(PivotFieldType.COLUMN, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="java" >}}