# Table and Grid Interaction

The library provides two separate wrapper classes for SAP table controls: `GuiTable` and `GuiGridView`. They wrap different SAP GUI COM objects and have different APIs.

Obtain them from `GuiSession`:

```csharp
GuiTable    table = session.Table("wnd[0]/usr/tblXXXX");
GuiGridView grid  = session.GridView("wnd[0]/usr/cntlXXXX/shellcontent");
```

---

## Column Addressing

The most significant difference between the two classes:

| Class | Column addressed by |
|-------|-------------------|
| `GuiTable` | Integer index (0-based) |
| `GuiGridView` | String column name/key |

---

## `GuiTable`

### Properties

| Property | Type | Notes |
|----------|------|-------|
| `RowCount` | `int` | Total rows including off-screen rows |
| `ColumnCount` | `int` | Number of columns; read via reflection on COM `Columns` collection; returns `0` on error |
| `FirstVisibleRow` | `int` | 0-based index of first visible row in the viewport |
| `VisibleRowCount` | `int` | Number of rows currently rendered in the viewport |
| `CurrentCellColumn` | `string` | Column index (as string) of focused cell; empty if no focus |
| `CurrentCellRow` | `int` | 0-based row index of focused cell; `-1` if no focus |

### Methods

```csharp
void   ScrollToRow(int row)
string GetCellValue(int row, int column)
void   SetCellValue(int row, int column, string value)
List<string[]> GetVisibleRows()
void   SelectRow(int row)
```

| Method | Notes |
|--------|-------|
| `ScrollToRow(row)` | Sets `FirstVisibleRow`; clamps to `[0, RowCount - VisibleRowCount]` |
| `GetCellValue(row, column)` | Returns `Cell.Text` via reflection; returns empty string on error |
| `SetCellValue(row, column, value)` | Sets `Cell.Text` via reflection; no-op if cell is not editable |
| `GetVisibleRows()` | Returns only the currently rendered rows as `string[]`; does **not** include off-screen rows |
| `SelectRow(row)` | Invokes `SetCurrentCell(row, "")` on the COM object |

`GetVisibleRows()` returns a `List<string[]>` where each `string[]` has one entry per column. To read all rows, the caller must scroll with `ScrollToRow()` and call `GetVisibleRows()` in passes.

---

## `GuiGridView`

### Properties

| Property | Type | Notes |
|----------|------|-------|
| `RowCount` | `int` | Total data rows |
| `FirstVisibleRow` | `int` | 0-based index of first visible row |
| `VisibleRowCount` | `int` | Number of rows currently rendered |
| `ColumnNames` | `IReadOnlyList<string>` | All column name/key strings; uses `StringComparer.OrdinalIgnoreCase`; returns empty list on error |
| `CurrentCellRow` | `int` | 0-based row index of focused cell |
| `CurrentCellColumn` | `string` | Column key of focused cell |
| `SelectedRows` | `IReadOnlyList<int>` | 0-based indices of selected rows; SAP returns a comma-separated string internally; returns empty list on error |

### Methods

```csharp
void   SetCurrentCell(int row, string columnName)
string GetCellValue(int row, string columnName)
void   SetCellValue(int row, string columnName, string value)
List<Dictionary<string, string>> GetRows(IEnumerable<string>? columns = null)
string GetCellTooltip(int row, string columnName)
bool   GetCellCheckBoxValue(int row, string columnName)
string GetSymbolsForCell(int row, string columnName)
void   PressEnter()
void   SelectRow(int row)
void   ClickCell(int row, string column)
void   DoubleClickCell(int row, string column)
void   PressToolbarButton(string functionCode)
void   SelectAll()
```

| Method | Notes |
|--------|-------|
| `SetCurrentCell(row, columnName)` | Must be called before reading tooltips, checkbox values, or right-click operations |
| `GetCellValue(row, columnName)` | Invokes COM `GetCellValue()`; returns empty string on error |
| `SetCellValue(row, columnName, value)` | Invokes COM `ModifyCell(row, columnName, value)` |
| `GetRows(columns)` | Reads all `RowCount` rows; if `columns` is `null` uses all `ColumnNames`; returns `List<Dictionary<string, string>>`; does **not** auto-scroll |
| `GetCellTooltip(row, columnName)` | Returns empty string on error |
| `GetCellCheckBoxValue(row, columnName)` | Returns `false` on error |
| `GetSymbolsForCell(row, columnName)` | Returns icon/symbol key string; returns empty string on error |
| `PressEnter()` | Confirms in-cell edit |
| `ClickCell(row, column)` | Invokes COM `Click(row, column)` — follows hyperlinks, tree nodes |
| `DoubleClickCell(row, column)` | Invokes COM `DoubleClick(row, column)` |
| `PressToolbarButton(functionCode)` | Invokes COM `PressToolbarButton(functionCode)` |
| `SelectAll()` | Invokes COM `SelectAll()` |

`GetRows()` reads all rows without scrolling. Whether SAP returns off-screen row data from `GetCellValue()` without the viewport being scrolled to that row depends on the SAP GUI version and control implementation.

---

## Comparison

| Aspect | `GuiTable` | `GuiGridView` |
|--------|-----------|--------------|
| Column addressing | Integer index | String column name |
| Read all rows | `GetVisibleRows()` — visible only; scroll required for rest | `GetRows()` — all rows, no scroll |
| Return type for all rows | `List<string[]>` | `List<Dictionary<string, string>>` |
| Column enumeration | `ColumnCount` (integer) | `ColumnNames` (string list) |
| Multi-row selection | Not provided | `SelectedRows` property |
| Checkbox cells | Not provided | `GetCellCheckBoxValue()` |
| Tooltip per cell | Not provided | `GetCellTooltip()` |
| Symbol/icon cells | Not provided | `GetSymbolsForCell()` |
| Cell click / double-click | Not provided | `ClickCell()`, `DoubleClickCell()` |
| Toolbar button | Not provided | `PressToolbarButton()` |
| Select all | Not provided | `SelectAll()` |
| `SelectRow()` | `SetCurrentCell(row, "")` | `SetCurrentCell(row, "")` |
