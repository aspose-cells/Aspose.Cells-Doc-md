---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Ana hat biçimi, kompakt biçim, tablo biçimi ve özet tabloda yapılandırılabilir alt toplamlar aracılığıyla Aspose.Cells for JavaScript via C++ kullanarak iç içe özet tabloların satır alanı düzenlerini nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, JavaScript via C++, özet tablo, özet tablo alanı, showInOutlineForm, showInCompactForm, showSubtotalAtTop, ana hat biçimi, kompakt biçim, tablo biçimi, alt toplamlar
type: docs
weight: 130
url: /tr/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
İki veya daha fazla alan bir özet tablonun satır alanına yerleştirildiğinde, örneğin `region` alanının `quarter` alanının üzerine yerleştirilmesi durumunda, iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar Aspose.Cells for JavaScript via C++ 26.11 ile doğrulanmıştır.
Aspose.Cells, bu iç içe yerleşimi dış `PivotField` alanının okunabilir ve yazılabilir üç Boolean özelliğiyle denetler. Bu özellikler, Excel'in Alan Ayarları iletişim kutusundaki **Düzen ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `showInOutlineForm`: **Öğe etiketlerini ana hat biçiminde göster**
- `showInCompactForm`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `showSubtotalAtTop`: **Alt toplamları grubun üst kısmında göster**
- **`PivotField.showInOutlineForm`**
  - Bu, okunabilir ve yazılabilir bir Boolean özelliktir.
  - Yeni oluşturulan bir özet tabloda bu özelliğin varsayılan değeri `true` olur.
  - Bu özelliği `false` olarak ayarlamak ana hat düzenini devre dışı bırakır ve tablo düzenini oluşturur.
  - Tablo düzeninde ilk iç öğe satırını dış etiketle paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir alt toplam satırıyla sonlanır.
- **`PivotField.showInCompactForm`**
  - Bu, okunabilir ve yazılabilir bir Boolean özelliktir.
  - Yeni oluşturulan bir özet tabloda bu özelliğin varsayılan değeri `true` olur.
  - Özellik `true` olduğu sürece, iç alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - Bu özelliği `false` olarak ayarlamak, iç alan için ayrı bir sütun oluşturur ve kompakt olmayan ana hat biçimini gösterir.
  - Kompakt biçim, ana hat düzeninin bir alt modudur. Bu nedenle `showInCompactForm` yalnızca `showInOutlineForm` değeri `true` olduğu sürece görüntülemeyi etkiler.
- **`PivotField.showSubtotalAtTop`**
  - Bu, okunabilir ve yazılabilir bir Boolean özelliktir.
  - Yeni oluşturulan bir özet tabloda bu özelliğin varsayılan değeri `true` olur.
  - Değeri `true` olduğunda, dış öğenin alt toplamı grubun üstünde, öğenin kendi satırında görünür.
  - Bu özelliği `false` olarak ayarlamak, alt toplamı grubun ayrıntı satırlarından sonra, öğe adı ve `Total` sözcüğüyle etiketlenen ayrı bir satıra taşır; örneğin `West Total`.

{{% alert color="primary" %}}
Bu üç özellik birbiriyle etkileşimlidir. `showInCompactForm` yalnızca `showInOutlineForm` değeri `true` olduğu sürece görüntülemeyi etkiler; `showInOutlineForm = false` ile oluşturulan tablo düzeninde ise alt toplam satırları, `showSubtotalAtTop` değerinden bağımsız olarak grupların altında gösterilir.
{{% /alert %}}

Bu özellikleri, öğeleri iç alanı içeren dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen özet tablo aralığının yeni düzeni yansıtması için `pivotTable.calculateData()` çağrısını yapın. Özellik değerleri özet tablo tanımında saklanır; çalışma kitabı kaydedildikten ve yeniden yüklendikten sonra korunur.
Aspose.Cells ayrıca parametre almayan, tüm tabloya yönelik kısayollar sağlar:
- `PivotTable.showInCompactForm()` her satır alanı için ana hat biçimini ve kompakt biçimi etkinleştirir.
- `PivotTable.showInOutlineForm()` her satır alanı için ana hat biçimini etkinleştirir ve kompakt biçimi devre dışı bırakır.
- `PivotTable.showInTabularForm()` her satır alanı için her iki biçimi de devre dışı bırakır.
`showInTabularForm()` bir `PivotTable` yöntemidir. Tek bir alan için tablo düzenine geçmek üzere ilgili alanın `showInOutlineForm` özelliğini `false` olarak ayarlayın.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe satır alanı içeren bir rapor, her alan bir sütun kapladığı için ana hat biçiminde daha geniş görünür. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablo biçiminde bir liste oluşturma:** Bazı okuyucular, her grubun dış etiket ve ilk iç öğe ile yan yana başladığı, kalan ayrıntı satırlarıyla devam ettiği ve ayrı bir alt toplam satırıyla sonlandığı listeleri tercih eder. Ana hat düzenini devre dışı bırakmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunda her alt toplamın grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `showSubtotalAtTop` özelliğini `false` olarak ayarlamak her alt toplamı grubun altına taşır.

## **İç İçe Etiketleri Ayrı Sütunda Gösterme**
`PivotField.showInCompactForm`, iç alanın etiketlerinin dış alanın etiketleriyle aynı sütunda bulunup bulunmayacağını denetler. Aspose.Cells ile oluşturulan bir özet tablo kompakt biçimle başlar.
1. Örnek çalışma kitabını ve özet tabloyu oluşturun.
2. Satır alanına önce `region`, ardından `quarter` alanını ekleyin, veri alanına `sales` alanını ekleyin ve `calculateData()` çağrısını yapın.
3. Varsayılan kompakt düzeni, görüntülenen hücrelerden okuyun.
4. `pivotTable.rowFields.get(0)` üzerinde `showInCompactForm` değerini `false` olarak ayarlayın, ardından yeniden `calculateData()` çağrısını yapın.
5. Ana hat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2` hücresi `Row Labels` içerir.
- `E4` hücresi `Q1` içerir.
- `F3` hücresi `60` içerir.
- Çeyrek etiketi, bölge etiketleriyle aynı E sütununda bulunur; değerler ise F sütunundadır.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`showInCompactForm` değeri `false` olarak ayarlandıktan sonra, iç alan etiketleri ayrı bir sütuna taşınırken ana hat düzeni etkin kalır. Düzen şu şekilde olur:
- `F2` hücresi `quarter` içerir.
- `F4` hücresi `Q1` içerir.
- `G3` hücresi `60` içerir.
- İç alan etiketleri artık F sütununda, değerler ise G sütununda bulunur.
- Görüntülenen özet tablo alanı `E2:G12` aralığına genişler.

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
                console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                regionField.showInCompactForm = false;
                pivotTable.calculateData();
                console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
                console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q1
                console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 60
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldOutlineForm.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Ana Hat Düzenini Kapatma**
`PivotField.showInOutlineForm`, alanın ana hat düzenini kullanıp kullanmadığını denetler. Bu özelliği `false` olarak ayarlamak ana hat düzenini devre dışı bırakır ve tablo düzenini oluşturur:
- İlk iç öğe, dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir alt toplam satırıyla sonlanır.
- `showInCompactForm`, `showInOutlineForm` değeri `false` olduğu sürece etkisizdir; bu nedenle örnekte varsayılan değerinde bırakılır.
1. Aynı örnek özet tabloyu baştan oluşturun.
2. `pivotTable.rowFields.get(0)` üzerinde `showInOutlineForm` değerini `false` olarak ayarlayın ve `calculateData()` çağrısını yapın.
3. Tablo düzenini, görüntülenen hücrelerden okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablo düzeni `E2:G12` aralığını kaplar. Başlıklar `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter` ve `G2` hücresinde `Sum of sales` olarak yer alır.
West grubu 3–5. satırları kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `Q1` ve `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. Bölge etiketi 4. satırda bulunmaz.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
East grubu 6–8. satırları kaplar:
- `E6` hücresinde `East`, `F6` hücresinde `Q1` ve `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
North grubu 9–11. satırları kaplar:
- `E9` hücresinde `North`, `F9` hücresinde `Q1` ve `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Ayrı alt toplam satırları, bu düzende `showSubtotalAtTop` değerinden bağımsız olarak grupların altında görünür.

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.showInOutlineForm = false;
                pivotTable.calculateData();
                const outputLines = [];
                const printCell = (address) => {
                    const line = address + ": " + worksheet.cells.get(address).stringValue;
                    outputLines.push(line);
                    console.log(line);
                };
                printCell("E2"); // This prints: E2: Row Labels
                printCell("F2"); // This prints: F2: quarter
                printCell("G2"); // This prints: G2: Sum of sales
                printCell("E3"); // This prints: E3: West
                printCell("F3"); // This prints: F3: Q1
                printCell("G3"); // This prints: G3: 40
                printCell("F4"); // This prints: F4: Q2
                printCell("G4"); // This prints: G4: 20
                printCell("E5"); // This prints: E5: West Total
                printCell("G5"); // This prints: G5: 60
                printCell("E6"); // This prints: E6: East
                printCell("F6"); // This prints: F6: Q1
                printCell("G6"); // This prints: G6: 10
                printCell("F7"); // This prints: F7: Q2
                printCell("G7"); // This prints: G7: 60
                printCell("E8"); // This prints: E8: East Total
                printCell("G8"); // This prints: G8: 70
                printCell("E9"); // This prints: E9: North
                printCell("F9"); // This prints: F9: Q1
                printCell("G9"); // This prints: G9: 30
                printCell("F10"); // This prints: F10: Q2
                printCell("G10"); // This prints: G10: 50
                printCell("E11"); // This prints: E11: North Total
                printCell("G11"); // This prints: G11: 80
                printCell("E12"); // This prints: E12: Grand Total
                printCell("G12"); // This prints: G12: 210
                const result = document.getElementById('result');
                result.textContent = '';
                const pre = document.createElement('pre');
                pre.style.whiteSpace = 'pre-wrap';
                pre.textContent = outputLines.join('\n');
                result.appendChild(pre);
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldTabularLayout.xlsx";
                downloadLink.style.display = "block";
                const doneMessage = document.createElement('p');
                doneMessage.style.color = "green";
                doneMessage.textContent = "Done! Click the download link to get the result file.";
                result.appendChild(doneMessage);
            });
        });
    </script>
</html>
```

## **Alt Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.showSubtotalAtTop`, dış öğenin alt toplamının konumunu denetler. Varsayılan kompakt düzende bu özelliğin değeri `true` olur ve bir bölgenin alt toplamı, grubun üstünde bölgenin kendi satırında görünür. Özellik `false` olduğunda bölge satırı etiketini korur ancak değer içermez; ayrıntı satırları gelir ve `West Total` gibi ayrı bir satır grubu kapatır.
1. Örnek özet tabloyu baştan oluşturun ve `calculateData()` çağrısını yapın.
2. `regionField.showSubtotalAtTop` değerini yazdırın ve varsayılan düzende alt toplamların üstte konumlandığı yerleşimi göstermek için `F3` hücresini okuyun.
3. `regionField.showSubtotalAtTop` değerini `false` olarak ayarlayın ve yeniden `calculateData()` çağrısını yapın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `rowFields.get(0)` çağrısını yeniden yapın ve ayarın özet tablo tanımında saklandığını göstermek için `showSubtotalAtTop` değerini okuyun.
Değişiklikten önce özet tablo alanı `E2:F12` aralığını kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablo alanı `E2:F15` aralığını kaplar:
- `E3` hücresinde `West` değeri kalır, ancak `F3` hücresi boştur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total`, `F6` hücresinde `60` bulunur.
- East grubu 7–10. satırları kaplar ve 10. satırda `East Total` etiketiyle `70` değeriyle sonlanır.
- North grubu 11–14. satırları kaplar ve 14. satırda `North Total` etiketiyle `80` değeriyle sonlanır.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Ayrı alt toplam satırları her grubun altında bulunur. Üç bölge grubunun her biri bir alt toplam satırı kazandığından özet tablo alanı üç satır daha uzun olur.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Pivot Field Subtotals at Bottom Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Pivot Field Subtotals at Bottom Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                const { Workbook, SaveFormat } = AsposeCells;
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    worksheet.cells.get("A1").value = "region";
                    worksheet.cells.get("B1").value = "quarter";
                    worksheet.cells.get("C1").value = "sales";
                    worksheet.cells.get("A2").value = "West";
                    worksheet.cells.get("B2").value = "Q1";
                    worksheet.cells.get("C2").value = 40;
                    worksheet.cells.get("A3").value = "East";
                    worksheet.cells.get("B3").value = "Q1";
                    worksheet.cells.get("C3").value = 10;
                    worksheet.cells.get("A4").value = "West";
                    worksheet.cells.get("B4").value = "Q2";
                    worksheet.cells.get("C4").value = 20;
                    worksheet.cells.get("A5").value = "East";
                    worksheet.cells.get("B5").value = "Q2";
                    worksheet.cells.get("C5").value = 60;
                    worksheet.cells.get("A6").value = "North";
                    worksheet.cells.get("B6").value = "Q1";
                    worksheet.cells.get("C6").value = 30;
                    worksheet.cells.get("A7").value = "North";
                    worksheet.cells.get("B7").value = "Q2";
                    worksheet.cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: True
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
                    regionField.showSubtotalAtTop = false;
                    pivotTable.calculateData();
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: False
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    const f3 = worksheet.cells.get("F3").stringValue;
                    console.log("F3 is empty: " + (f3 === "" ? "True" : "False")); // This prints: F3 is empty: True
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
                    console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
                    console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
                    const f7 = worksheet.cells.get("F7").stringValue;
                    console.log("F7 is empty: " + (f7 === "" ? "True" : "False")); // This prints: F7 is empty: True
                    console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
                    console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
                    console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
                    console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
                    console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
                    console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
                    console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
                    const f11 = worksheet.cells.get("F11").stringValue;
                    console.log("F11 is empty: " + (f11 === "" ? "True" : "False")); // This prints: F11 is empty: True
                    console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
                    console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
                    console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
                    console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
                    console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
                    console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
                    console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
                    console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    const blob = new Blob([outputData]);
                    const downloadLink = document.getElementById("downloadLink");
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputPivotFieldSubtotalsAtBottom.xlsx";
                    downloadLink.style.display = "block";
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                    const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                    const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop after reload: " + (reloadedRegionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop after reload: False
                    document.getElementById("result").innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
                });
            });
        </script>
    </body>
</html>
```

## **İlgili Makaleler**
- [Özet Tablo Alanını Otomatik Sırala](/cells/tr/javascript-cpp/auto-sort-pivot-field/)
- [Özet Tablo Alanını Elle Sırala](/cells/tr/javascript-cpp/manual-sort-pivot-field/)
- [Özet Tablo Alanı Öğelerini Genişlet ve Daralt](/cells/tr/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Özet Tablosunda Özet Tablo Alanlarını Gruplandır](/cells/tr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablo Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}