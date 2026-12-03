---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: ترتيب يدوي لعناصر حقل جدول محوري في Aspose.Cells for JavaScript via C++ باستخدام التحركات النسبية، المواضع المطلقة، تبديل العناصر، وتحركات عقدة الأب.
keywords: Aspose.Cells, JavaScript via C++, جدول محوري, حقل محوري, ترتيب يدوي, عناصر محورية, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ar/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل جدول محوري إلى أي موضع. يمكن أن يختلف الترتيب المخصص الناتج عن ترتيب البيانات المصدر أو الترتيب الأبجدي.
Aspose.Cells for JavaScript via C++ 26.11 يوفر عدة واجهات برمجة تطبيقات حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` ينقل العنصر للأعلى أو الأسفل بعدد نسبي من المواضع.
- `PivotItem.position` يحصل على أو يعيّن الموضع الصفري (zero-based) للعنصر داخل حقله.
- `PivotItemCollection.swapItem(int index1, int index2)` يبدّل عنصرين في مواضعهما الحالية.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` ينقل عنصرًا داخل العقدة الأب عندما تكون عدة حقول متداخلة في مساحة الصف أو العمود.
يتم الوصول إلى عناصر الحقل من خلال مجموعة `pivotItems` الخاصة بالحقل. على سبيل المثال، `productField.pivotItems.get("cherry")` تُرجع العنصر `cherry` لحقل `product`.
يُحترم الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. تغيير ترتيب العناصر يُحدِّث مجموعة عناصر جدول Pivot. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivotTable.calculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.positionInSameParentNode` مهجور. استخدم `pivotTable.moveItem(PivotFieldType, string[], bool, int)` لنقل عنصر داخل العقدة الأب.
- `PivotItem.move(int offset, bool isSameParent)` مهجور. استخدم النسخة ذات المعامل الواحد `PivotItem.move(int)` لجميع التحركات الأخرى و`pivotTable.moveItem(...)` للتحركات داخل عقدة الأب.
- `PivotItem.index` مهجور. استخدم `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` مهجور. استخدم `PivotItemCollection.swapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يُقرأ حقل الحالة أو الأولوية بأفضل شكل بترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا ترتيب البيانات المصدر.
- يجب أن يتبع التقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- عنصر واحد فقط في غير مكانه، مثل عنصر جديد يجب أن يكون في الأعلى أو الأسفل، وتكون عملية نقل هذا العنصر أكثر فاعلية من فرز الحقل كاملًا.
- يتم تداخل حقلين في مساحة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر نسبيًا إلى موضعه الحالي:
- إنزاحة سلبية تنقل العنصر للأعلى.
- إنزاحة إيجابية تنقل العنصر للأسفل.
- إنزاحة `0` تترك العنصر في موضعه الحالي.
- إذا كانت الإنزاحة ستحرك العنصر خارج أول أو آخر موضع، يتوقف العنصر عند ذلك الحد بدلًا من رمي استثناء.
جميع الأمثلة تستخدم البيانات المصدر التالية. كل مثال برنامج كامل مستقل يستخدم مكتبة Aspose.Cells for JavaScript via C++، يعيد إنشاء البيانات المصدر، وينشئ المصنف وجدول Pivot الخاص به، ولا يعتمد على مثال آخر.
| الصف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لنقل العناصر بإنزاحة نسبية:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` ببيانات العينة المشتركة.
2. أنشئ جدول Pivot مباشرةً عبر إسناد نتيجة `ws.pivotTables.add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `addFieldToArea` لإضافة `product` إلى مساحة الصفوف و`amount` إلى مساحة البيانات، ثم استدعِ `pivotTable.calculateData()`.
4. احصل على حقل `product` عبر `pivotTable.rowFields.get(0)`.
5. انقل `cherry` إلى القمة باستخدام `productField.pivotItems.get("cherry").move(-4)`.
6. انقل `banana` للأسفل بموقعين باستخدام `productField.pivotItems.get("banana").move(2)`.
7. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق جدول Pivot.
8. اطبع التسميات المعروضة و`productField.pivotItems.get("banana").position`.
9. احفظ المصنف باسم `outputManualSortByMove.xlsx`.
التسلسل الناتج للعنصر هو `cherry apple carrot potato banana`. الموضع الصفري لـ `banana` هو `4`.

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

## **تعيين الموضع المطلق لعنصر**
`PivotItem.position` خاصية صحيحة (int) قابلة للقراءة والكتابة تمثل موضع العنصر بين جميع عناصر الحقل، وتُحسب من الصفر. تعيين موضع يتحرك العنصر إلى ذلك الموضع، والعناصر بين الموضع القديم والجديد تنزاح بمقدار واحد.
القيمة الأقل من `0` تُعامل كأول موضع. القيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.Items` و `PivotField.OriginalItems` غير مُعبّأة بواسطة ربط WebAssembly الخاص بـ JavaScript عبر C++. يتم قراءة ترتيب العناصر الحالي مباشرةً من مجموعة `pivotItems` الخاصة بالحقل: تكرار عدد `pivotItems.count` من العناصر وأخذ `name` من كل `pivotItems.get(i)`. للمقارنة بين الترتيب الحالي وترتيب البيانات المصدر، احصل على الأسماء قبل أول حركة يدوية.
استخدم الخطوات التالية لتعيين مواضع العناصر المطلقة:
1. أنشئ المصنف، واملأ بيانات العينة المشتركة، وإنشئ جدول Pivot.
2. استخدم `addFieldToArea` لإضافة `product` إلى مساحة الصفوف و`amount` إلى مساحة البيانات، ثم احسب جدول Pivot.
3. احصل على حقل `product` وعنصره `cherry`.
4. اقرأ واطبع الموضع الأولي لـ `cherry`، وهو `4`.
5. عيّن `cherry.position = 0`.
6. عيّن `productField.pivotItems.get("apple").position = 4`.
7. استدعِ `pivotTable.calculateData()`.
8. اطبع ترتيب العناصر الحالي وترتيب المصدر الأصلي.
9. اطبع الموضع النهائي لـ `cherry`.
10. احفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يبقى ترتيب المصدر الأصلي `apple banana carrot potato cherry`، والموضع النهائي لـ `cherry` هو `0`.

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

## **تبديل عنصرين**
`PivotItemCollection.swapItem(int index1, int index2)` يبدّل عنصرين في استدعاء واحد. هو التحميل الزائد الوحيد لـ `SwapItem`.
كلا المعاملين هما مواضع تُحسب من الصفر في الترتيب الحالي للحقل. لا يشيران إلى الفهارس في بيانات المصدر الأصلية. فهرس خارج المجموعة يسبب `Error` بسيط. استخدام نفس الفهرس مرتين يترك الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر جدول Pivot:
1. أنشئ المصنف، واملأ بيانات العينة المشتركة، وإنشئ جدول Pivot مع `product` في مساحة الصفوف و`amount` في مساحة البيانات.
2. احسب جدول Pivot واحصل على `productField.pivotItems` كمجموعة `PivotItemCollection`.
3. بدّل المواضع `0` و `4`.
4. بدّل المواضع `1` و `3`.
5. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
6. اطبع التسميات المعروضة.
7. احفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المُنتج هو `cherry potato carrot banana apple`.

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

## **نقل عنصر داخل عقدة الأب**
عند تداخل عدة حقول في مساحة الصف أو العمود، كل عنصر من الحقل الداخلي ينتمي إلى العنصر الأب المعروض فوقه. كل من `PivotItem.move` و `PivotItem.position` يحتسبان المواضع عبر جميع عناصر الحقل بغض النظر عن عقدة الأب. وبالتالي، إنزاحة نسبية قيمتها `1` يمكن أن تتجاوز عناصر تابعة لعقدة أخرى.
استخدم `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد مساحة الحقل وهو إما `AsposeCells.PivotFieldType.Row` أو `AsposeCells.PivotFieldType.Column`.
- `nodes` هو مسار تسميات العناصر من العنصر الخارجي إلى العنصر المراد نقله.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على تسمية واحدة يعلّق عنصرًا من الحقل الخارجي.
- عندما تكون `absolute` تساوي `true`، يكون `offset` هو الموضع الهدف داخل العقدة: `0` هو الموضع الأول، القيمة السالبة هي الموضع الأخير، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند الأخير.
- عندما تكون `absolute` تساوي `false`، يكون `offset` عددًا نسبيًا من المواضع. القيمة السالبة تنقل العنصر للأعلى.
- العنصر لا يترك عقدة الأب أبدًا.
- إن كان `offset` أو الموضع الهدف يتجاوز الشقيقة الأولى أو الأخيرة، يتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا من الحقل المحدد، يبقى الترتيب دون تغيير.
`pivotTable.moveItem` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد صفوف متداخلة:
1. أنشئ المصنف واملأ بيانات العينة المشتركة في `A1:C6`.
2. أنشئ جدول Pivot عبر `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. استخدم `addFieldToArea` لإضافة `category` ثم `product` إلى مساحة الصفوف، وأضف `amount` إلى مساحة البيانات.
4. استدعِ `pivotTable.calculateData()`.
5. انقل `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. انقل `potato` لأعلى موضع واحد داخل عقدة `vegetable` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. انقل عقدة `vegetable` الخارجية نفسها إلى القمة باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
9. اطبع التسميات المعروضة.
10. احفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. أعد تحميل البايتات المحفوظة عبر `new Workbook(outputData)` للحصول على المصنف المُعاد تحميله.
12. احصل على جدول Pivot المُعاد تحميله عبر `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, استدعِ `calculateData()`, اقرأ التسميات مرة أخرى، واطبعها لإثبات أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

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
التسلسل اليدوي يُطبق طالما أن الحقل غير مُرتّب تلقائيًا. استدعاء `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` أو `PivotField.sortBy(AsposeCells.SortOrder.Descending)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sortBy(AsposeCells.SortOrder.Natural)` يعيد الترتيب إلى الوضع اليدوي.
تستخدم حقول العمود نفس استدعاءات `pivotTable.moveItem` كما في حقول الصف. على سبيل المثال، `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` ينقل `Q2` قبل العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/javascript-cpp/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/javascript-cpp/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}