---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for .NET ile Excel özet tablosundaki özet tablo alanı öğelerini genişletme veya daraltma, bir özet tablo alanının tüm ayrıntılarını yönetme ve genişletme/daraltma düğmelerini denetleme hakkında bilgi edinin.
keywords: Aspose.Cells, .NET, özet tablo, genişlet, daralt, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, Excel özet tablo
type: docs
weight: 100
url: /tr/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan içeren bir özet tablo, bir anahat görüntüler. Dış `category` alanının ve iç `product` alanının bulunduğu bir anahatta, her kategori öğesinin altında ilgili ürün öğeleri yer alır.
Aspose.Cells, bu anahati yönetmek için birbirinden ayrı üç denetim sağlar:
- `PivotItem.IsDetailHidden`, tek bir özet tablo öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()`, bir alandaki her öğenin ayrıntılarını denetler.
- `PivotTable.ShowDrill`, genişletme ve daraltma `+` ve `-` düğmelerinin satır etiketi alanında görünüp görünmeyeceğini denetler.
Öğe durumu ve düğme görünürlüğü birbirinden bağımsızdır. `ShowDrill` değerini `false` olarak ayarlamak genişletme/daraltma düğmelerini gizler; ancak hiçbir özet tablo öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()` metotları parametresizdir ve hedeflenen `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir özet tablo, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte görüntüler.
- Büyük anahatları incelemek zorlaşabilir. Seçili öğeleri daraltmak, kullanıcıların ilgili öğeleri gerektiğinde genişletebilmesini sağlayarak özet ağırlıklı bir rapor sunar.
- Aspose.Cells; `PivotItem.IsDetailHidden` aracılığıyla öğe düzeyinde denetimi, `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()` aracılığıyla alan düzeyinde denetimi ve `PivotTable.ShowDrill` aracılığıyla genişletme/daraltma düğmelerinin görünürlüğünü destekler.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.IsDetailHidden`, ayarlanabilir bir Boolean özelliktir. Bir öğeyi daraltmak ve iç satır alanının katkıda bulunduğu satırları gizlemek için bu özelliği `true` olarak ayarlayın. Öğeyi genişletmek ve bu satırları yeniden göstermek için `false` olarak ayarlayın.
Örnek anahatta dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `PivotItemCollection` koleksiyonunun dize dizin oluşturucusu aracılığıyla `fruit` öğesini edinin; örneğin `field.PivotItems["fruit"]`.
Tek bir öğeyi denetlemek için şu sırayı kullanın:
1. Örnek özet tabloyu `sheet.PivotTables.Add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category` alanını, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. Özet tablonun satır alanı koleksiyonundan `category` alanına ait `PivotField` nesnesini edinin.
4. Yalnızca `fruit` öğesini daraltmak için `field.PivotItems["fruit"].IsDetailHidden` değerini `true` olarak ayarlayın.
5. Özet tablonun görüntülenen düzenini tazelemek için `pivotTable.CalculateData()` çağırın.
6. `field.PivotItems["fruit"].IsDetailHidden` değerini yeniden okuyun ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Daha sonra aynı öğeyi genişletmek için `IsDetailHidden` özelliğini `false` olarak ayarlayın ve `pivotTable.CalculateData()` çağrısını yineleyin.
`fruit` daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` olup altında `apple` (`50`), `banana` (`30`) ve `cherry` (`25`) öğeleri bulunur.
- `vegetable` öğesinin alt toplamı `60` olup altında `carrot` (`20`) ve `potato` (`40`) öğeleri bulunur.
- `Grand Total` değeri `165` olur.
Yalnızca `fruit` daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırında `105` görüntülenir.
- `vegetable` öğesi genişletilmiş durumda kalır ve `60` değeri görüntülenir; `carrot` için `20`, `potato` için `40` değerleri gösterilir.
- `Grand Total` değeri `165` olarak kalır.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.HideAllDetails()`, seçili alandaki tüm öğeleri daraltır; `PivotField.ShowAllDetails()` ise o alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
İşlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları etkilenir. Görüntülenen düzeni tazelemek amacıyla her işlemden sonra `pivotTable.CalculateData()` çağırın.
Bir alanın tamamını denetlemek için şu sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını da veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Özet tablonun satır alanı koleksiyonundan `category` alanına ait `PivotField` nesnesini edinin.
3. `categoryField.HideAllDetails()` metodunu argüman belirtmeden çağırın.
4. `pivotTable.CalculateData()` çağırın.
5. Yalnızca `fruit` için `105`, `vegetable` için `60` ve `Grand Total` için `165` değerlerinin kaldığını doğrulayın.
6. `categoryField.ShowAllDetails()` metodunu argüman belirtmeden çağırın.
7. `pivotTable.CalculateData()` çağrısını yeniden yapın.
8. Anahatın tamamen eski haline getirildiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Anahat eski haline getirildiğinde `fruit` için `105`, `apple` için `50`, `banana` için `30`, `cherry` için `25`, `vegetable` için `60`, `carrot` için `20`, `potato` için `40` ve `Grand Total` için `165` değerleri bulunur.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.ShowDrill`, varsayılan değeri `true` olan, Boolean türünde ve doğrudan ayarlanabilen bir özelliktir. Bu özellik, Excel'in Özet Tablo Seçenekleri'ndeki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `ShowDrill` değerini `false` olarak ayarlayın. Bu özellik, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabının kaydedilmesi ve yeniden yüklenmesi sırasında korunur.
`ShowDrill` yalnızca düğme görünürlüğünü denetler. Hangi özet tablo öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. `ShowDrill` ile `EnableDrilldown` özelliklerini karıştırmayın; ikincisi, anahat genişletme denetimlerinin görüntülenmesini değil, kaynak satırlara çift tıklama yoluyla ayrıntıya gitmeyi denetler.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için şu sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını da veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Yeni özet tablonun `ShowDrill` değerinin `true` olduğunu doğrulayın.
3. `EnableDrilldown` değerini değiştirmeden `pivotTable.ShowDrill` değerini `false` olarak ayarlayın.
4. Özet tablo düzenini tazelemek için `pivotTable.CalculateData()` çağırın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk özet tabloyu inceleyin ve `ShowDrill` değerinin `false` olarak kaldığını doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Her özet tablo öğesi, genişletilmiş veya daraltılmış mevcut durumunu korur. Örnekte hiçbir öğe özellikle daraltılmadığından, varsayılan olarak genişletilmiş anahat genişletilmiş kalır.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/net/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablo Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/net/discrete-group-pivot-fields/)
- [Özet Tabloda İlk 10 Öğeyi Göster veya Filtrele](/cells/tr/net/top-10-show-or-filter-in-pivot-table/)
- [Özet Tabloyu Yenile](/cells/tr/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}