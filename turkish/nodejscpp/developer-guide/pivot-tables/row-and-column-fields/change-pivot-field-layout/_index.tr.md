---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for Node.js via C++ ile, iç içe yerleştirilmiş PivotTable satır alanlarında anahat biçimini, kompakt biçimi, tablo biçimini ve yapılandırılabilir özet tablo alt toplamlarını nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, özet tablo, pivot alanı, showInOutlineForm, showInCompactForm, showSubtotalAtTop, anahat biçimi, kompakt biçim, tablo biçimi, alt toplamlar
type: docs
weight: 130
url: /tr/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Bir PivotTable nesnesinin satır alanına iki veya daha fazla alan yerleştirildiğinde (örneğin `region` alanının üzerine `quarter` alanının yerleştirilmesi durumunda), iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar, Aspose.Cells for Node.js via C++ 26.11 sürümüne göre doğrulanmıştır.
Aspose.Cells, bu iç içe yerleştirmeyi dış `PivotField` alanının üç okunabilir ve yazılabilir Boolean özelliği üzerinden denetler. Bu özellikler, Excel'in Alan Ayarları iletişim kutusundaki **Düzen ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `showInOutlineForm`: **Öğe etiketlerini anahat biçiminde göster**
- `showInCompactForm`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `showSubtotalAtTop`: **Grubun üst kısmında alt toplamları göster**
- **`PivotField.showInOutlineForm`**
  - Bu, `Boolean` türünde bir get/set özelliğidir.
  - Yeni oluşturulan bir PivotTable nesnesinde varsayılan değeri `true` olur.
  - `false` olarak ayarlanması, anahat düzenini kapatır ve tablo düzenini oluşturur.
  - Tablo düzeninde ilk iç içe öğe, dış etiketle aynı satırı paylaşır; dış etiket sonraki ayrıntı satırlarında yinelenmez ve her grup `West Total` gibi ayrı bir alt toplam satırıyla sona erer.
- **`PivotField.showInCompactForm`**
  - Bu, `Boolean` türünde bir get/set özelliğidir.
  - Yeni oluşturulan bir PivotTable nesnesinde varsayılan değeri `true` olur.
  - Özellik `true` olduğu sürece, iç alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - `false` olarak ayarlanması, iç alana kendi sütununu verir ve kompakt olmayan anahat biçimini oluşturur.
  - Kompakt biçim, anahat düzeninin bir alt biçimidir. Bu nedenle `showInCompactForm`, yalnızca `showInOutlineForm` değeri `true` kaldığı sürece yerleşimin görüntülenmesini etkiler.
- **`PivotField.showSubtotalAtTop`**
  - Bu, `Boolean` türünde bir get/set özelliğidir.
  - Yeni oluşturulan bir PivotTable nesnesinde varsayılan değeri `true` olur.
  - Özellik `true` olduğunda, dış öğenin alt toplamı grubun üst kısmında öğenin kendi satırında görünür.
  - `false` olarak ayarlanması, alt toplamı grubun ayrıntı satırlarından sonra, öğe adının ardından `Total` sözcüğünün geldiği `West Total` gibi etiketlenmiş ayrı bir satıra yerleştirir.

{{% alert color="primary" %}}
Bu üç özellik birbirleriyle etkileşim gösterir. `showInCompactForm`, yalnızca `showInOutlineForm` değeri `true` olduğu sürece yerleşimin görüntülenmesini etkiler; `showInOutlineForm = false` ile oluşturulan tablo düzeninde ise `showSubtotalAtTop` değerinden bağımsız olarak alt toplam satırları grupların altında gösterilir.
{{% /alert %}}

Bu özellikleri, öğeleri iç alanı içeren dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen PivotTable aralığında yeni düzenin uygulanması için `pivotTable.calculateData()` çağırın. Özellik değerleri PivotTable tanımında saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca aşağıdaki parametre almayan, tablo geneline yönelik kısayolları sağlar:
- `pivotTable.showInCompactForm()`, her satır alanında `showInOutlineForm` ve `showInCompactForm` özelliklerini `true` olarak ayarlar.
- `pivotTable.showInOutlineForm()`, her satır alanında `showInOutlineForm` değerini `true`, `showInCompactForm` değerini `false` olarak ayarlar.
- `pivotTable.showInTabularForm()`, her satır alanında her iki özelliği de `false` olarak ayarlar.
`showInTabularForm()` bir `PivotTable` yöntemidir. Tek bir alan için tablo düzeni, ilgili alanın `showInOutlineForm` özelliği `false` olarak ayarlanarak elde edilir.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe satır alanı içeren rapor, her alan bir sütun kapladığı için anahat biçiminde geniş hâle gelir. Kompakt biçim, satır etiketlerini tek bir sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablo biçiminde bir liste oluşturma:** Bazı kullanıcılar; her grubun dış etiketle ve ilk iç öğeyi yan yana göstererek başladığı, kalan ayrıntı satırlarıyla devam eden ve ayrı bir alt toplam satırıyla biten listeleri tercih eder. Anahat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunda her alt toplamın, ait olduğu grubun ayrıntı satırlarından sonra gelmesi gerekebilir. `showSubtotalAtTop` özelliğini `false` olarak ayarlamak her alt toplamı grubun altına taşır.

## **İç İçe Etiketleri Ayrı Bir Sütunda Gösterme**
`PivotField.showInCompactForm`, iç alan etiketlerinin dış alanın sütununda yer alıp almadığını denetler. Aspose.Cells ile oluşturulan bir PivotTable, kompakt biçimde başlar.
1. Örnek çalışma kitabını ve PivotTable nesnesini oluşturun.
2. Satır alanına önce `region` alanını, ardından `quarter` alanını ekleyin; `sales` alanını veri alanına ekleyin ve `calculateData()` çağırın.
3. Görüntülenen hücrelerden varsayılan kompakt düzeni okuyun.
4. `pivotTable.rowFields.get(0)` üzerinde `showInCompactForm` özelliğini `false` olarak ayarlayın ve ardından `calculateData()` çağırın.
5. Anahat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2` hücresinde `Row Labels` bulunur.
- `E4` hücresinde `Q1` bulunur.
- `F3` hücresinde `60` bulunur.
- `quarter` etiketi, bölge etiketleriyle E sütununu paylaşır; değerler ise F sütununda bulunur.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`showInCompactForm` özelliği `false` olarak ayarlandıktan sonra, iç alan etiketleri kendi sütununa taşınırken anahat düzeni etkin kalır. Düzen şöyledir:
- `F2` hücresinde `quarter` bulunur.
- `F4` hücresinde `Q1` bulunur.
- `G3` hücresinde `60` bulunur.
- İç alan etiketleri artık F sütununu, değerler ise G sütununu kaplar.
- Görüntülenen özet tablo alanı `E2:G12` aralığına genişler.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Anahat Düzenini Kapat**
`PivotField.showInOutlineForm`, alanın anahat düzenini kullanıp kullanmadığını denetler. Bu özelliğin `false` olarak ayarlanması, anahat düzenini kapatır ve şu tablo düzenini oluşturur:
- İlk iç içe öğe, dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında yinelenmez.
- Her grup ayrı bir alt toplam satırıyla sona erer.
- `showInOutlineForm` değeri `false` iken `showInCompactForm` etkisizdir; bu nedenle örnekte bu özellik varsayılan değerinde bırakılmıştır.
1. Aynı örnek PivotTable nesnesini sıfırdan oluşturun.
2. `pivotTable.rowFields.get(0)` üzerinde `showInOutlineForm` özelliğini `false` olarak ayarlayın ve `calculateData()` çağırın.
3. Görüntülenen hücrelerden tablo düzenini okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Oluşturulan tablo düzeni `E2:G12` aralığını kaplar. Başlıklar şunlardır: `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter`, `G2` hücresinde `Sum of sales`.
West grubu 3–5. satırlarda yer alır:
- `E3` hücresinde `West`, `F3` hücresinde `Q1`, `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. Bölge etiketi 4. satırda yoktur.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
East grubu 6–8. satırlarda yer alır:
- `E6` hücresinde `East`, `F6` hücresinde `Q1`, `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
North grubu 9–11. satırlarda yer alır:
- `E9` hücresinde `North`, `F9` hücresinde `Q1`, `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Bu düzende `showSubtotalAtTop` değerinden bağımsız olarak grupların altında ayrı alt toplam satırları görünür.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Alt Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.showSubtotalAtTop`, dış öğenin alt toplamının konumunu denetler. Varsayılan kompakt düzende bu özelliğin değeri `true` olduğunda, bir bölgenin alt toplamı grubun üst kısmındaki bölge satırında görünür. Özellik `false` olduğunda bölge satırı etiketini korur ancak değer içermez; ardından ayrıntı satırları gelir ve `West Total` gibi ayrı bir satır grubu kapatır.
1. Örnek PivotTable nesnesini sıfırdan oluşturun ve `calculateData()` çağırın.
2. `regionField.showSubtotalAtTop` değerini yazdırın ve varsayılan üst alt toplam düzenini göstermek için `F3` hücresini okuyun.
3. `regionField.showSubtotalAtTop` özelliğini `false` olarak ayarlayın ve ardından `calculateData()` çağırın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `rowFields.get(0)` öğesini yeniden alın ve ayarın PivotTable tanımında saklandığını göstermek için `showSubtotalAtTop` değerini okuyun.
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
- East grubu 7–10. satırlarda yer alır ve 10. satırda `East Total` etiketi ve `70` değeriyle biter.
- North grubu 11–14. satırlarda yer alır ve 14. satırda `North Total` etiketi ve `80` değeriyle biter.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Ayrı alt toplam satırları her grubun altında bulunur. Özet tablo alanı, bölge gruplarının her biri ayrı bir alt toplam satırı kazandığı için üç satır daha uzun hâle gelir.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sırala](/cells/tr/nodejs-cpp/auto-sort-pivot-field/)
- [Pivot Alanını Elle Sırala](/cells/tr/nodejs-cpp/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişlet ve Daralt](/cells/tr/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Pivot Alanlarını Özet Tabloda Gruplandır](/cells/tr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerini Ayrık Gruplandır](/cells/tr/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}