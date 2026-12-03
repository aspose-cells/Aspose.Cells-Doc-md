---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة تفاصيل حقل الجدول المحوري بالكامل، والتحكم في أزرار التوسيع والطي باستخدام Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, جدول محوري, توسيع, طي, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, الجدول المحوري في Excel
type: docs
weight: 100
url: /ar/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. وفي بنية هرمية تتضمن حقل `category` خارجيًا وحقل `product` داخليًا، يحتوي كل عنصر في `category` على عناصر `product` المقابلة تحته.
يوفر Aspose.Cells ثلاثة عناصر تحكم منفصلة لإدارة هذه البنية الهرمية:
- `PivotItem.isDetailHidden` يتحكم في حالة التوسيع أو الطي لعنصر واحد في الجدول المحوري.
- `PivotField.showAllDetails()` و`PivotField.hideAllDetails()` تتحكمان في تفاصيل كل عنصر في الحقل.
- `PivotTable.showDrill` يتحكم في ظهور أزرار التوسيع والطي `+` و `-` في منطقة تسميات الصفوف.
تعد حالة العنصر ووضوح الأزرار أمورًا منفصلة. عند تعيين `showDrill` على `false`، تُخفى أزرار التوسيع والطي، لكن لا يتم توسيع أي عنصر من عناصر الجدول المحوري أو طيه.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` و`PivotField.hideAllDetails()` أي معاملات ويجب استدعاؤهما على كائن `PivotField` المقصود.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر خارجي من `category` مع عناصر `product` الداخلية تحته.
- قد تصبح البنيات الهرمية الكبيرة صعبة القراءة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يعرض الملخصات أولًا، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- يدعم Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.isDetailHidden`، والتحكم على مستوى الحقل من خلال `PivotField.showAllDetails()` و`PivotField.hideAllDetails()`، والتحكم في ظهور أزرار التوسيع والطي من خلال `PivotTable.showDrill`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
تعد `PivotItem.isDetailHidden` خاصية منطقية قابلة للتعيين. عيّنها على `true` لطي عنصر وإخفاء الصفوف الناتجة عن حقل الصفوف الداخلي. عيّنها على `false` لتوسيع العنصر وإظهار تلك الصفوف مجددًا.
في نموذج البنية الهرمية، يُستخدم `category` كحقل صفوف خارجي و`product` كحقل صفوف داخلي. استرجع عنصر `fruit` من مجموعة عناصر الجدول المحوري، على سبيل المثال `field.getPivotItems().get("fruit")`.
استخدم التسلسل التالي للتحكم في عنصر واحد:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.getPivotTables().add("=A1:C6", 1, 4)` واستخدم كائن PivotTable المُرجَع مباشرة.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف ثانيًا. أضف `amount` إلى منطقة البيانات.
3. استخرج كائن `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف في الجدول المحوري.
4. عيّن `field.getPivotItems().get("fruit").isDetailHidden` على `true` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري المعروض.
6. اقرأ `field.getPivotItems().get("fruit").isDetailHidden` مرة أخرى وتأكد من أن قيمته `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، عيّن خاصية `isDetailHidden` الخاصة به على `false` واستدعِ `pivotTable.calculateData()` مرة أخرى.
تتضمن البنية الهرمية المتوقعة قبل طي `fruit` ما يلي:
- يعرض `fruit` إجماليًا فرعيًا بقيمة `105`، ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يعرض `vegetable` إجماليًا فرعيًا بقيمة `60`، ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تبقى الصفوف الفرعية لـ `fruit` مخفية، ويعرض صف `fruit` القيمة `105`.
- يظل `vegetable` موسعًا ويعرض `60`، ويعرض `carrot` القيمة `20` و`potato` القيمة `40`.
- تبقى قيمة `Grand Total` هي `165`.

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

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hideAllDetails()` جميع عناصر الحقل المحدد، بينما يوسع `PivotField.showAllDetails()` جميع العناصر التي كانت مطوية في ذلك الحقل. لا تتطلب كلتا الطريقتين معاملات.
طبّق العملية على حقل `category` الخارجي بحيث تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل `category`. استدعِ `pivotTable.calculateData()` بعد كل عملية لتحديث البنية الهرمية المعروضة.
استخدم التسلسل التالي للتحكم في حقل بأكمله:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` ثم `product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. استخرج كائن `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف.
3. استدعِ `categoryField.hideAllDetails()` دون معاملات.
4. استدعِ `pivotTable.calculateData()`.
5. تأكد من أن العناصر الوحيدة المتبقية هي `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165`.
6. استدعِ `categoryField.showAllDetails()` دون معاملات.
7. استدعِ `pivotTable.calculateData()` مرة أخرى.
8. تأكد من استعادة البنية الهرمية بالكامل.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تحتوي البنية الهرمية المستعادة على `fruit` بقيمة `105` و`apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25` و`vegetable` بقيمة `60` و`carrot` بقيمة `20` و`potato` بقيمة `40` و`Grand Total` بقيمة `165`.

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

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
تعد `PivotTable.showDrill` خاصية منطقية بسيطة، وقيمتها الافتراضية `true`. تقابل الخيار **إظهار أزرار التوسيع والطي** في خيارات الجدول المحوري.
عيّن `showDrill` على `false` لإخفاء أزرار التوسيع والطي `+` و `-` بجوار تسميات الصفوف. تُخزن الخاصية في تعريف الجدول المحوري باسم السمة `showDrill` وتبقى كما هي بعد حفظ المصنف وإعادة تحميله.
لا تتحكم `showDrill` إلا في ظهور الأزرار. فهي لا تغيّر حالة التوسيع أو الطي لأي عنصر من عناصر الجدول المحوري. لا تخلطها بـ `enableDrilldown`، الذي يتحكم في الانتقال التفصيلي إلى الصفوف المصدرية عبر النقر المزدوج، لا في عرض أدوات التحكم في توسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` ثم `product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. تأكد من أن قيمة `showDrill` في الجدول المحوري الجديد هي `true`.
3. عيّن `pivotTable.showDrill` على `false` دون تغيير `enableDrilldown`.
4. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول جدول محوري في ورقة العمل الأولى، وتأكد من أن قيمة `showDrill` لا تزال `false`.
لا يظهر زر `+` أو زر `-` بجوار تسميات الصفوف بعد الآن. تحتفظ عناصر الجدول المحوري بحالة التوسيع أو الطي الحالية. وبما أن النموذج لا يطوي أي عنصر بشكل صريح، تبقى البنية الهرمية الافتراضية موسعة.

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

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/javascript-cpp/discrete-group-pivot-fields/)
- [عرض أفضل 10 عناصر أو التصفية في الجدول المحوري](/cells/ar/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}