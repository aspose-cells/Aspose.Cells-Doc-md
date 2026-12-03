---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلم كيفية الفرز التلقائي لحقل في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكبرى لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكذلك كيفية قراءة إعدادات الفرز التلقائي المطبقة باستخدام Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, جدول محوري, الفرز التلقائي, PivotField, sortBy, SortOrder, sortSetting, الإجماليات الكبرى, JavaScript, جدول محوري في Excel
type: docs
weight: 110
url: /ar/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحافظ حقل الجدول المحوري على عناصره بترتيب المصدر. يتيح Aspose.Cells فرز عناصر حقل الجدول المحوري تلقائيًا عبر طرائق `pivotField.sortBy`، وهي مقابلة لخيارات **AutoSort** في الجدول المحوري في Excel:
- `pivotField.sortBy(SortOrder)` يرتّب العناصر حسب تسمياتها التوضيحية، وهو الفرز حسب التسمية.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` يرتّب العناصر حسب قيم حقل بيانات. مرّر `null` كمعامل `cellName` لترتيب العناصر حسب الإجماليات الكبرى، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر حسب ذلك العمود أو الصف المحدد فقط.
- `pivotField.sortSetting` يسترد إعداد الفرز التلقائي المطبق في صورة كائن `PivotFieldSortSetting`.
يمثل المعامل `fieldSortedBy` الفهرس المبني على الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر؛ لذا يشير `0` إلى الحقل الأول في منطقة البيانات، بينما يشير `1` إلى الحقل الثاني. يوفر `SortOrder` القيم `Ascending` و`Descending` و`Natural`، حيث يحافظ `Natural` على ترتيب المصدر للعناصر.
بعد تطبيق الفرز، استدعِ `pivotTable.calculateData()` حتى تعكس منطقة الجدول المحوري المعروضة ترتيب العناصر الجديد. تحتفظ مجموعة عناصر الحقل في الجدول المحوري بترتيب المصدر، بينما تُعاد ترتيب الصفوف والأعمدة المعروضة فقط؛ ولهذا تقرأ الأمثلة التالية خلايا منطقة الجدول المحوري المعروضة.

{{% alert color="primary" %}}
تم وسم `pivotField.isAutoSort` و`pivotField.isAscendSort` و`pivotField.autoSortField` و`pivotField.nonAutoSortDefault` كمهجورة. كما تم وسم الحملين الزائدين `sortBy(SortOrder, number)` و`sortBy(SortOrder, number, PivotLineType, cellName)` كمهجورين. استخدم صيغة `sortBy` ذات المعامل الواحد وصيغة `sortBy` ذات المعاملات الثلاثة مع `pivotField.sortSetting` بدلًا من ذلك.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب قراءة الجدول المحوري الذي يسرد المناطق بترتيب المصدر. وينتج الفرز الأبجدي لحقل الصف حسب التسمية ترتيبًا ثابتًا يمكن التنبؤ به.
- تظهر تقارير المبيعات بصورة أفضل عندما تتصدر أفضل العناصر أداءً. ويؤدي الفرز التنازلي لحقل الصف حسب الإجماليات الكبرى لحقل البيانات إلى نقل أكبر إجمالي إلى أعلى القائمة.
- عندما يضع الجدول المحوري حقلًا في منطقة الأعمدة، يرتّبط الترتيب المطلوب غالبًا بصف واحد فقط، مثل قيم ربع واحد أو منطقة واحدة. ويرتب الفرز حسب صف أو عمود محدد العناصر حسب قيم ذلك الصف أو العمود بدلًا من الإجماليات الكبرى.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي قائم عبر `pivotField.sortSetting` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يرتّب `pivotField.sortBy(SortOrder)` عناصر حقل الجدول المحوري حسب تسمياتها التوضيحية. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعديًا بعد استدعاء `pivotTable.calculateData()`.
تحتوي بيانات العينة على ثلاث مناطق مرتّبة في المصدر بترتيب غير أبجدي: `West` و`East` و`North`. ويُعد عمود `sales` حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري النموذجي باستخدام `worksheet.getPivotTables().add("=A1:C7", 1, 4)` واستخدم الكائن `pivotTable` المُعاد مباشرة.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
4. استدعِ `regionField.sortBy(SortOrder.Ascending)` على حقل الصف.
5. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتحول الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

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
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن استدعاء `sortBy(SortOrder)` بمعامل واحد يغيّر اتجاه ذلك الإعداد فقط، ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `pivotField.sortSetting.isSortByLabels` لتأكيد الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `pivotField.sortBy(sortType, fieldSortedBy, cellName)` عناصر حقل الجدول المحوري حسب قيم حقل بيانات بدلًا من تسمياتها التوضيحية. عندما تكون قيمة `cellName` هي `null`، تُرتب العناصر حسب الإجماليات الكبرى لحقل البيانات الذي يحدده `fieldSortedBy`.
تُنتج بيانات العينة إجماليات المناطق `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك، ينقل الفرز التنازلي حسب الإجماليات الكبرى `North` إلى أعلى القائمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكبرى:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.Descending, 0, null)` حتى يرتّب حقل البيانات الموجود عند الفهرس `0` المناطق حسب إجمالياتها الكبرى.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتحول الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب أدناه.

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

## **الفرز حسب صف أو عمود محدد**
الحمل الزائد ذو المعاملات الثلاثة يرتّب العناصر حسب قيم عمود أو صف محدد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. وتصلح أي خلية في عمود القيم مع حقل صف، سواء كانت خلية في الجسم أو خلية الإجمالي الكبرى أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية. وينطبق الأمر نفسه على صف القيم مع حقل عمود. تستخدم الأمثلة خلية الإجمالي الكبرى. وتسبب أي خلية خارج أعمدة القيم، مثل خلية تسمية الصف أو خلية خارج منطقة الجدول المحوري، خطأ يفيد بأن المعامل خارج النطاق.
يضع النموذج الآن `quarter` في منطقة الأعمدة. ويبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتقع صفوف المناطق في الصفوف من `4` إلى `6`، ويقع صف الإجمالي الكبرى في الصف `7`. ويحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي الكبرى في عمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري النموذجي، مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.Descending, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60` و`North` بقيمة `50` و`West` بقيمة `20`، لذلك ينتج الفرز التنازلي الترتيب أدناه.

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

يُفرز حقل العمود بالطريقة نفسها، إلا أن الخلية المحددة تحدد صفًا. ويقع عمود الإجمالي الكبرى في العمود `H`، ويقع صف `West` في الصف `4`، لذا تكون `H4` خلية الإجمالي الكبرى في صف `West`. ويحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذلك يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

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

## **الحصول على إعدادات الفرز التلقائي**
يعيد `pivotField.sortSetting` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتوضح أعضاؤه طريقة فرز الحقل:
- يعيد `sortType` اتجاه الفرز: `0` لـ`Ascending`، و`1` لـ`Descending`، و`2` لـ`Natural`، حيث يحافظ `Natural` على ترتيب المصدر للعناصر. ويبلّغ الحقل الجديد عن `2`.
- يعيد `isSortByLabels` القيمة `1` عندما تُفرز العناصر حسب تسمياتها التوضيحية، و`0` خلاف ذلك.
- يعيد `sortBy` الفهرس المبني على الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- يعيد `cell` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو سلسلة فارغة في حالتي الفرز حسب التسمية والفرز حسب الإجماليات الكبرى؛ وتطبع `JSON.stringify(cell)` القيمة `""`، كما يوضح المثال أدناه.
- يعيد `lineTypeSortedBy` القيمة `2` (`GrandTotal`) عندما تُرتب العناصر حسب الإجماليات الكبرى، و`0` (`Regular`) عندما تُرتب حسب صف أو عمود محدد. ويبلّغ فرز التسميات عن `2` أيضًا، لذا يكون `isSortByLabels` هو العضو الذي يميز بين الأوضاع.
- يعيد `isSimpleSort` القيمة `1` للحقل الجديد، ويظل `1` بعد تطبيق طرائق `sortBy`.
يُخزن الإعداد مع الجدول المحوري ويبقى قائمًا بعد حفظ المصنف وإعادة تحميله.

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

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/javascript-cpp/discrete-group-pivot-fields/)
- [إظهار أفضل 10 أو التصفية في الجدول المحوري](/cells/ar/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}