---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for JavaScript via C++ ile Excel özet tablosundaki özet tablo alanı öğelerini genişletmeyi veya daraltmayı, bir özet tablo alanının tüm ayrıntılarını yönetmeyi ve genişletme/daraltma düğmelerini denetlemeyi öğrenin.
keywords: Aspose.Cells, JavaScript via C++, özet tablo, genişlet, daralt, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel özet tablosu
type: docs
weight: 100
url: /tr/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan içeren bir özet tablo, bir anahat gösterir. Dışta `category` alanının, içte `product` alanının bulunduğu bir anahatta, her kategori öğesinin altında ilgili ürün öğeleri yer alır.
Aspose.Cells, bu anahattaki öğeleri yönetmek için üç ayrı denetim sunar:
- `PivotItem.isDetailHidden`, tek bir özet tablo öğesinin genişletilmiş veya daraltılmış durumunu denetler.
- `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, bir alandaki her öğenin ayrıntılarını denetler.
- `PivotTable.showDrill`, genişletme ve daraltma `+` ve `-` düğmelerinin satır etiketleri alanında görünüp görünmediğini denetler.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsızdır. `showDrill` özelliğini `false` yaparak genişletme/daraltma düğmelerini gizlemek, hiçbir özet tablo öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` ve `PivotField.hideAllDetails()` parametre almayan metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir özet tablo, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Büyük anahatları incelemek zor olabilir. Seçili öğeleri daraltmak, özet odaklı bir rapor sunarken kullanıcıların gerektiğinde ilgili öğeleri genişletmesine olanak tanır.
- Aspose.Cells, öğe düzeyinde `PivotItem.isDetailHidden`, alan düzeyinde `PivotField.showAllDetails()` ve `PivotField.hideAllDetails()`, genişletme/daraltma düğmelerinin görünürlüğü için ise `PivotTable.showDrill` aracılığıyla denetim sağlar.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.isDetailHidden`, bool türünde, atanabilir bir özelliktir. Bir öğeyi daraltarak iç satır alanının katkıda bulunduğu satırları gizlemek için bu özelliği `true` değerine ayarlayın. Öğeyi genişleterek söz konusu satırları yeniden göstermek için özelliği `false` değerine ayarlayın.
Örnek anahatta dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini özet tablo öğesi koleksiyonundan edin; örneğin `field.getPivotItems().get("fruit")` çağrısını kullanın.
Belirli bir öğeyi denetlemek için şu sırayı izleyin:
1. Örnek özet tablo nesnesini `sheet.getPivotTables().add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category`, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. Özet tablonun satır alanı koleksiyonundan `category` alanının `PivotField` nesnesini edin.
4. Yalnızca `fruit` öğesini daraltmak için `field.getPivotItems().get("fruit").isDetailHidden` özelliğini `true` değerine ayarlayın.
5. Özet tablo düzenini tazelemek için `pivotTable.calculateData()` çağırın.
6. `field.getPivotItems().get("fruit").isDetailHidden` değerini yeniden okuyun ve `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Öğeyi daha sonra genişletmek için `isDetailHidden` özelliğini `false` değerine ayarlayın ve `pivotTable.calculateData()` çağrısını yeniden yapın.
`fruit` öğesini daraltmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` değerindedir; `apple` öğesi `50`, `banana` öğesi `30` ve `cherry` öğesi `25` değerleriyle gösterilir.
- `vegetable` öğesinin alt toplamı `60` değerindedir; `carrot` öğesi `20` ve `potato` öğesi `40` değerleriyle gösterilir.
- `Grand Total` satırında `165` değeri bulunur.
Yalnızca `fruit` öğesi daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırında `105` değeri gösterilir.
- `vegetable` öğesi genişletilmiş durumda kalır ve `60` değerini gösterir. Bu satırda `carrot` öğesi `20`, `potato` öğesi ise `40` değerleriyle gösterilir.
- `Grand Total` değeri `165` olarak kalır.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById("runExample").addEventListener("click", async () => {
                const { AsposeCells } = require("aspose.cells.js");
                const { Workbook, SaveFormat } = AsposeCells;
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const categoryField = pivotTable.rowFields.get(0);
                const fruitItem = categoryField.pivotItems.get("fruit");
                fruitItem.isDetailHidden = true;
                pivotTable.calculateData();
                // The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
                const isDetailHidden = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(isDetailHidden ? "True" : "False"); // This prints: True
                const outputData = workbook.save(SaveFormat.Xlsx);
                if (!outputData || outputData.byteLength === 0) {
                    throw new Error("The output workbook was not created.");
                }
                const blob = new Blob([outputData], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                });
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotItem.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">The fruit pivot item is collapsed. Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.hideAllDetails()` seçili alandaki tüm öğeleri daraltır; `PivotField.showAllDetails()` ise o alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da parametre almaz.
Bu işlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki `product` ayrıntıları etkilenir. Oluşturulan düzeni tazelemek için her işlemden sonra `pivotTable.calculateData()` çağırın.
Bir alanın tamamını denetlemek için şu sırayı izleyin:
1. Aynı örnek özet tabloyu oluşturun; satır alanında sırasıyla `category` ve `product`, veri alanında ise `amount` bulunsun.
2. Özet tablonun satır alanı koleksiyonundan `category` alanının `PivotField` nesnesini edin.
3. Parametre vermeden `categoryField.hideAllDetails()` çağrısını yapın.
4. `pivotTable.calculateData()` çağırın.
5. Yalnızca `fruit` (`105`), `vegetable` (`60`) ve `Grand Total` (`165`) satırlarının kaldığını doğrulayın.
6. Parametre vermeden `categoryField.showAllDetails()` çağrısını yapın.
7. `pivotTable.calculateData()` çağrısını yeniden yapın.
8. Tam anahatin geri yüklendiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen anahatta `fruit` `105`, `apple` `50`, `banana` `30`, `cherry` `25`, `vegetable` `60`, `carrot` `20`, `potato` `40` ve `Grand Total` `165` değerleri yer alır.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Aspose.Cells Example</title>
</head>
<body>
    <h1>Aspose.Cells Example</h1>
    <button id="runExample">Run Example</button>
    <a id="downloadLink" style="display: none;">Download Result</a>
    <div id="result"></div>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const sheet = workbook.worksheets.get(0);
                const cells = sheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = sheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                const categoryField = pivotTable.rowFields.get(0);
                categoryField.hideAllDetails();
                pivotTable.calculateData();
                // Every category item is collapsed after HideAllDetails.
                const fruitHiddenAfterCollapse = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                const vegetableHiddenAfterCollapse = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                categoryField.showAllDetails();
                pivotTable.calculateData();
                // Every category item is expanded again after ShowAllDetails.
                const fruitHiddenAfterExpand = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                const vegetableHiddenAfterExpand = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                document.getElementById("result").innerHTML = `
                    <p style="color: green;">
                        fruit IsDetailHidden after collapse: ${fruitHiddenAfterCollapse ? "True" : "False"}<br />
                        vegetable IsDetailHidden after collapse: ${vegetableHiddenAfterCollapse ? "True" : "False"}<br />
                        fruit IsDetailHidden after expand: ${fruitHiddenAfterExpand ? "True" : "False"}<br />
                        vegetable IsDetailHidden after expand: ${vegetableHiddenAfterExpand ? "True" : "False"}
                    </p>
                    <p style="color: green;">Done! Click the download link to get the result file.</p>
                `;
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotField.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</body>
</html>
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.showDrill`, varsayılan değeri `true` olan bool türünde, standart bir özelliktir. Bu, Excel'deki Özet Tablosu Seçenekleri iletişim kutusundaki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
`showDrill` özelliğini `false` yaparak satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizleyin. Bu özellik, özet tablo tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
`showDrill` yalnızca düğme görünürlüğünü denetler. Hangi özet tablo öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. `enableDrilldown` ile karıştırmayın; `enableDrilldown`, anahat genişletme denetimlerinin görüntülenmesi yerine, kaynak satırlara çift tıklayarak ayrıntıya inme davranışını denetler.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için şu sırayı izleyin:
1. Aynı örnek özet tabloyu oluşturun; satır alanında sırasıyla `category` ve `product`, veri alanında ise `amount` bulunsun.
2. Yeni özet tablonun `showDrill` değerinin `true` olduğunu doğrulayın.
3. `enableDrilldown` değerini değiştirmeden `pivotTable.showDrill` özelliğini `false` değerine ayarlayın.
4. Özet tablo düzenini tazelemek için `pivotTable.calculateData()` çağırın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk özet tablo nesnesini inceleyin ve `showDrill` değerinin `false` kaldığını doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Özet tablo öğeleri mevcut genişletme durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığından, varsayılan genişletilmiş anahat durumu korunur.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        const runButton = document.getElementById('runExample');
        runButton.disabled = true;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            runButton.disabled = false;
            runButton.addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "category";
                worksheet.cells.get("B1").value = "product";
                worksheet.cells.get("C1").value = "amount";
                worksheet.cells.get("A2").value = "fruit";
                worksheet.cells.get("B2").value = "apple";
                worksheet.cells.get("C2").value = 50;
                worksheet.cells.get("A3").value = "fruit";
                worksheet.cells.get("B3").value = "banana";
                worksheet.cells.get("C3").value = 30;
                worksheet.cells.get("A4").value = "vegetable";
                worksheet.cells.get("B4").value = "carrot";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "vegetable";
                worksheet.cells.get("B5").value = "potato";
                worksheet.cells.get("C5").value = 40;
                worksheet.cells.get("A6").value = "fruit";
                worksheet.cells.get("B6").value = "cherry";
                worksheet.cells.get("C6").value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                // A new PivotTable shows the expand/collapse buttons by default.
                console.log(pivotTable.showDrill ? "True" : "False"); // This prints: True
                pivotTable.showDrill = false;
                pivotTable.calculateData();
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const reloadedWorkbook = new Workbook(new Uint8Array(await blob.arrayBuffer()));
                const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                // ShowDrill stays disabled after the workbook is saved and reloaded.
                console.log(reloadedPivotTable.showDrill ? "True" : "False"); // This prints: False
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputShowDrillButtons.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML =
                    '<p style="color: green;">Done! Drill buttons are disabled, and the setting was preserved after saving and reloading. Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablo Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/javascript-cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10'un Gösterilmesi veya Filtrelenmesi](/cells/tr/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenileme](/cells/tr/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}