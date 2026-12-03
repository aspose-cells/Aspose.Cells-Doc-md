---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Node.js via C++ kullanarak Excel pivot tablosundaki pivot alanı öğelerini genişletme veya daraltma, tüm pivot alanına ilişkin ayrıntıları yönetme ve genişletme/daraltma düğmelerini denetlemeyi öğrenin.
keywords: Aspose.Cells, Node.js via C++, özet tablo, genişlet, daralt, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel özet tablosu
type: docs
weight: 100
url: /tr/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir özet tablo (`PivotTable`), bir hiyerarşik düzen görüntüler. Dış `category` alanı ve iç `product` alanı içeren bir hiyerarşik düzende, her kategori öğesinin altında kendisine karşılık gelen ürün öğeleri bulunur.
Aspose.Cells bu hiyerarşik düzeni yönetmek için üç ayrı denetim sağlar:
- `PivotItem.isDetailHidden` ve `PivotItem.setIsDetailHidden(value)`, tek bir pivot öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, bir alandaki her öğenin ayrıntılarını denetler.
- `PivotTable.getShowDrill()` ve `PivotTable.setShowDrill(value)`, genişletme/daraltma `+` ve `-` düğmelerinin satır etiketleri alanında görünüp görünmediğini denetler.
Öğe durumu ve düğme görünürlüğü ayrı konulardır. `pivotTable.setShowDrill(false)` çağrısı genişletme/daraltma düğmelerini gizler; ancak hiçbir pivot öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` parametresiz metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir özet tablo (`PivotTable`), her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte görüntüler.
- Büyük hiyerarşik düzenleri incelemek zorlaşabilir. Seçili öğeleri daraltmak, kullanıcıların ilgili öğeleri gerektiğinde genişletebilmesine olanak tanırken öncelikle özeti gösteren bir rapor oluşturur.
- Aspose.Cells; öğe düzeyinde `PivotItem.isDetailHidden` ve `PivotItem.setIsDetailHidden(value)`, alan genelinde `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, genişletme/daraltma düğmelerinin görünürlüğünde ise `PivotTable.getShowDrill()` ve `PivotTable.setShowDrill(value)` aracılığıyla denetim sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.isDetailHidden` ve `PivotItem.setIsDetailHidden(value)`, tek bir pivot öğesinin genişletilmiş veya daraltılmış durumuna erişim sağlar. Değeri `true` yaparak öğeyi daraltın ve iç satır alanının sunduğu satırları gizleyin. Değeri `false` yaparak öğeyi genişletin ve bu satırları yeniden gösterin.
Örnek hiyerarşik düzende dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` dize erişimcisi üzerinden alın; örneğin `field.getPivotItems().get("fruit")`.
Tek bir öğeyi denetlemek için aşağıdaki sırayı kullanın:
1. `sheet.getPivotTables().add("=A1:C6", 1, 4)` kullanarak örnek özet tabloyu oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category` alanını, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. `category` alanının `PivotField` nesnesini `pivotTable.getRowFields()` çağrısıyla elde edin.
4. Yalnızca `fruit` öğesini daraltmak için `field.getPivotItems().get("fruit").setIsDetailHidden(true)` çağrısını yapın.
5. Görüntülenen özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
6. `field.getPivotItems().get("fruit").isDetailHidden` çağrısını yeniden yapın ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `field.getPivotItems().get("fruit").setIsDetailHidden(false)` çağrısını yapın ve `pivotTable.calculateData()` çağrısını yeniden yapın.
`fruit` öğesi daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` değerindedir ve `apple` `50`, `banana` `30`, `cherry` `25` değerleriyle görüntülür.
- `vegetable` öğesinin alt toplamı `60` değerindedir ve `carrot` `20`, `potato` `40` değerleriyle görüntülür.
- `Grand Total` `165` değerindedir.
Yalnızca `fruit` daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` genişletilmiş durumda kalır ve `60` değerini gösterir; `carrot` `20`, `potato` ise `40` değerini gösterir.
- `Grand Total` `165` değerinde kalır.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hideAllDetails()`, seçili alandaki tüm öğeleri daraltır; `PivotField.showAllDetails()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
İşlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivotTable.calculateData()` çağrısını yapın.
Bir alanın tamamını denetlemek için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. `category` alanının `PivotField` nesnesini `pivotTable.getRowFields()` çağrısıyla elde edin.
3. Argüman belirtmeden `categoryField.hideAllDetails()` çağrısını yapın.
4. `pivotTable.calculateData()` çağrısını yapın.
5. Yalnızca `fruit` (`105`), `vegetable` (`60`) ve `Grand Total` (`165`) göründüğünü doğrulayın.
6. Argüman belirtmeden `categoryField.showAllDetails()` çağrısını yapın.
7. `pivotTable.calculateData()` çağrısını yeniden yapın.
8. Hiyerarşik düzenin tamamen geri yüklendiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen hiyerarşik düzende `fruit` (`105`), `apple` (`50`), `banana` (`30`), `cherry` (`25`), `vegetable` (`60`), `carrot` (`20`), `potato` (`40`) ve `Grand Total` (`165`) bulunur.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.getShowDrill()`, varsayılan değeri `true` olan bir Boolean değer döndürür ve `PivotTable.setShowDrill(value)` bunu değiştirir. Bu ayar, Excel'deki PivotTable Seçenekleri bölümünde bulunan **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `pivotTable.setShowDrill(false)` çağrısını yapın. Bu özellik, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Genişletme/daraltma düğmelerinin görünürlük ayarı yalnızca düğmelerin görünürlüğünü denetler. Hangi pivot öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. `PivotTable.getEnableDrilldown()` ve `PivotTable.setEnableDrilldown(value)` metotları ise hiyerarşik düzen genişletme denetimlerinin görüntülenmesini değil, çift tıklama yoluyla kaynak satırlarına ayrıntı erişimini denetler. Bu ayarla karıştırmayın.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Yeni özet tablonun `pivotTable.getShowDrill()` değerinin `true` olduğunu doğrulayın.
3. `pivotTable.getEnableDrilldown()` çağrısının döndürdüğü değeri değiştirmeden `pivotTable.setShowDrill(false)` çağrısını yapın.
4. Görüntülenen özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk özet tabloyu inceleyin ve `pivotTable.getShowDrill()` değerinin `false` olarak kaldığını doğrulayın.
Artık `+` ve `-` düğmeleri satır etiketlerinin yanında görünmez. Pivot öğeleri mevcut genişletme durumlarını korur. Örnek hiçbir öğeyi açıkça daraltmadığından, öğeler varsayılan olarak genişletilmiş durumda kalır.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/nodejs-cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Göster veya Filtrele](/cells/tr/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenile](/cells/tr/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}