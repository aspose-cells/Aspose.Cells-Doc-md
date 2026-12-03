---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for JavaScript via C++ kullanarak PivotTable alanı öğelerini göreli hareketler, mutlak konumlar, öğe takasları ve üst düğüm hareketleriyle manuel olarak sıralayın
keywords: Aspose.Cells, JavaScript via C++, Pivot Tablosu, pivot alanı, manuel sıralama, pivot öğeleri, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /tr/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini istedikleri konuma sürüklemesine izin verir. Ortaya çıkan özel sıra, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for JavaScript via C++ 26.11, manuel öğe sırası oluşturmak için birkaç mevcut API sağlar:
- `PivotItem.move(int offset)` bir öğeyi göreli pozisyon sayısına göre yukarı veya aşağı hareket ettirir.
- `PivotItem.position` bir öğenin alanı içindeki sıfır tabanlı konumunu alır veya ayarlar.
- `PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi mevcut konumlarında değiştirir.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` birden fazla alan satır veya sütun bölgesinde iç içe olduğunda, öğeyi üst düğüm içinde hareket ettirir.
Alan öğelerine, alanın `pivotItems` koleksiyonu üzerinden erişilir. Örneğin, `productField.pivotItems.get("cherry")` `product` alanının `cherry` öğesini döndürür.
Bir manuel sıra, alan otomatik olarak sıralanmadığı sürece geçerli olur. Öğenin sırasını değiştirmek PivotTable'ın öğe koleksiyonunu günceller. Görüntülenen PivotTable satırları, `pivotTable.calculateData()` çağrıldığında yeni sırayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler artık kullanılmamalı ve yeni kodlarda kullanılmamalıdır:
- `PivotItem.positionInSameParentNode` artık kullanılmaz. Bir öğeyi üst düğüm içinde taşımak için `pivotTable.moveItem(PivotFieldType, string[], bool, int)` kullanın.
- `PivotItem.move(int offset, bool isSameParent)` artık kullanılmaz. Diğer tüm hareketler için tek parametreli `PivotItem.move(int)` ve üst düğüm içinde hareketler için `pivotTable.moveItem(...)` kullanın.
- `PivotItem.index` artık kullanılmaz. `PivotItem.position` kullanın.
- `PivotItemCollection.changeitemsOrder(int, int)` artık kullanılmaz. `PivotItemCollection.swapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi alfabetik ya da kaynak veri sırasına uymayan iş sırası içinde en iyi okunur.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket sırasını izlemelidir.
- Yalnızca bir öğe yanlış yerde; örneğin yeni bir öğe en üstte ya da en sonda olmalı ve bu öğeyi taşımak tüm alanı sıralamaktan daha verimlidir.
- Satır bölgesinde iki alan iç içe olduğunda, iç alanın öğeleri dış grup içinde farklı bir sıraya ihtiyaç duyar.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.move(int offset)` bir öğenin konumunu mevcut konumuna göre değiştirir:
- Negatif bir ofset öğeyi yukarı taşır.
- Pozitif bir ofset öğeyi aşağı taşır.
- `0` ofset öğeyi mevcut konumunda tutar.
- Eğer bir ofset öğeyi ilk ya da son konumun dışına taşımaya çalışırsa, öğe bir istisna atmak yerine sınırda durur.
Tüm örnekler aşağıdaki kaynak verileri kullanır. Her örnek, Aspose.Cells for JavaScript via C++ kütüphanesini kullanan bağımsız, tam bir programdır; kaynak verileri yeniden oluşturur, kendi çalışma kitabını ve PivotTable'ını oluşturur ve başka bir örneğe bağlı değildir.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Bu adımları izleyerek öğeleri göreli ofsetle taşıyın:
1. Bir çalışma kitabı oluşturun ve `A1:C6` aralığını ortak örnek veriyle doldurun.
2. `ws.pivotTables.add("=A1:C6", 1, 4)` ifadesinin sonucunu bir `PivotTable` değişkenine atayarak doğrudan bir PivotTable oluşturun.
3. `addFieldToArea` metodunu kullanarak `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından `pivotTable.calculateData()` çağırın.
4. `pivotTable.rowFields.get(0)` aracılığıyla `product` alanını alın.
5. `productField.pivotItems.get("cherry").move(-4)` ile `cherry` öğesini en üste taşıyın.
6. `productField.pivotItems.get("banana").move(2)` ile `banana` öğesini iki konum aşağı taşıyın.
7. `pivotTable.calculateData()` tekrar çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.pivotItems.get("banana").position` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. `banana` öğesinin sıfır tabanlı pozisyonu `4`'tır.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Move Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Move Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using move - a negative offset moves the item up
                const productField = pivotTable.rowFields.get(0);
                productField.pivotItems.get("cherry").move(-4);
                productField.pivotItems.get("banana").move(2);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                const bananaPos = productField.pivotItems.get("banana").position;
                console.log(trimmedLabels); // This prints: cherry apple carrot potato banana
                console.log(bananaPos); // This prints: 4
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                    <p>Banana position: ${bananaPos}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByMove.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.position` bir öğenin alanındaki tüm öğeler arasındaki konumunu temsil eden sıfır tabanlı, okuma/yazma tam sayı özelliğidir. Bir konum atamak öğeyi o konuma taşır ve eski ve yeni konumları arasındaki öğeler bir konum kayar.
`0`'dan küçük bir değer ilk konum olarak değerlendirilir. Son geçerli konumun ötesindeki bir değer ise son konum olarak değerlendirilir.
`PivotField.Items` ve `PivotField.OriginalItems` JavaScript via C++ WebAssembly bağlayıcısı tarafından doldurulmaz. Mevcut öğe sırası, alanın `pivotItems` koleksiyonundan doğrudan okunur: `pivotItems.count` öğeleri üzerinden döngü yapın ve her `pivotItems.get(i)` öğesinin `name` değerini alın. Mevcut sıralamayı kaynak veri sırasıyla karşılaştırmak için, ilk manuel taşıma öncesinde adları yakalayın.
Aşağıdaki adımları kullanarak mutlak öğe konumlarını ayarlayın:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve PivotTable'ı oluşturun.
2. `addFieldToArea` ile `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından PivotTable'ı hesaplayın.
3. `product` alanını ve onun `cherry` öğesini alın.
4. `cherry` öğesinin ilk konumunu okuyup yazdırın; bu `4` olacaktır.
5. `cherry.position = 0` atayın.
6. `productField.pivotItems.get("apple").position = 4` atayın.
7. `pivotTable.calculateData()` çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple`. Orijinal kaynak sırası `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`'dır.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Position Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Position Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const productField = pivotTable.rowFields.get(0);
                // The item captions in their current order - the collection itself
                // is reordered by a manual sort
                const order = () => {
                    const names = [];
                    for (let i = 0; i < productField.pivotItems.count; i++) {
                        names.push(productField.pivotItems.get(i).name);
                    }
                    return names.join(" ");
                };
                const originalOrder = order();
                const cherry = productField.pivotItems.get("cherry");
                console.log(cherry.position); // This prints: 4
                // Manual reordering by setting the positions
                cherry.position = 0;
                productField.pivotItems.get("apple").position = 4;
                pivotTable.calculateData();
                const newOrder = order();
                console.log(newOrder); // This prints: cherry banana carrot potato apple
                console.log(originalOrder); // This prints: apple banana carrot potato cherry
                console.log(cherry.position); // This prints: 0
                document.getElementById('result').innerHTML = `
                    <p>Current item order: ${newOrder}</p>
                    <p>Original source order: ${originalOrder}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByPosition.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.swapItem(int index1, int index2)` iki öğeyi tek bir çağrıda değiştirir. `SwapItem`’ın tek aşırı yüklemesidir.
Her iki argüman da alanın mevcut sırasındaki sıfır tabanlı konumlardır. Orijinal kaynak verideki indeksleri göstermezler. Koleksiyon dışı bir indeks düz bir `Error` oluşturur. Aynı indeksi iki kez vermek sıralamayı değiştirmez.
Aşağıdaki adımları izleyerek PivotTable öğelerini değiştirin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve `product` satır bölgesinde, `amount` veri bölgesinde olacak şekilde PivotTable oluşturun.
2. PivotTable'ı hesaplayın ve `productField.pivotItems`’ı bir `PivotItemCollection` olarak alın.
3. Konumları `0` ve `4` değiştirin.
4. Konumları `1` ve `3` değiştirin.
5. `pivotTable.calculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple` şeklindedir.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Swap Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Swap Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using swapItem - the arguments are positions in the
                // current order of the field
                const productField = pivotTable.rowFields.get(0);
                const items = productField.pivotItems;
                items.swapItem(0, 4);
                items.swapItem(1, 3);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                console.log(trimmedLabels); // This prints: cherry potato carrot banana apple
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortBySwap.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
`PivotItem.move` ve `PivotItem.position` alanın tüm öğeleri arasında konumları sayar, üst düğümden bağımsız. Dolayısıyla, `1` göreli ofset başka bir düğüme ait öğeleri atlayabilir.
`pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` öğeleri bir üst düğüm içinde sıralamak için kullanılır:
- `region` alan bölgesini tanımlar ve `AsposeCells.PivotFieldType.Row` veya `AsposeCells.PivotFieldType.Column` olabilir.
- `nodes` dış öğeden taşınan öğeye kadar olan öğe başlıklarının yoludur.
- `fruit`, `cherry` gibi bir yol `fruit` düğmesi içinde `cherry` öğesini tanımlar.
- Tek bir başlık içeren bir yol dış alanın bir öğesine işaret eder.
- `absolute` `true` olduğunda, `offset` düğüm içindeki hedef konumdur: `0` ilk konum, negatif değer son konum, son kardeşin ötesindeki bir değer son konumda durur.
- `absolute` `false` olduğunda, `offset` göreli konum sayısıdır. Negatif değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk ya da son kardeşin dışına bir ofset veya hedef konum sınıra ulaşana kadar durur.
- Yol belirtilen alanda bir öğeyi tanımlamazsa, sıralama değişmez.
`pivotTable.moveItem` bu metodun tek aşırı yüklemesidir.
Aşağıdaki adımları izleyerek iç içe satır alanı düğümlerinde öğeleri yeniden sırala:
1. Çalışma kitabını oluşturun ve `A1:C6` aralığında ortak örnek veriyi doldurun.
2. `ws.pivotTables.add("=A1:C6", 1, 4)` ile PivotTable oluşturun.
3. `addFieldToArea` ile önce `category` ardından `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin.
4. `pivotTable.calculateData()` çağırın.
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)` ile `cherry` öğesini `fruit` düğümünün ilk konumuna taşıyın.
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)` ile `potato` öğesini `vegetable` düğümünde bir konum yukarı taşıyın.
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)` ile dış `vegetable` düğümünü en üste taşıyın.
8. `pivotTable.calculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. Kaydedilen baytları `new Workbook(outputData)` ile yeniden yükleyerek yeniden yüklenen çalışma kitabını alın.
12. `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)` ile yeniden yüklenen PivotTable'ı alın, `calculateData()` çağırın, etiketleri tekrar okuyun ve manuel sıranın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Görüntülenen etiket dizisi yeniden yüklemeden önce ve sonra `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort In Node Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort In Node Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table - the product field is nested under the
                // category field
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual item moves within the row field hierarchy
                pivotTable.moveItem(PivotFieldType.Row, ["fruit", "cherry"], true, 0);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable", "potato"], false, -1);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable"], true, 0);
                pivotTable.calculateData();
                // Read the rendered row labels
                const t = pivotTable.tableRange1;
                let labels = "";
                for (let row = t.startRow + 1; row < t.endRow; row++) {
                    labels += cells.get(row, t.startColumn).stringValue + " ";
                }
                console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${labels.trim()}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortInNode.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
                // Reload the saved data and verify that the ordering persisted
                const reloadedWorkbook = new Workbook(outputData);
                const reloadedPivot = reloadedWorkbook.worksheets.get(0).pivotTables.get(0);
                reloadedPivot.calculateData();
                const rt = reloadedPivot.tableRange1;
                let reloadedLabels = "";
                for (let row = rt.startRow + 1; row < rt.endRow; row++) {
                    reloadedLabels += reloadedWorkbook.worksheets.get(0).cells.get(row, rt.startColumn).stringValue + " ";
                }
                console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML += `
                    <p>Labels after reload: ${reloadedLabels.trim()}</p>
                `;
            });
        </script>
    </body>
</html>
```

{{% alert color="primary" %}}
Manuel bir sıra, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` veya `PivotField.sortBy(AsposeCells.SortOrder.Descending)` çağrısı manuel sırayı geçersiz kılar. `PivotField.sortBy(AsposeCells.SortOrder.Natural)` çağrısı manuel sıraya geri döner.
Sütun alanları satır alanlarıyla aynı `pivotTable.moveItem` çağrılarını kullanır. Örneğin, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` `Q2` öğesini önündeki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/javascript-cpp/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/javascript-cpp/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}