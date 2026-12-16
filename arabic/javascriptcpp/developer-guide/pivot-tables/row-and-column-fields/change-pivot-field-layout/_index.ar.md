---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلم كيفية تغيير تخطيطات حقول الصفوف المتداخلة في الجدول المحوري باستخدام Aspose.Cells for JavaScript via C++، مع تطبيق نموذج المخطط التفصيلي والنموذج المضغوط والنموذج الجدولي وإجماليات فرعية قابلة للتهيئة للجدول المحوري.
keywords: Aspose.Cells, JavaScript via C++, جدول محوري, حقل جدول محوري, showInOutlineForm, showInCompactForm, showSubtotalAtTop, نموذج مخطط تفصيلي, نموذج مضغوط, نموذج جدولي, إجماليات فرعية
type: docs
weight: 130
url: /ar/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في الجدول المحوري، مثل `region` فوق `quarter`، تظهر عناصر الحقل الداخلي متداخلةً تحت عناصر الحقل الخارجي. جرى التحقق من القيم الافتراضية والنتائج المعروضة في هذه الصفحة في Aspose.Cells for JavaScript via C++ 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاث خصائص منطقية قابلة للقراءة والكتابة للحقل الخارجي `PivotField`. تقابل هذه الخصائص الخيارات التالية في علامة التبويب **التخطيط والطباعة** في مربع حوار إعدادات الحقل في Excel:
- `showInOutlineForm`: **إظهار تسميات العناصر في نموذج مخطط تفصيلي**
- `showInCompactForm`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `showSubtotalAtTop`: **إظهار الإجماليات الفرعية أعلى المجموعة**
- **`PivotField.showInOutlineForm`**
  - هذه خاصية منطقية قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - يؤدي تعيينها إلى `false` إلى إيقاف تخطيط المخطط التفصيلي وإنتاج التخطيط الجدولي.
  - في التخطيط الجدولي، يشترك العنصر المتداخل الأول في الصف نفسه مع تسمية الحقل الخارجي، ولا تتكرر تسمية الحقل الخارجي في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف إجمالي فرعي منفصل، مثل `West Total`.
- **`PivotField.showInCompactForm`**
  - هذه خاصية منطقية قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - طالما كانت الخاصية `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تعرض تسميات الحقل الخارجي.
  - يؤدي تعيينها إلى `false` إلى منح الحقل المتداخل عمودًا خاصًا به، ما ينتج نموذج المخطط التفصيلي غير المضغوط.
  - النموذج المضغوط هو وضع فرعي من تخطيط المخطط التفصيلي. لذلك، يؤثر `showInCompactForm` على العرض فقط عندما تظل `showInOutlineForm` بقيمة `true`.
- **`PivotField.showSubtotalAtTop`**
  - هذه خاصية منطقية قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - عندما تكون `true`، يظهر الإجمالي الفرعي للعنصر الخارجي في صف العنصر نفسه أعلى مجموعته.
  - يؤدي تعيينها إلى `false` إلى وضع الإجمالي الفرعي بعد صفوف تفاصيل المجموعة، في صف منفصل يحمل اسم العنصر متبوعًا بالكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `showInCompactForm` على العرض فقط عندما تكون `showInOutlineForm` بقيمة `true`، ويعرض التخطيط الجدولي الناتج عن `showInOutlineForm = false` صفوف الإجماليات الفرعية أسفل مجموعاتها، أيًا كانت قيمة `showSubtotalAtTop`.
{{% /alert %}}

طبّق هذه الخصائص على حقل الصف الخارجي، أي الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي خاصية، استدعِ `pivotTable.calculateData()` بحيث يعكس نطاق الجدول المحوري المعروض التخطيط الجديد. تُخزن قيم الخصائص في تعريف الجدول المحوري وتظل محفوظة بعد حفظ المصنف وإعادة تحميله.
توفر Aspose.Cells أيضًا اختصارات مؤثرة على الجدول المحوري بالكامل، ولا تتطلب أي معاملات:
- `PivotTable.showInCompactForm()` يفعّل نموذج المخطط التفصيلي والنموذج المضغوط لكل حقل صف.
- `PivotTable.showInOutlineForm()` يفعّل نموذج المخطط التفصيلي ويوقف النموذج المضغوط لكل حقل صف.
- `PivotTable.showInTabularForm()` يوقف كليًا نموذج المخطط التفصيلي والنموذج المضغوط لكل حقل صف.
`showInTabularForm()` تُعد طريقة من طرق `PivotTable`. بالنسبة إلى حقل واحد، يُعتمد التخطيط الجدولي بتعيين خاصية `showInOutlineForm` الخاصة به إلى `false`.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة عريضًا في نموذج المخطط التفصيلي لأن كل حقل يشغل عمودًا. يبقي النموذج المضغوط تسميات الصفوف في عمود واحد ويوفر المساحة الأفقية.
- **إنتاج قائمة جدولية:** يفضل بعض القرّاء قائمة تبدأ فيها كل مجموعة بعرض تسمية الحقل الخارجي والعنصر الداخلي الأول جنبًا إلى جنب، ثم تتابع بصفوف التفاصيل المتبقية، وتنتهي بصف إجمالي فرعي منفصل. يؤدي إيقاف تخطيط المخطط التفصيلي إلى إنتاج هذه النتيجة.
- **إنشاء تقارير بنمط المحاسبة:** قد يحتاج التقرير المحاسبي إلى أن يتبع كل إجمالي فرعي صفوف التفاصيل الخاصة بمجموعته. يؤدي تعيين `showSubtotalAtTop` إلى `false` إلى نقل كل إجمالي فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
`PivotField.showInCompactForm` يتحكم في ما إذا كانت تسميات الحقل المتداخل تشارك عمود الحقل الخارجي. يبدأ الجدول المحوري الذي تم إنشاؤه بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ مصنف العينة والجدول المحوري.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، وأضف `sales` إلى منطقة البيانات، واستدعِ `calculateData()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. عيّن `showInCompactForm` إلى `false` في `pivotTable.rowFields.get(0)`، ثم استدعِ `calculateData()` مرة أخرى.
5. اقرأ تخطيط المخطط التفصيلي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- تحتوي الخلية `E2` على `Row Labels`.
- تحتوي الخلية `E4` على `Q1`.
- تحتوي الخلية `F3` على `60`.
- تشارك تسمية حقل الربع العمود E مع تسميات المناطق، بينما تشغل القيم العمود F.
- يبلغ نطاق الجدول المحوري المعروض `E2:F12`.
بعد تعيين `showInCompactForm` إلى `false`، تنتقل التسميات المتداخلة إلى عمود خاص بها، بينما يبقى تخطيط المخطط التفصيلي مفعّلًا. يصبح التخطيط كما يلي:
- تحتوي الخلية `F2` على `quarter`.
- تحتوي الخلية `F4` على `Q1`.
- تحتوي الخلية `G3` على `60`.
- تشغل التسميات المتداخلة الآن العمود F، بينما تشغل القيم العمود G.
- يتوسع نطاق الجدول المحوري المعروض إلى `E2:G12`.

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

## **إيقاف تخطيط المخطط التفصيلي**
`PivotField.showInOutlineForm` يتحكم في ما إذا كان الحقل يستخدم تخطيط المخطط التفصيلي. يؤدي تعيينه إلى `false` إلى إيقاف هذا التخطيط وإنتاج ترتيب جدولي:
- يشترك العنصر المتداخل الأول في الصف نفسه مع تسمية الحقل الخارجي.
- لا تتكرر تسمية الحقل الخارجي في صفوف التفاصيل التالية في المجموعة.
- تنتهي كل مجموعة بصف إجمالي فرعي منفصل.
- أثناء ضبط `showInOutlineForm` على `false`، لا يؤثر `showInCompactForm`، لذلك يترك المثال قيمته الافتراضية.
1. أنشئ الجدول المحوري للعينة نفسه من الصفر.
2. عيّن `showInOutlineForm` إلى `false` في `pivotTable.rowFields.get(0)` واستدعِ `calculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يبلغ نطاق الجدول المحوري في التخطيط الجدولي `E2:G12`. رؤوسه هي `Row Labels` في `E2` و`quarter` في `F2` و`Sum of sales` في `G2`.
تمتد مجموعة `West` عبر الصفوف 3–5:
- توجد `West` في `E3`، و`Q1` في `F3`، و`40` في `G3`.
- توجد `Q2` في `F4`، و`20` في `G4`. تسمية المنطقة غائبة في الصف 4.
- توجد `West Total` في `E5`، و`60` في `G5`.
تمتد مجموعة `East` عبر الصفوف 6–8:
- توجد `East` في `E6`، و`Q1` في `F6`، و`10` في `G6`.
- توجد `Q2` في `F7`، و`60` في `G7`.
- توجد `East Total` في `E8`، و`70` في `G8`.
تمتد مجموعة `North` عبر الصفوف 9–11:
- توجد `North` في `E9`، و`Q1` في `F9`، و`30` في `G9`.
- توجد `Q2` في `F10`، و`50` في `G10`.
- توجد `North Total` في `E11`، و`80` في `G11`.
توجد `Grand Total` في `E12`، و`210` في `G12`. تظهر صفوف الإجماليات الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، أيًا كانت قيمة `showSubtotalAtTop`.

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

## **إظهار الإجماليات الفرعية أسفل صفوف التفاصيل**
يتحكم `PivotField.showSubtotalAtTop` في موضع الإجمالي الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي، تكون الخاصية `true`، ويظهر إجمالي المنطقة في صف المنطقة نفسه أعلى مجموعتها. عند تعيينها إلى `false`، يحتفظ صف المنطقة بتسميته لكنه لا يحتوي على قيمة، تليه صفوف التفاصيل، ثم تنتهي المجموعة بصف منفصل مثل `West Total`.
1. أنشئ الجدول المحوري للعينة من الصفر واستدعِ `calculateData()`.
2. اطبع قيمة `regionField.showSubtotalAtTop` واقرأ `F3` لعرض تخطيط الإجمالي الفرعي العلوي الافتراضي.
3. عيّن `regionField.showSubtotalAtTop` إلى `false` واستدعِ `calculateData()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `rowFields.get(0)` مرة أخرى، واقرأ `showSubtotalAtTop` لإظهار أن الإعداد مخزن في تعريف الجدول المحوري.
قبل التغيير، يبلغ نطاق الجدول المحوري `E2:F12`:
- توجد `West` في `E3`، و`60` في `F3`.
- توجد `Q1` في `E4`، و`40` في `F4`.
- توجد `Q2` في `E5`، و`20` في `F5`.
- توجد `East` في `E6`.
بعد التغيير، يبلغ نطاق الجدول المحوري `E2:F15`:
- لا تزال `E3` تحمل `West`، لكن `F3` فارغ.
- توجد `Q1` في `E4`، و`40` في `F4`.
- توجد `Q2` في `E5`، و`20` في `F5`.
- توجد `West Total` في `E6`، و`60` في `F6`.
- تقع مجموعة `East` في الصفوف 7–10، وتنتهي في الصف 10 بالقيمة `East Total` والقيمة `70`.
- تقع مجموعة `North` في الصفوف 11–14، وتنتهي في الصف 14 بالقيمة `North Total` والقيمة `80`.
- توجد `Grand Total` في `E15`، و`210` في `F15`.
تقع صفوف الإجماليات الفرعية المنفصلة أسفل كل مجموعة. يزداد نطاق الجدول المحوري بثلاثة صفوف لأن كل مجموعة من المجموعات الإقليمية الثلاث تكتسب صف إجمالي فرعي منفصل.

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

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/javascript-cpp/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/javascript-cpp/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقل الجدول المحوري](/cells/ar/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}