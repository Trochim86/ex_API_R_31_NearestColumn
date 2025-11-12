# Nearest Column

## Metadata
- **Plik źródłowy:** `Nearest+Column`
- **Typ:** C#
- **Kategoria:** Geometria i Wyszukiwanie
- **Numer:** 23

## Opis

Wyszukiwanie najbliższej kolumny do punktu odniesienia z obsługą kolumn pionowych i nachylonych.

## Główne komponenty i funkcje

### Metody

- `NearestColumn()` - metoda do wykonania operacji

## Użyte klasy i interfejsy

### Klasy Revit API
- `BuiltInCategory`
- `BuiltInParameter`
- `Curve`
- `Document`
- `Element`
- `Family`
- `FamilyInstance`
- `FilteredElementCollector`
- `Line`
- `Location`
- `LocationCurve`
- `LocationPoint`
- `Parameter`
- `TaskDialog`
- `UIDocument`
- `View`
- `XYZ`

### Klasy własne
Brak własnych klas.

### Implementowane interfejsy
Brak zaimplementowanych interfejsów.

## Namespaces

```csharp
// Brak using statements
```

## Parametry i wartości zwracane

Brak formalnych parametrów wejściowych/wyjściowych.

## Przypadki użycia

1. Automatyzacja powtarzalnych zadań w Revit
2. Zwiększenie efektywności pracy
3. Standaryzacja procesów modelowania

## Szczegóły implementacji

### Kolekcjonowanie elementów
Wykorzystuje `FilteredElementCollector` do efektywnego wyszukiwania elementów:
- Filtrowanie po klasie (`OfClass`)
- Filtrowanie po kategorii (`OfCategory`)
- Użycie LINQ do dalszego przetwarzania wyników

### Operacje geometryczne
Implementuje zaawansowane operacje na geometrii:
- Obliczenia wektorowe (XYZ)
- Tworzenie i manipulacja krzywymi
- Operacje na bryłach (Solid)

### Interakcja z użytkownikiem
Wykorzystuje elementy UI do komunikacji:
- `TaskDialog` dla komunikatów
- `PickObject` dla selekcji elementów
- Formularze Windows Forms dla złożonych input'ów


## Najlepsze praktyki

1. **Zarządzanie transakcjami**: Zawsze zamykaj transakcje w blokach `using`
2. **Obsługa błędów**: Używaj try-catch dla operacji mogących zakończyć się niepowodzeniem
3. **Walidacja input'u**: Sprawdzaj dane wprowadzone przez użytkownika
5. **Dokumentacja kodu**: Komentuj nieoczywiste logiki biznesowe
6. **Testowanie**: Testuj na różnych wersjach Revit i typach projektów

## Powiązane rozszerzenia i narzędzia

### Narzędzia deweloperskie
- **RevitLookup** - inspekcja elementów i ich właściwości
- **Revit Python Shell** - interaktywne testowanie API
- **pyRevit** - framework do rozwijania narzędzi w Pythonie

### Biblioteki pomocnicze
- **RevitAPI.dll** - główna biblioteka Revit API
- **RevitAPIUI.dll** - komponenty interfejsu użytkownika

## Uwagi i ostrzeżenia

⚠ **Wątkowość UI** - operacje UI muszą być wykonywane w głównym wątku Revit

## Kod źródłowy

```csharp
public void NearestColumn()
		{
			Document doc = this.ActiveUIDocument.Document;
			UIDocument uidoc  = this.ActiveUIDocument;
			
			double shortestDist = Double.PositiveInfinity;
			FamilyInstance nearestColumn = null;
			
			XYZ xyzOfInterest = new XYZ(0,0,0);
			
			foreach (FamilyInstance fi in new FilteredElementCollector(doc)
			         .OfClass(typeof(FamilyInstance))
			         .OfCategory(BuiltInCategory.OST_StructuralColumns))
			{
			
				Location location = fi.Location;
				LocationPoint lp = location as LocationPoint;
				Curve line = null;
				// vertical columns have a location point
				// create a line for measuring distance based on that point and the length of the column
				if (lp is LocationPoint)
				{
					XYZ point = lp.Point;
					double length = fi.get_Parameter(BuiltInParameter.INSTANCE_LENGTH_PARAM).AsDouble();
					XYZ lineEnd = point.Add(XYZ.BasisZ.Multiply(length));
					line = Line.CreateBound(point, lineEnd);
				}
				else
				// slanted columns have a location curve
				// this curve can be used for measuing distance to the xyzOfInterest
				{
					LocationCurve lc = location as LocationCurve;
					line = lc.Curve;
				}
				double thisDistance = line.Distance(xyzOfInterest);
				if (thisDistance < shortestDist)
				{
					shortestDist = thisDistance;
					nearestColumn = fi;
				}
			}
			
			SelElementSet selSet = SelElementSet.Create();
			selSet.Add(nearestColumn);
			uidoc.Selection.Elements = selSet;
			uidoc.RefreshActiveView();
			
			TaskDialog.Show("Results","Distance from point " + xyzOfInterest.ToString() + " to nearest column = " + shortestDist + "\nId = " + nearestColumn.Id.IntegerValue);
			
		}
```

---

**Data aktualizacji:** 2025-11-12
**Wersja dokumentacji:** 1.0
