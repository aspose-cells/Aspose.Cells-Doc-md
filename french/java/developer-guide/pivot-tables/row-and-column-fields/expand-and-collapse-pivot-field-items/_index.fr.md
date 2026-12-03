---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire les éléments d’un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails d’un champ entier et contrôler les boutons de développement/réduction avec Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, showDrill, isDetailHidden, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone de lignes affiche une structure hiérarchique. Dans une structure qui contient un champ `category` de niveau externe et un champ `product` de niveau interne, chaque élément de la catégorie contient ci-dessous les éléments correspondants du produit.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.isDetailHidden()` et `PivotItem.setDetailHidden(boolean)` déterminent l’état de développement ou de réduction d’un élément de tableau croisé dynamique.
- `PivotField.showAllDetails()` et `PivotField.hideAllDetails()` gèrent les détails de tous les éléments d’un champ.
- `PivotTable.getShowDrill()` et `PivotTable.setShowDrill(boolean)` déterminent si les boutons de développement/réduction `+` et `-` sont affichés dans la zone des étiquettes de ligne.
L’état des éléments et la visibilité des boutons sont deux notions distinctes. L’appel à `pivotTable.setShowDrill(false)` masque les boutons de développement/réduction, mais ne développe ni ne réduit aucun élément de tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` et `PivotField.hideAllDetails()` sont des méthodes sans paramètres et doivent être appelées sur l’instance `PivotField` visée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone de lignes, tels que `category` et `product`, affiche chaque élément de la catégorie externe avec ses éléments de produit internes en dessous.
- Les structures hiérarchiques de grande taille peuvent devenir difficiles à parcourir. La réduction de certains éléments produit un rapport qui présente d’abord les synthèses, tout en permettant aux utilisateurs de développer les éléments concernés si nécessaire.
- Aspose.Cells prend en charge le contrôle au niveau de l’élément via `PivotItem.isDetailHidden()` et `PivotItem.setDetailHidden(boolean)`, le contrôle global au niveau du champ via `PivotField.showAllDetails()` et `PivotField.hideAllDetails()`, ainsi que la visibilité des boutons de développement/réduction via `PivotTable.getShowDrill()` et `PivotTable.setShowDrill(boolean)`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.isDetailHidden()` indique si l’élément est développé ou réduit, tandis que `PivotItem.setDetailHidden(boolean)` modifie cet état. Définissez la valeur sur `true` pour réduire l’élément et masquer les lignes fournies par le champ de ligne interne. Définissez-la sur `false` pour développer l’élément et afficher de nouveau ces lignes.
L’exemple utilise `category` comme champ de ligne externe et `product` comme champ de ligne interne. Récupérez l’élément `fruit` à l’aide de l’indexeur de chaîne de `PivotItemCollection`, par exemple `field.getPivotItems().get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique d’exemple avec `sheet.getPivotTables().add("=A1:C6", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez d’abord `category` à la zone de lignes, puis `product` à cette zone. Ajoutez `amount` à la zone de données.
3. Récupérez le `PivotField` `category` dans la collection de champs de ligne du tableau croisé dynamique.
4. Appelez `field.getPivotItems().get("fruit").setDetailHidden(true)` afin de réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.calculateData()` pour actualiser la disposition du tableau croisé dynamique.
6. Relisez `field.getPivotItems().get("fruit").isDetailHidden()` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, appelez `field.getPivotItems().get("fruit").setDetailHidden(false)`, puis appelez à nouveau `pivotTable.calculateData()`.
La disposition attendue avant la réduction de `fruit` est la suivante :
- `fruit` a pour sous-total `105` et affiche `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` a pour sous-total `60` et affiche `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est égal à `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.showAllDetails()` développe tous les éléments qui avaient été réduits dans ce champ. Les deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ externe `category` afin que les détails du champ interne `product`, situés sous chaque catégorie, soient concernés. Appelez `pivotTable.calculateData()` après chaque opération pour actualiser la disposition affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique d’exemple, en plaçant `category` et `product`, dans cet ordre, dans la zone de lignes, et `amount` dans la zone de données.
2. Récupérez le `PivotField` `category` dans la collection de champs de ligne.
3. Appelez `categoryField.hideAllDetails()` sans argument.
4. Appelez `pivotTable.calculateData()`.
5. Confirmez que seuls les éléments `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` restent affichés.
6. Appelez `categoryField.showAllDetails()` sans argument.
7. Appelez à nouveau `pivotTable.calculateData()`.
8. Confirmez que la structure hiérarchique complète est rétablie.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique rétablie affiche `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.getShowDrill()` indique si les boutons de développement/réduction sont visibles. La valeur par défaut est `true`. Cette propriété correspond à l’option **Afficher les boutons de développement/réduction** d’Excel, disponible dans les options du tableau croisé dynamique.
Appelez `pivotTable.setShowDrill(false)` pour masquer les boutons de développement/réduction `+` et `-` à côté des étiquettes de ligne. Ce paramètre est stocké dans la définition du tableau croisé dynamique sous forme d’attribut `showDrill` et est conservé après l’enregistrement et le rechargement du classeur.
Le paramètre de visibilité des boutons ne contrôle que leur affichage. Il ne modifie pas l’état de développement ou de réduction des éléments de tableau croisé dynamique. Ne le confondez pas avec `PivotTable.getEnableDrilldown()` et `PivotTable.setEnableDrilldown(boolean)`, qui permettent d’accéder aux lignes sources par double-clic, plutôt que d’afficher les boutons de développement/réduction de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique d’exemple, en plaçant `category` et `product`, dans cet ordre, dans la zone de lignes, et `amount` dans la zone de données.
2. Confirmez que `pivotTable.getShowDrill()` renvoie `true` pour le nouveau tableau croisé dynamique.
3. Appelez `pivotTable.setShowDrill(false)` sans modifier `pivotTable.getEnableDrilldown()`.
4. Appelez `pivotTable.calculateData()` pour actualiser la disposition du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, inspectez le premier tableau croisé dynamique de sa première feuille de calcul et vérifiez que `pivotTable.getShowDrill()` renvoie `false`.
Les boutons `+` et `-` ne s’affichent plus à côté des étiquettes de ligne. Les éléments de tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, la structure hiérarchique reste dans son état de développement par défaut.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/java/top-10-show-or-filter-in-pivot-table/)
- [Actualiser un tableau croisé dynamique](/cells/fr/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}