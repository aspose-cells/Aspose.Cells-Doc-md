---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Java ile Excel özet tablosundaki özet tablosu alanı öğelerini genişletme veya daraltmayı, bir özet tablosu alanının tüm ayrıntılarını yönetmeyi ve genişletme/daraltma düğmelerini kontrol etmeyi öğrenin.
keywords: Aspose.Cells, Java, özet tablosu, genişletme, daraltma, PivotItem, PivotField, showDrill, isDetailHidden, Excel özet tablosu
type: docs
weight: 100
url: /tr/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan içeren bir özet tablo, hiyerarşik bir düzen görüntüler. Bir dış `category` alanı ve bir iç `product` alanı içeren bu düzende, her kategori öğesinin altında kendisine karşılık gelen ürün öğeleri bulunur.
Aspose.Cells bu düzeni yönetmek için üç ayrı denetim sağlar:
- `PivotItem.isDetailHidden()` ve `PivotItem.setDetailHidden(boolean)`, tek bir özet tablosu öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, bir alandaki her öğenin ayrıntılarını denetler.
- `PivotTable.getShowDrill()` ve `PivotTable.setShowDrill(boolean)`, genişletme/daraltma `+` ve `-` düğmelerinin satır etiketi alanında görünüp görünmediğini denetler.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsız konulardır. `pivotTable.setShowDrill(false)` çağrısı genişletme/daraltma düğmelerini gizler, ancak hiçbir özet tablosu öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` parametresiz metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir özet tablo, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Büyük hiyerarşik düzenlerde taramak zorlaşabilir. Seçili öğeleri daraltmak, kullanıcıların ilgili öğeleri gerektiğinde genişletebilmesine olanak tanırken özet öncelikli bir rapor oluşturur.
- Aspose.Cells, `PivotItem.isDetailHidden()` ve `PivotItem.setDetailHidden(boolean)` aracılığıyla öğe düzeyinde denetim, `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` aracılığıyla alan genelinde denetim ve `PivotTable.getShowDrill()` ile `PivotTable.setShowDrill(boolean)` aracılığıyla düğme görünürlüğü denetimi sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.isDetailHidden()`, öğenin genişletilmiş veya daraltılmış durumunu döndürür; `PivotItem.setDetailHidden(boolean)` ise bu durumu değiştirir. Bir öğeyi daraltmak ve iç satır alanının sağladığı satırları gizlemek için değeri `true` olarak ayarlayın. Bu satırları yeniden göstermek ve öğeyi genişletmek için değeri `false` olarak ayarlayın.
Örnek hiyerarşik düzende dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` dize indeksleyicisi aracılığıyla, örneğin `field.getPivotItems().get("fruit")` çağrısıyla alın.
Tek bir öğeyi denetlemek için aşağıdaki sırayı kullanın:
1. Örnek özet tabloyu `sheet.getPivotTables().add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category`, sonra `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. Özet tablonun satır alanı koleksiyonundan `category` alanına ait `PivotField` nesnesini alın.
4. Yalnızca `fruit` öğesini daraltmak için `field.getPivotItems().get("fruit").setDetailHidden(true)` çağrısını yapın.
5. Görüntülenen özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
6. `field.getPivotItems().get("fruit").isDetailHidden()` çağrısını yeniden yapın ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `field.getPivotItems().get("fruit").setDetailHidden(false)` çağrısını yapın ve `pivotTable.calculateData()` metodunu yeniden çağırın.
`fruit` daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin `105` ara toplamı bulunur; `apple` öğesi `50`, `banana` öğesi `30` ve `cherry` öğesi `25` değerleriyle görüntülenir.
- `vegetable` öğesinin `60` ara toplamı bulunur; `carrot` öğesi `20` ve `potato` öğesi `40` değerleriyle görüntülenir.
- `Grand Total` değeri `165` olur.
Yalnızca `fruit` öğesi daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırında `105` görüntülenir.
- `vegetable` genişletilmiş durumda kalır ve `60` değerini gösterir; `carrot` öğesi `20`, `potato` öğesi ise `40` değerini gösterir.
- `Grand Total` değeri `165` olarak kalır.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hideAllDetails()` seçili alandaki tüm öğeleri daraltır; `PivotField.showAllDetails()` ise o alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
Bu işlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki `product` ayrıntıları etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivotTable.calculateData()` çağrısını yapın.
Bir alanın tamamını denetlemek için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Satır alanı koleksiyonundan `category` alanına ait `PivotField` nesnesini alın.
3. Argüman belirtmeden `categoryField.hideAllDetails()` çağrısını yapın.
4. `pivotTable.calculateData()` çağrısını yapın.
5. Yalnızca `fruit` (`105`), `vegetable` (`60`) ve `Grand Total` (`165`) öğelerinin kaldığını doğrulayın.
6. Argüman belirtmeden `categoryField.showAllDetails()` çağrısını yapın.
7. `pivotTable.calculateData()` çağrısını yeniden yapın.
8. Eksiksiz hiyerarşik düzenin geri yüklendiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen hiyerarşik düzen; `fruit` öğesini `105`, `apple` öğesini `50`, `banana` öğesini `30`, `cherry` öğesini `25`, `vegetable` öğesini `60`, `carrot` öğesini `20`, `potato` öğesini `40` ve `Grand Total` öğesini `165` değerleriyle içerir.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.getShowDrill()`, varsayılan değeri `true` olan genişletme/daraltma düğmelerinin görünürlük ayarını döndürür. Bu ayar, Excel'deki **Özet Tablosu Seçenekleri** penceresindeki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `pivotTable.setShowDrill(false)` çağrısını yapın. Bu ayar, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Bu ayar yalnızca düğmelerin görünürlüğünü denetler. Hangi özet tablosu öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. Bu ayarı, hiyerarşik genişletme denetimlerinin görünürlüğünü değil; kaynak satırlara çift tıklayarak ayrıntıya gitme davranışını denetleyen `PivotTable.getEnableDrilldown()` ve `PivotTable.setEnableDrilldown(boolean)` metotlarıyla karıştırmayın.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek özet tabloyu oluşturun.
2. Yeni özet tablo için `pivotTable.getShowDrill()` çağrısının `true` döndürdüğünü doğrulayın.
3. `pivotTable.getEnableDrilldown()` değerini değiştirmeden `pivotTable.setShowDrill(false)` çağrısını yapın.
4. Özet tablo düzenini yenilemek için `pivotTable.calculateData()` çağrısını yapın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk özet tabloyu inceleyin ve `pivotTable.getShowDrill()` çağrısının `false` döndürdüğünü doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Özet tablosu öğeleri mevcut genişletme durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığı için varsayılan genişletilmiş hiyerarşik düzen bu şekilde kalır.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/java/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablosu Alan Öğelerinin Ayrık Gruplanması](/cells/tr/java/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Sonucu Gösterme veya Filtreleme](/cells/tr/java/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenileme](/cells/tr/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}