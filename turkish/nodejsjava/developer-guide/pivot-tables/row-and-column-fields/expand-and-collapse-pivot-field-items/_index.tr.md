---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Node.js via Java ile Excel özet tablosundaki özet tablosu alanı öğelerini genişletme veya daraltma, bir özet tablosu alanının tüm ayrıntılarını yönetme ve genişletme/daraltma düğmelerini denetleme hakkında bilgi edinin.
keywords: Aspose.Cells, Node.js via Java, özet tablo, genişletme, daraltma, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel özet tablosu
type: docs
weight: 100
url: /tr/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir `PivotTable`, hiyerarşik bir düzen gösterir. Dış `category` alanından ve iç `product` alanından oluşan bu düzende her kategori öğesinin altında kendisine karşılık gelen ürün öğeleri bulunur.
Aspose.Cells bu hiyerarşiyi yönetmek için üç ayrı denetim sağlar:
- `PivotItem.setDetailHidden(Boolean)`, tek bir özet tablo öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, bir alandaki tüm öğelerin ayrıntılarını denetler.
- `PivotTable.setShowDrill(Boolean)`, `+` ve `-` genişletme/daraltma düğmelerinin satır etiketleri alanında görünüp görünmeyeceğini denetler.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsızdır. `pivotTable.setShowDrill(false)` çağrısı genişletme/daraltma düğmelerini gizler, ancak hiçbir özet tablo öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` parametresiz metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan bulunan bir `PivotTable`, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Büyük hiyerarşik düzenleri taramak zor olabilir. Seçili öğeleri daraltmak, kullanıcıların gerektiğinde ilgili öğeleri genişletebilmesine olanak tanıyarak özet odaklı bir rapor oluşturur.
- Aspose.Cells; `PivotItem.setDetailHidden(Boolean)` ile öğe düzeyinde denetim, `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` ile alan genelinde denetim ve `PivotTable.setShowDrill(Boolean)` ile genişletme/daraltma düğmelerinin görünürlüğü üzerinde denetim sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.setDetailHidden(Boolean)`, tek bir özet tablo öğesinin ayrıntılarının gizlenme durumunu denetler. Bir öğeyi daraltmak ve iç satır alanının katkıda bulunduğu satırları gizlemek için `true` değerini geçirin. Öğeyi genişleterek bu satırları yeniden göstermek için `false` değerini geçirin.
Örnek hiyerarşide dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` nesnesinin dize erişimcisiyle edinin; örneğin `field.getPivotItems().get("fruit")`.
Tek bir öğeyi denetlemek için aşağıdaki sırayı kullanın:
1. Örnek `PivotTable` nesnesini `sheet.getPivotTables().add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category` alanını, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. `category` `PivotField` nesnesini `PivotTable` nesnesinin satır alanları koleksiyonundan edinin.
4. Yalnızca `fruit` öğesini daraltmak için `field.getPivotItems().get("fruit").setDetailHidden(true)` çağrısını yapın.
5. Görüntülenen `PivotTable` düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
6. `field.getPivotItems().get("fruit").isDetailHidden()` çağrısını yeniden yapın ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `workbook.save("outputExpandCollapsePivotItem.xlsx")` ile kaydedin.
Aynı öğeyi daha sonra genişletmek için öğe üzerinde `setDetailHidden(false)` çağrısını yapın ve `pivotTable.calculateData()` çağrısını yineleyin.
`fruit` daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` değeridir; `apple` `50`, `banana` `30` ve `cherry` `25` değerleriyle gösterilir.
- `vegetable` öğesinin alt toplamı `60` değeridir; `carrot` `20` ve `potato` `40` değerleriyle gösterilir.
- `Grand Total` `165` değerindedir.
Yalnızca `fruit` daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` genişletilmiş olarak kalır ve `60` değerini gösterir; `carrot` `20`, `potato` `40` değerlerini gösterir.
- `Grand Total` `165` olarak kalır.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hideAllDetails()`, seçilen alandaki tüm öğeleri daraltır; `PivotField.showAllDetails()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
İşlemi dış `category` alanına uygulayın; böylece her kategorinin altında bulunan iç `product` ayrıntıları etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivotTable.calculateData()` çağrısını yapın.
Tüm bir alanı denetlemek için aşağıdaki sırayı kullanın:
1. Aynı örnek `PivotTable` nesnesini oluşturun; `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyin.
2. `category` `PivotField` nesnesini satır alanları koleksiyonundan edinin.
3. Argüman belirtmeden `categoryField.hideAllDetails()` çağrısını yapın.
4. `pivotTable.calculateData()` çağrısını yapın.
5. Yalnızca `fruit` için `105`, `vegetable` için `60` ve `Grand Total` için `165` değerlerinin kaldığını doğrulayın.
6. Argüman belirtmeden `categoryField.showAllDetails()` çağrısını yapın.
7. `pivotTable.calculateData()` çağrısını tekrarlayın.
8. Tam hiyerarşinin geri yüklendiğini doğrulayın.
9. Çalışma kitabını `workbook.save("outputExpandCollapsePivotField.xlsx")` ile kaydedin.
Geri yüklenen hiyerarşide `fruit` için `105`, `apple` için `50`, `banana` için `30`, `cherry` için `25`, `vegetable` için `60`, `carrot` için `20`, `potato` için `40` ve `Grand Total` için `165` değerleri bulunur.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.getShowDrill()` ve `PivotTable.setShowDrill(Boolean)`, varsayılan değeri `true` olan basit bir Boolean özelliğine erişmek için kullanılır. Bu özellik, Excel'de Özet Tablosu Seçenekleri içinde bulunan **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `pivotTable.setShowDrill(false)` çağrısını yapın. Bu özellik, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
`getShowDrill()` yalnızca düğme görünürlüğünü denetler. Hangi özet tablo öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. `getEnableDrilldown()` ve `setEnableDrilldown(Boolean)` metotlarıyla karıştırmayın; bu metotlar, genişletme denetimlerinin görüntülenmesini değil, çift tıklama yoluyla kaynak satırlara ayrıntıya gitmeyi denetler.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. Aynı örnek `PivotTable` nesnesini oluşturun; `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyin.
2. Yeni `PivotTable` nesnesi için `pivotTable.getShowDrill()` çağrısının `true` döndürdüğünü doğrulayın.
3. `EnableDrilldown` ayarını değiştirmeden `pivotTable.setShowDrill(false)` çağrısını yapın.
4. Görüntülenen `PivotTable` düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
5. Çalışma kitabını `workbook.save("outputShowDrillButtons.xlsx")` ile kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın ve ilk çalışma sayfasındaki ilk `PivotTable` nesnesini inceleyerek `getShowDrill()` çağrısının `false` döndürdüğünü doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Özet tablo öğeleri mevcut genişletilmiş veya daraltılmış durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığından varsayılan olarak genişletilmiş hiyerarşi değişmeden kalır.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablosu Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/nodejs-java/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Değeri Göster veya Filtrele](/cells/tr/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenile](/cells/tr/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}