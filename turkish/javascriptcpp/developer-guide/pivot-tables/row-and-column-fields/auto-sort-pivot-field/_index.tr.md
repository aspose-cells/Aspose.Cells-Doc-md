---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Bir Excel özet tablosundaki pivot alanının etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralanacağını ve Aspose.Cells for JavaScript via C++ kullanılarak otomatik sıralama ayarlarının nasıl okunacağını öğrenin.
keywords: Aspose.Cells, JavaScript via C++, özet tablo, otomatik sıralama, PivotField, sortBy, SortOrder, sortSetting, genel toplam, JavaScript, Excel özet tablo
type: docs
weight: 110
url: /tr/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında tutar. Aspose.Cells, Excel özet tablosunun **AutoSort** seçenekleriyle eşleşen `pivotField.sortBy` metotları aracılığıyla bir pivot alanının öğelerini otomatik olarak sıralayabilir:
- `pivotField.sortBy(SortOrder)`, öğeleri etiketlerine göre sıralar; bu işlem etikete göre sıralamadır.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. `cellName` argümanına `null` vererek öğeleri genel toplamlara göre sıralayın veya değer sütunu ya da değer satırı içindeki bir hücrenin adını belirterek öğeleri yalnızca seçilen sütun veya satıra göre sıralayın.
- `pivotField.sortSetting`, uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür.
`fieldSortedBy` argümanı, öğelerin sıralanmasında kullanılan veri alanının sıfırdan başlayan dizinidir. Dolayısıyla `0`, veri bölgesindeki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrder`, `Ascending`, `Descending` ve `Natural` değerlerini sunar; `Natural` öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo alanının yeni öğe sırasını yansıtması için `pivotTable.calculateData()` metodunu çağırın. Alanın pivot öğeleri koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablo alanında görüntülenen hücreleri okur.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` ve `pivotField.nonAutoSortDefault` kullanımdan kaldırılmıştır. İki argümanlı `sortBy(SortOrder, number)` aşırı yüklemesi ve dört argümanlı `sortBy(SortOrder, number, PivotLineType, cellName)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine, tek argümanlı ve üç argümanlı `sortBy` metotlarını `pivotField.sortSetting` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu hızlıca incelemek zordur. Satır alanını etikete göre alfabetik sıralamak, kararlı ve öngörülebilir bir düzen sağlar.
- En güçlü sonuçları üreten öğelerin başta yer aldığı satış raporları daha kolay değerlendirilir. Bir satır alanını veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı en üste taşır.
- Bir özet tabloda alan, sütun bölgesine yerleştirildiğinde, gerekli sıralama çoğu zaman yalnızca tek bir satırla ilgili olabilir; örneğin tek bir çeyreğin veya tek bir bölgenin değerleri. Seçili bir satır veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `pivotField.sortSetting` üzerinden mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`pivotField.sortBy(SortOrder)`, bir pivot alanının öğelerini etiketlerine göre sıralar. Bir satır alanına uygulandığında, `pivotTable.calculateData()` çağrıldıktan sonra satır etiketleri alfabetik olarak artan düzende görünür.
Örnek veri, kaynak sırası alfabetik olmayan üç bölgeden oluşur: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Etikete göre bir satır alanını sıralamak için aşağıdaki sırayı kullanın:
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` ile örnek özet tabloyu oluşturun ve döndürülen `pivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır bölgesine ve `sales` alanını veri bölgesine ekleyin.
3. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.sortBy(SortOrder.Ascending)` metodunu çağırın.
5. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sırası olan `West`, `East`, `North` düzeninden aşağıda gösterilen alfabetik düzene değişir.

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.sortBy(AsposeCells.SortOrder.Ascending);
                pivotTable.calculateData();
                // The rendered row labels follow the sorted captions.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += worksheet.cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                labels = labels.trim();
                console.log(labels); // This prints: East North West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByLabel.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">' + labels + '</p>' +
                    '<p>Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırması içeriyorsa, tek argümanlı `sortBy(SortOrder)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı etikete göre sıralamaya geri almaz. Hangi modun etkin olduğunu doğrulamak için `pivotField.sortSetting.isSortByLabels` özelliğini denetleyin.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)`, bir pivot alanının öğelerini etiketler yerine bir veri alanının değerlerine göre sıralar. `cellName` `null` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veride elde edilen bölge toplamları, `West` için `60`, `East` için `70` ve `North` için `80` değerleridir. Bu nedenle genel toplamlara göre azalan sıralama, `North` bölgesini en üste taşır.
Genel toplamlara göre bir satır alanını sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanı satır bölgesinde bulunacak ve `sales` tek veri alanı olacak şekilde aynı örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. `0` dizinindeki veri alanının genel toplamlarına göre bölgeleri sıralamak için `regionField.sortBy(SortOrder.Descending, 0, null)` metodunu çağırın.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` düzeninden aşağıdaki sıralamaya değişir.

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                // fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
                regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                pivotTable.calculateData();
                // North totals 80, East totals 70, and West totals 60.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                const sortedLabels = labels.trim();
                console.log(sortedLabels); // This prints: North East West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByGrandTotal.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    `<p>Regions sorted by descending grand total: <strong>${sortedLabels}</strong></p>` +
                    '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Üç argümanlı aşırı yükleme, `cellName` belirli bir sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri bu seçili sütun veya satırın değerlerine göre sıralar. Satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir. Bu hücre bir gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olabilir; Aspose.Cells hücreyi ilgili sütuna çözer. Sütun alanı için değer satırında da aynı durum geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo alanının dışındaki bir hücre, argüman aralık dışı hatasına neden olur.
Örnekte `quarter` alanı sütun bölgesine yerleştirilir. Görüntülenen özet tablo `E2` hücresinden başlar; bu nedenle çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` arasında yer alır ve genel toplam satırı `7`. satırdır. `G` sütunu `Q2` değerlerini içerir; bu nedenle `G7`, `Q2` sütununun genel toplam hücresidir.
Seçili bir sütuna göre bir satır alanını sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanını satır bölgesine, `quarter` alanını sütun bölgesine ve `sales` alanını veri bölgesine yerleştirerek örnek özet tabloyu oluşturun.
2. Özet tablo gövdesinin oluşması için `pivotTable.calculateData()` metodunu bir kez çağırın.
3. Bölgeleri `Q2` sütununun değerlerine göre sıralamak için `regionField.sortBy(SortOrder.Descending, 0, "G7")` metodunu çağırın.
4. `pivotTable.calculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki sırayı üretir.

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
        });
        document.getElementById('runExample').addEventListener('click', async () => {
            const workbook = new Workbook();
            const worksheet = workbook.worksheets.get(0);
            const cells = worksheet.cells;
            cells.get("A1").value = "region";
            cells.get("B1").value = "quarter";
            cells.get("C1").value = "sales";
            cells.get("A2").value = "West";
            cells.get("B2").value = "Q1";
            cells.get("C2").value = 40;
            cells.get("A3").value = "East";
            cells.get("B3").value = "Q1";
            cells.get("C3").value = 10;
            cells.get("A4").value = "West";
            cells.get("B4").value = "Q2";
            cells.get("C4").value = 20;
            cells.get("A5").value = "East";
            cells.get("B5").value = "Q2";
            cells.get("C5").value = 60;
            cells.get("A6").value = "North";
            cells.get("B6").value = "Q1";
            cells.get("C6").value = 30;
            cells.get("A7").value = "North";
            cells.get("B7").value = "Q2";
            cells.get("C7").value = 50;
            const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
            pivotTable.calculateData();
            const regionField = pivotTable.rowFields.get(0);
            // G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
            regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
            pivotTable.calculateData();
            // East has 60, North has 50, and West has 20 in the Q2 column.
            let labels = "";
            const tableRange = pivotTable.tableRange1;
            for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
                labels += cells.get(row, tableRange.startColumn).stringValue + " ";
            }
            labels = labels.trim();
            console.log(labels); // This prints: East North West
            document.getElementById('result').textContent = labels;
            const outputData = workbook.save(SaveFormat.Xlsx);
            const blob = new Blob([outputData]);
            const downloadLink = document.getElementById('downloadLink');
            downloadLink.href = URL.createObjectURL(blob);
            downloadLink.download = "outputAutoSortBySelectedColumn.xlsx";
            downloadLink.style.display = "block";
            document.getElementById('result').innerHTML +=
                '<p style="color: green;">Done! Click the download link to get the result file.</p>';
        });
    </script>
</html>
```

Bir sütun alanı da aynı şekilde sıralanır; ancak bu durumda seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütununda, `West` satırı ise `4` satırında bulunur; dolayısıyla `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralama `Q1` etiketini `Q2` etiketinden önce yerleştirir.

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
            document.getElementById("runExample").addEventListener("click", () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const quarterField = pivotTable.columnFields.get(0);
                // H4 is the grand-total cell of the West row, so quarters rank by West values.
                quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
                pivotTable.calculateData();
                // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
                let headers = "";
                const tableRange = pivotTable.tableRange1;
                const headerRow = tableRange.startRow + 1;
                for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
                    headers += worksheet.cells.get(headerRow, col).stringValue + " ";
                }
                const printedHeaders = headers.trim();
                console.log(printedHeaders); // This prints: Q1 Q2 Grand Total
                document.getElementById("result").innerHTML =
                    "<p>" + printedHeaders + "</p>" +
                    "<p style=\"color: green;\">Done! Click the download link to get the result file.</p>";
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortBySelectedRow.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</html>
```

## **Otomatik Sıralama Ayarlarını Alma**
`pivotField.sortSetting`, alana şu anda uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri alanın sıralama biçimini bildirir:
- `sortType`, sıralama yönünü döndürür: `Ascending` için `0`, `Descending` için `1` ve öğeleri kaynak sırasında tutan `Natural` için `2`. Yeni bir alan `2` değerini bildirir.
- `isSortByLabels`, öğeler etiketlerine göre sıralanıyorsa `1`, aksi takdirde `0` değerini döndürür.
- `sortBy`, değerleriyle öğeleri sıralayan veri alanının sıfırdan başlayan dizinini veya alan etiketlere göre sıralanıyorsa `-1` değerini döndürür.
- `cell`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etiket sıralamalarında ve genel toplam sıralamalarında boş bir dize döndürür. Aşağıdaki örnekte görüldüğü gibi `JSON.stringify(cell)` çıktısı `""` olur.
- `lineTypeSortedBy`, öğeler genel toplamlara göre sıralandığında `2` (`GrandTotal`), seçili bir satır veya sütuna göre sıralandığında `0` (`Regular`) değerini döndürür. Etiket sıralaması da `2` bildirdiğinden, modları birbirinden ayırt etmek için `isSortByLabels` üyesi kullanılır.
- `isSimpleSort`, yeni bir alan için `1` döndürür ve `sortBy` metotları uygulandıktan sonra da `1` olarak kalır.
Yapılandırma `PivotTable` ile birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>Aspose.Cells PivotTable Auto Sort Example</title>
    </head>
    <body>
        <h1>Aspose.Cells PivotTable Auto Sort Example</h1>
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
                    const worksheet = workbook.worksheets.get(0);
                    const cells = worksheet.cells;
                    cells.get("A1").value = "region";
                    cells.get("B1").value = "quarter";
                    cells.get("C1").value = "sales";
                    cells.get("A2").value = "West";
                    cells.get("B2").value = "Q1";
                    cells.get("C2").value = 40;
                    cells.get("A3").value = "East";
                    cells.get("B3").value = "Q1";
                    cells.get("C3").value = 10;
                    cells.get("A4").value = "West";
                    cells.get("B4").value = "Q2";
                    cells.get("C4").value = 20;
                    cells.get("A5").value = "East";
                    cells.get("B5").value = "Q2";
                    cells.get("C5").value = 60;
                    cells.get("A6").value = "North";
                    cells.get("B6").value = "Q1";
                    cells.get("C6").value = 30;
                    cells.get("A7").value = "North";
                    cells.get("B7").value = "Q2";
                    cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                    pivotTable.calculateData();
                    const setting = regionField.sortSetting;
                    console.log(setting.sortType); // This prints: 1
                    console.log(setting.isSortByLabels); // This prints: 0
                    console.log(setting.sortBy); // This prints: 0
                    console.log(JSON.stringify(setting.cell)); // This prints: ""
                    console.log(setting.lineTypeSortedBy); // This prints: 2
                    console.log(setting.isSimpleSort); // This prints: 1
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    // The auto sort configuration survives saving and reloading the workbook.
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedSetting = reloadedWorkbook.worksheets
                        .get(0)
                        .pivotTables.get(0)
                        .rowFields.get(0)
                        .sortSetting;
                    console.log(reloadedSetting.sortType); // This prints: 1
                    const downloadLink = document.getElementById("downloadLink");
                    const blob = new Blob([outputData], {
                        type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                    });
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputAutoSortSettings.xlsx";
                    downloadLink.style.display = "block";
                    const details = [
                        `setting.sortType = ${setting.sortType}`,
                        `setting.isSortByLabels = ${setting.isSortByLabels}`,
                        `setting.sortBy = ${setting.sortBy}`,
                        `setting.cell = ${JSON.stringify(setting.cell)}`,
                        `setting.lineTypeSortedBy = ${setting.lineTypeSortedBy}`,
                        `setting.isSimpleSort = ${setting.isSimpleSort}`,
                        `reloadedSetting.sortType = ${reloadedSetting.sortType}`
                    ].join("\n");
                    document.getElementById("result").innerHTML =
                        '<p style="color: green;">Done! Click the download link to get the result file.</p>' +
                        '<pre style="white-space: pre-wrap;"></pre>';
                    document.querySelector("#result pre").textContent = details;
                });
            });
        </script>
    </body>
</html>
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/javascript-cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Göster veya Filtrele](/cells/tr/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}