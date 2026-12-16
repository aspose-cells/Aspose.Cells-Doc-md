---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for Node.js via Java ile anahat biçimini, kompakt biçimi, tablo biçimini ve yapılandırılabilir özet tablo ara toplamlarını kullanarak iç içe özet tablo satır alanı düzenlerini nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, özet tablo, özet tablo alanı, showInOutlineForm, showInCompactForm, showSubtotalAtTop, anahat biçimi, kompakt biçim, tablo biçimi, ara toplamlar
type: docs
weight: 130
url: /tr/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Bir özet tablonun satır alanına iki veya daha fazla alan yerleştirildiğinde — örneğin `region` alanı `quarter` alanının üzerine yerleştirildiğinde — iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar Aspose.Cells for Node.js via Java 26.11 ile doğrulanmıştır.
Aspose.Cells, bu iç içe yerleştirmeyi dış `PivotField` üzerindeki üç okunabilir ve yazılabilir `Boolean` ayarı üzerinden yönetir. Bu ayarlar JavaBean erişimcileriyle sunulur ve Excel'in Alan Ayarları iletişim kutusunun **Yerleşim ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- Anahat yerleşimi (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Öğe etiketlerini anahat biçiminde göster**
- Kompakt yerleşimi (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- Ara toplam konumu (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Grup ara toplamlarını üstte göster**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Bu, okunabilir ve yazılabilir bir `Boolean` ayarıdır.
  - Yeni oluşturulan bir özet tabloda varsayılan olarak `true` değerini alır.
  - Bu ayar `false` olarak ayarlanırsa anahat yerleşimi kapatılır ve tablo yerleşimi oluşturulur.
  - Tablo yerleşiminde ilk iç öğe dış etiketle aynı satırı paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir ara toplam satırıyla sona erer.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Bu, okunabilir ve yazılabilir bir `Boolean` ayarıdır.
  - Yeni oluşturulan bir özet tabloda varsayılan olarak `true` değerini alır.
  - Bu ayar `true` olarak kaldığı sürece, iç alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - Bu ayar `false` olarak ayarlanırsa, iç alan için ayrı bir sütun oluşturulur ve kompakt olmayan anahat biçimi elde edilir.
  - Kompakt biçim, anahat yerleşiminin bir alt modudur. Bu nedenle `setShowInCompactForm(Boolean)`, yalnızca `getShowInOutlineForm()` değeri `true` olduğunda işlenimi etkiler.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Bu, okunabilir ve yazılabilir bir `Boolean` ayarıdır.
  - Yeni oluşturulan bir özet tabloda varsayılan olarak `true` değerini alır.
  - Bu ayar `true` olduğunda, dış öğenin ara toplamı grubun üstünde ve öğenin kendi satırında görünür.
  - Bu ayar `false` olarak ayarlanırsa, ara toplam grubun ayrıntı satırlarından sonra, öğe adı ve `Total` sözcüğüyle etiketlenen ayrı bir satıra yerleştirilir; örneğin `West Total`.

{{% alert color="primary" %}}
Bu üç ayar birbiriyle etkileşimdedir. `setShowInCompactForm(Boolean)`, yalnızca `getShowInOutlineForm()` değeri `true` olduğunda işlenimi etkiler. `setShowInOutlineForm(false)` ile oluşturulan tablo yerleşiminde ise ara toplam satırları, `getShowSubtotalAtTop()` değerinden bağımsız olarak grupların altında gösterilir.
{{% /alert %}}

Bu ayarları, iç alanı kapsayan dış satır alanına uygulayın. Bir ayarı değiştirdikten sonra, görüntülenen özet tablo aralığının yeni düzeni yansıtması için `pivotTable.calculateData()` çağırın. Ayar değerleri özet tablo tanımında saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca aşağıdaki parametresiz ve tüm tabloya yönelik kısayolları sunar:
- `PivotTable.showInCompactForm()`, her satır alanı için hem anahat hem de kompakt biçimi etkinleştirir.
- `PivotTable.showInOutlineForm()`, her satır alanı için anahat biçimini etkinleştirir ve kompakt biçimi devre dışı bırakır.
- `PivotTable.showInTabularForm()`, her satır alanı için her iki biçimi de devre dışı bırakır.
`showInTabularForm()` bir `PivotTable` metodudur. Tek bir alanda tablo yerleşimini kullanmak için söz konusu alan üzerinde `setShowInOutlineForm(false)` çağrısı yapılır.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe satır alanı içeren rapor, her alan bir sütun kapladığı için anahat yerleşiminde yatay olarak geniş olur. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablo biçiminde liste oluşturma:** Bazı okurlar; her grubun dış etiketle ve ilk iç öğeyle yan yana başladığı, kalan ayrıntı satırlarıyla devam ettiği ve ayrı bir ara toplam satırıyla sona erdiği listeyi tercih eder. Anahat yerleşimi kapatıldığında bu sonuç elde edilir.
- **Muhasebe tarzı raporlar oluşturma:** Muhasebe raporunda her ara toplamın, kendi grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `setShowSubtotalAtTop(false)` çağrısı her ara toplamı grubun altına taşır.

## **İç Alan Etiketlerini Ayrı Sütunda Göster**
`PivotField.getShowInCompactForm()` ve `PivotField.setShowInCompactForm(Boolean)`, iç alanın etiketlerinin dış alanın sütununda yer alıp yer almadığını kontrol eder. Aspose.Cells ile oluşturulan bir özet tablo başlangıçta kompakt biçimdedir.
1. Örnek çalışma kitabını ve özet tabloyu oluşturun.
2. Satır alanına `region` ve ardından `quarter` alanlarını ekleyin, veri alanına `sales` alanını ekleyin ve `pivotTable.calculateData()` çağırın.
3. Görüntülenen hücrelerden varsayılan kompakt yerleşimi okuyun.
4. `pivotTable.getRowFields().get(0)` üzerinde `setShowInCompactForm(false)` çağırın, ardından yeniden `pivotTable.calculateData()` çağırın.
5. Anahat yerleşimini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2` hücresinde `Row Labels` bulunur.
- `E4` hücresinde `Q1` bulunur.
- `F3` hücresinde `60` bulunur.
- Çeyrek etiketi, bölge etiketleriyle E sütununu paylaşır; değerler F sütununda yer alır.
- Özet tablonun görüntülenen alanı `E2:F12` aralığında yer alır.
`setShowInCompactForm(false)` çağrıldıktan sonra iç alan etiketleri ayrı bir sütuna taşınır; anahat yerleşimi etkin kalır. Düzen şu şekilde olur:
- `F2` hücresinde `quarter` bulunur.
- `F4` hücresinde `Q1` bulunur.
- `G3` hücresinde `60` bulunur.
- İç etiketler artık F sütununda, değerler ise G sütununda yer alır.
- Özet tablonun görüntülenen alanı `E2:G12` aralığına genişler.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Anahat Yerleşimini Kapat**
`PivotField.getShowInOutlineForm()` ve `PivotField.setShowInOutlineForm(Boolean)`, alanın anahat yerleşimini kullanıp kullanmadığını kontrol eder. Bu ayar `false` olarak ayarlanırsa anahat yerleşimi kapatılır ve tablo yerleşimi oluşturulur:
- İlk iç öğe dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir ara toplam satırıyla sona erer.
- `getShowInCompactForm()`, `getShowInOutlineForm()` değeri `false` olduğunda etkisizdir; bu nedenle örnekte bu ayar varsayılan değerinde bırakılır.
1. Aynı örnek özet tabloyu sıfırdan oluşturun.
2. `pivotTable.getRowFields().get(0)` üzerinde `setShowInOutlineForm(false)` çağırın ve `pivotTable.calculateData()` çağırın.
3. Tablo yerleşimini görüntülenen hücrelerden okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablo yerleşimi `E2:G12` aralığını kaplar. Başlıklar `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter`, `G2` hücresinde `Sum of sales` olarak yer alır.
West grubu 3–5. satırlarda bulunur:
- `E3` hücresinde `West`, `F3` hücresinde `Q1` ve `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. Bölge etiketi 4. satırda bulunmaz.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
East grubu 6–8. satırlarda bulunur:
- `E6` hücresinde `East`, `F6` hücresinde `Q1` ve `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
North grubu 9–11. satırlarda bulunur:
- `E9` hücresinde `North`, `F9` hücresinde `Q1` ve `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Bu düzende, `getShowSubtotalAtTop()` değerinden bağımsız olarak grupların altında ayrı ara toplam satırları görünür.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Ara Toplamları Ayrıntı Satırlarının Altında Göster**
`PivotField.getShowSubtotalAtTop()` ve `PivotField.setShowSubtotalAtTop(Boolean)`, dış öğenin ara toplamının konumunu kontrol eder. Varsayılan kompakt yerleşimde `getShowSubtotalAtTop()` değeri `true` olur ve bölgenin ara toplamı, grubun üstünde ve bölgenin kendi satırında görünür. `setShowSubtotalAtTop(false)` çağrıldığında bölge satırı etiketini korur ancak değer içermez; ardından ayrıntı satırları gelir ve grubu `West Total` gibi ayrı bir satır kapatır.
1. Örnek özet tabloyu sıfırdan oluşturun ve `pivotTable.calculateData()` çağırın.
2. Varsayılan üstte ara toplam düzenini göstermek için `regionField.getShowSubtotalAtTop()` çağrısının sonucunu yazdırın ve `F3` hücresini okuyun.
3. `regionField.setShowSubtotalAtTop(false)` çağırın ve yeniden `pivotTable.calculateData()` çağırın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `pivotTable.getRowFields().get(0)` öğesini yeniden alın ve ayarın özet tablo tanımında saklandığını göstermek için `getShowSubtotalAtTop()` çağrısı yapın.
Değişiklikten önce özet tablonun görüntülenen alanı `E2:F12` aralığında yer alır:
- `E3` hücresinde `West`, `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablonun görüntülenen alanı `E2:F15` aralığında yer alır:
- `E3` hücresinin içeriği `West` olarak kalır; ancak `F3` hücresi boştur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total`, `F6` hücresinde `60` bulunur.
- East grubu 7–10. satırlarda bulunur ve 10. satırda `East Total` ile `70` değeriyle sona erer.
- North grubu 11–14. satırlarda bulunur ve 14. satırda `North Total` ile `80` değeriyle sona erer.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Ayrı ara toplam satırları her grubun altında yer alır. Üç bölge grubunun her biri ayrı bir ara toplam satırı kazandığı için özet tablonun görüntülenen alanı üç satır daha uzun hâle gelir.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **İlgili Makaleler**
- [Özet Tablosu Alanını Otomatik Sırala](/cells/tr/nodejs-java/auto-sort-pivot-field/)
- [Özet Tablosu Alanını Elle Sırala](/cells/tr/nodejs-java/manual-sort-pivot-field/)
- [Özet Tablosu Alanı Öğelerini Genişlet ve Daralt](/cells/tr/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Özet Tablosu Alanlarını Gruplandır](/cells/tr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablosu Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}