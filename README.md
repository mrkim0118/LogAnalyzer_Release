<p align="center">
  <img src="assets/icon.png" width="128" alt="LogAnalyzer icon">
</p>

<h1 align="center">LogAnalyzer</h1>

<p align="center">A Windows log viewer with search, highlighting and timing charts</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a></p>

LogAnalyzer reads every log file in a folder, merges the rows by time and lets you filter them by process, file, kind and time range. It searches the original text, highlights strings and draws keyword events on a timing chart that flags abnormal intervals. It is a C# WinForms app for .NET Framework 4.8 and never modifies the source logs.

## Download

Get `LogAnalyzer-Setup.exe` from the [Releases](https://github.com/mrkim0118/LogAnalyzer_Release/releases/latest) page and run it. It installs for the current user without admin rights and adds a Start menu shortcut (and a desktop shortcut if you choose).

## Features

- **Merged log**: Loads a folder with its subfolders and shows all rows in time order.
- **Filters**: Narrow the rows by process, file, kind and time range. Search and charts follow the same filters.
- **Search**: Find text with case-sensitive and regular expression options, and double-click a result to jump to the row.
- **Column view and highlights**: Separate date, time, process, kind, log and line columns, with colors for strings you pick.
- **Process colors and dark mode**: Tint rows by process, and switch between light and dark.
- **Timing chart**: Shows keyword events on lanes with zoom, pan and links to the log rows.
- **Interval checks**: Marks intervals outside the tolerance in red, both within one keyword and between two linked keywords.
- **Keyword presets**: Keeps keywords and highlights for each program in its own INI file.
- **Range export**: Saves the original rows of a selected chart range to a `.log` file.
- **Separate windows**: Opens the merged log, search results and chart in their own windows.
- **Flexible log formats**: File patterns, encodings, time formats and process rules are configurable.
- **Update check**: On launch, checks the latest GitHub release and asks whether to download and install the new version.

## Requirements

- Windows 10 or 11, x64
- .NET Framework 4.8 or later

## Usage

1. Click **찾아보기** (Browse) to open the folder picker. Click the address bar or press **Alt+D**, paste the log folder path and press **Enter**, then click **폴더 선택** (Select Folder) to load the logs. You can also use the path box and the **불러오기** (Load) button in the main window. Subfolders are included.
2. Select a process or file name on the left to view it alone. **전체 보기** (View All) returns to the merged view. The checked files and the kind filter at the top also apply to search and charts.
3. The default is a column view without task colors. **프로세스 구분** (Process Colors) tints the merged log, search results and process list. Select a process and click **배경색** (Background Color) to open the color palette. **다크 모드** (Dark Mode) darkens the neutral background, and the process colors too when they are on.
4. Type text in the search box at the bottom. Results appear below when you stop typing or click **검색** (Search). Case-sensitive and regular expression options are available. Double-click a result to go to the original row.
5. Double-click a row in the main log to see its full original text. The right-click menu copies the original text. Drag column widths and the borders between viewers to resize them.

Clicking a row in the merged log or search results moves the vertical line of the chart to that time. If the row is outside the zoomed range, the time axis moves and the zoom level stays. Rows without a recognized time do not move the chart.

### Keyboard Shortcuts

These work in the main window and in the separate windows for the merged log, search results and timing chart.

| Key | Action |
|---|---|
| `Alt+←` / `Alt+→` | Snap the window to the left or right half of the monitor (without the taskbar) |
| `Alt+↑` | Maximize |
| `Alt+↓` | Undo one step of maximize or snap; minimize a normal window |
| `Alt+↓` / `Alt+↑` in a preset or kind list | Open or close the list |
| `Ctrl+C` | Copy the selected part of a log row |
| `Shift` + wheel | Scroll the chart lanes vertically |

In a narrow window, scroll to reach the tools.

### Separate Windows

- **새 창** (New Window) on a viewer opens the merged log or search results in its own window. Pick processes or files under **Task / 파일** (Task / File) on its left, and check the ones to include. **전체 보기** returns to all tasks, and **배경색** changes the color of the selected process.
- Selections and checks are shared with the main window and the other separate windows, and filters, search and chart links keep working. Drag the border between the sidebar and the log to change the width.
- **원래 위치** (Original Position), **뷰어 가져오기** (Bring Viewer Back) or closing the window restores the viewer.

### Time Range

The default is all time. Check **시간 구간** (Time Range) in the sidebar and set **시작 / 끝** (Start / End) to limit the merged log, search results, timing chart and separate windows to that range. It combines with the task, file, kind and search conditions, and the time axis uses the same range.

- The range is set in seconds and includes the whole end second: 10:50:10 to 10:50:13 also includes 10:50:13.999. The same second on both sides shows just that second.
- Rows without a recognized time are excluded while the range is on. The range may span several dates as long as the start is not after the end.
- If the start is after the end, a time range error appears at the bottom and the last valid result stays.
- **전체 시간** (All Time) or unchecking the time range turns the filter off. The task, kind and search conditions stay.
- The app starts with all time. Loading a folder without the time filter fills the start and end with the earliest and latest times in the logs.

### Column View and Highlights

1. The default mode shows the date, time, process, kind, log and line columns. The date is `yyyy-MM-dd` and the time is `HH:mm:ss.fff`; search results and separate windows use the same columns. The `로그` (Log) text leaves out the date and time the parser recognized. The background is white, or neutral dark in dark mode.
2. With **프로세스 구분** off, drag over text in a `로그` cell of the merged log or search results and choose **선택 문자열 색상** (Selected Text Color) from the right-click menu to open the palette. The **강조 ▾** (Highlight) menu of the merged log has the same command. The selection stays within the row where the drag began. Press Ctrl+C to copy only the selected part.
3. The chosen background color applies to the same text in both viewers, using an exact, case-sensitive match.
4. Add colors for as many strings as you like. Setting a color for the same string replaces it, and the later setting wins where highlights overlap. **강조 지우기** (Clear Highlights) removes them all.

Highlights stay when you change filters, themes or windows. Changing or clearing them shows **저장 \*** (Save \*). **저장** (Save) at the top stores the keywords and highlights in the selected preset's INI, and they come back when you switch presets or restart. If you switch or close with unsaved changes, the app asks whether to save. Turning **프로세스 구분** on shows process colors instead; turning it off shows the highlights again.

Only the displayed text changes. The source files, original-text copy, detail view and original-text search are unchanged. Rows without a recognized time are shown as they are. Custom time regular expressions work the same way, and other dates or times inside the message are not removed.

### Timing Chart

- Keyword buttons above the chart turn each lane on or off. Scroll vertically or use Shift + wheel to reach lanes off screen.
- The mouse wheel zooms the time axis; drag or scroll horizontally to move in time.
- Hover over an event to see its time (in milliseconds) and original text. Click it to select the row in the main log. Events that share a pixel separate when you zoom in, and duplicate events at the same time are all kept.
- **새 창** at the right of the chart title moves the chart, preset list and keyword tools to a separate window. Task and file selections and row selections stay in sync. The chart area of the main window folds so the log viewers get more room. **원래 위치** or closing the window restores the chart height; if the main window became smaller, the height keeps the minimum space of both log viewers.

### Keyword Presets

- **키워드** (Keywords): Edit the text to match, enabled state, case sensitivity and chart color. Add, delete and reorder keywords, up to 1,000.
- Choose the preset for your program from the list at the top. The last selection returns on restart.
- **프리셋 ▾ → 새 프리셋** (Preset → New Preset): Enter a program name to make a preset without keywords or highlights. **현재 설정 복제** (Duplicate Current Settings) saves the current keywords, colors, interval checks and highlights under a new name.
- **프리셋 ▾ → 이름 변경 / 삭제** (Rename / Delete): Manage saved presets. An existing name is never overwritten, and at least one preset always remains.
- **저장** (Save): Writes to the selected preset's INI, `timing-presets/<program name>.ini` next to the executable.
- **프리셋 ▾ → INI 가져오기 / INI 내보내기** (Import INI / Export INI): Register an existing keyword file as a new preset, or make an INI to share with another PC. A failed import keeps the current settings.
- If there is no preset on first launch, `timing-keywords.ini` is copied to the **기본** (Default) preset. The old file is kept, and `timing-presets` is used from then on.

### Interval Checks

**이상 감지** (Anomaly Detection) compares the intervals between consecutive records of one keyword within the same process and kind. Set it with **로그 간격 (ms) (0=자동)** (Log Interval, 0 = automatic) and **로그 간격 허용 편차 (%)** (Log Interval Tolerance). It can be used together with keyword links. Hover over a red range to see the actual interval, the reference and the deviation; click it to go to those rows.

The default is an automatic reference with ±50% tolerance. The automatic reference is the median when the current filter result has at least five positive intervals. With fewer, nothing is judged automatically; enter a reference in ms to compare with a fixed period. Duplicate records at the same time are left out of the reference, but are checked as a 0 ms interval once there is one. Non-periodic logs and idle periods may also turn red, so choose strings and tolerances that represent the operating cycle.

### Keyword Links

Keywords are numbered 1, 2, 3… as you add them. Pick the number of another keyword in **연동할 키워드 순번** (Linked Keyword Number). For example, choosing 2 on row 1 links **log 1 → log 2** one to one in order of occurrence, across tasks and kinds within the current merged log. Each side uses its own text and case option.

- **연동 로그 간격 (ms)** (Linked Log Interval) and **연동 로그 간격 허용 편차 (%)** (Linked Log Interval Tolerance) are independent of the log interval settings. Links are checked whenever a number is set, even with **이상 감지** off. Choosing `없음` (None) grays out and locks both fields; choosing a number again keeps their values.
- A reference of 0 uses the median when the merged log has at least five completed positive intervals. Ranges outside the tolerance and the marks at both ends turn red, and the tooltip shows the numbers, keywords, actual interval and reference.
- If start logs are left over and later links fit the tolerance, the linking order is recovered within the number left over. Logs that stay unlinked turn red alone, with the tooltip `연동 대상 없음` (No Linked Log). Links with matching counts keep FIFO order so that real consecutive delays are not hidden. When start logs are left over, the automatic reference is the smaller of the forward and backward FIFO medians. This recovery is an estimate from order, count and the time tolerance, not from log identifiers.
- The numbers are the same in the keyword settings, chart lanes and keyword buttons. Moving a keyword keeps its links and updates the numbers; deleting a target removes only that link; renaming keeps it. A hidden keyword can still be a link target. Links are saved in the preset.
- A row is never linked to itself, and an unpaired start or end is not treated as an abnormal interval. Events outside the current task, file, kind and time filters are not used. Active end-text settings from earlier versions are converted to keyword numbers; if there is no target, a keyword is added so the reference and tolerance are kept.

### Range Export

Right-click the chart, choose **시작 지점 지정** (Set Start) and **끝 지점 지정** (Set End), then **선택 구간 내보내기…** (Export Selected Range). On a mark, the exact time of that log is used; on empty space, the position on the time axis. The range is shown with blue shading and dotted lines and includes both ends. Export is disabled if one side is missing or the start is after the end. **구간 선택 해제** (Clear Range) removes it.

The export saves the **original rows of the merged log** that match the current task, file, kind and time filters as a UTF-8 `.log` in time order. It is not limited to search results and keeps the dates and times. It works in both the main and separate charts, and the selection stays while you zoom and pan, but resets when the conditions or preset change the chart data. **취소** (Cancel) at the top stops the export; only a completed temporary file replaces the destination, so canceling keeps an existing file. Loaded source logs, including empty ones, are never overwritten.

### Log Formats

The app does not depend on particular process names or kinds. Configure these under **로그 형식** (Log Format).

| Setting | Usage |
|---|---|
| File pattern | Separate with semicolons, such as `*.log;*.txt` |
| Encoding | `auto`, `utf-8`, `949`, `utf-16`, or a .NET encoding name or code page |
| Time regular expression | Empty for automatic recognition. Custom rules use a `(?<time>...)` group |
| Time format | One .NET date/time format per line. Empty for the default formats |
| Base date for logs without dates | Applies to logs with only a time, such as `HH:mm:ss.fff` |
| Process rule | By relative folder or by a file name regular expression |
| File name regular expression | Applies to the file name without its extension. `(?<process>...)` is required, `(?<kind>...)` is optional |

The default file name rule takes the last `_suffix` as the kind. For example, `Surface_AlgTask_1_MAIN.log` is kind `MAIN` of process `Surface_AlgTask_1`. The relative folder path is part of the process name so that files with the same name in different folders stay apart. For other naming schemes, change the regular expression or choose the folder rule.

Automatic recognition supports `yyyy-MM-dd HH:mm:ss[.fraction]`, the ISO `T` separator, `yyyy/MM/dd`, time-only `HH:mm:ss`, and `.` or `,` as the decimal mark. An explicit offset such as `Z` or `+09:00` is converted to the **local time of the PC**. Times without an offset are used as written.

For example, set `at=16.11.2026|12:34:56,789;msg=done` like this:

```text
Time regular expression: at=(?<time>[^;]+)
Time format: dd.MM.yyyy'|'HH:mm:ss,fff
```

For Unix time, capture the number in the `time` group and enter `unix-ms` or `unix-s` as the time format.

Rows without a recognized time are kept as **시간 미인식** (Time Not Recognized) and placed after the timed rows, in order of file name and original line number. The chart shows only timed rows.

Automatic encoding follows the BOM first, then tries strict UTF-8, then CP949. Choose other encodings explicitly. Damaged or unreadable files are listed under **읽기 경고** (Read Warnings) instead of being mixed in partially. Empty files count as files but have no row in the tree.

### Preset INI Format

```ini
[TimingKeywords]
Version="1"
Count="1"

[Keyword0]
Text="Sequence Start"
Enabled="true"
CaseSensitive="false"
Color="#08B8CC"
CheckIntervals="true"
ExpectedIntervalMs="0"
TolerancePercent="50"

[TextHighlights]
Count="1"

[Highlight0]
Text="Sequence Start"
Color="#FFFF00"
```

The file is UTF-8 with BOM. In quoted values, write a backslash as `\\`, a double quote as `\"` and a line break as `\n`. Semicolons, `#`, `=` and Korean text are kept as they are. Interval settings missing from an older INI are read as check on, automatic reference and 50% tolerance.

Highlights are stored in order in `TextHighlights`, `Highlight0`, `Highlight1` and so on, up to 1,000. Later ones win where they overlap. An older INI without highlights is read as having none, so highlights from another preset never mix in.

## Data & Settings

The default install folder is `%LOCALAPPDATA%\Programs\LogAnalyzer`. Settings are stored next to the executable, so run the app from a writable folder. Reinstalling or updating keeps them, and they remain after uninstalling. To move presets, close the app and copy the files below to the other folder.

| Data | Location |
|---|---|
| Theme, last folder and preset, parser settings, process colors | `settings.ini` |
| Keywords, colors, interval checks and highlights of each program | `timing-presets\*.ini` |
| Old-format keywords used to make the first default preset | `timing-keywords.ini` |
| Setup downloaded by the update check | `%TEMP%` |

## Limitations

- The app is in Korean only.
- Data is a snapshot from when the files were loaded. There is no live watching; use **불러오기** to read new rows.
- The grid is virtual, but all data stays in memory, so very large logs depend on the available memory. See the [performance report](docs/performance-report.md) (Korean).
- A date change at midnight is not inferred for logs without dates. Use a format with dates, or load them by base date.
- Extract ZIP files before selecting the folder.

## Build from Source

### Build

Visual Studio with the .NET desktop development tools and the .NET Framework 4.8 developer pack are required. Open `LogAnalyzer.sln` and build Release, or run:

```powershell
.\build.ps1
```

### Test

```powershell
.\build.ps1 -Test
```

To include the sample log test, point to the sample ZIP first. It is not in the repository.

```powershell
$env:LOGANALYZER_SAMPLE_ZIP = '.\sample-logs\2026-11-16.zip'
```

The UI test takes the folder of the extracted sample and expects its 43,312 rows. It writes its settings to the Tests output folder and captures to `artifacts`.

```powershell
.\Tests\bin\Release\Tests.exe --ui .\sample-logs\2026-11-16
```

Results on the sample: 30 files (13 empty), 43,312 rows, 326 search hits for `Sequence Start` and 847 events of the default keywords. The tests also cover format, encoding and INI errors, cancellation, themes, and moving from search and chart to the original row.

### Release

Raise the version in `Program.cs` and `installer\LogAnalyzer.iss`, then build `dist\LogAnalyzer-Setup.exe` with [Inno Setup](https://jrsoftware.org/isinfo.php) 6.7.4 or later. Pass `-CompilerPath` if `ISCC.exe` is not in a default location.

```powershell
.\installer\build-setup.ps1
```

Upload the setup to the [LogAnalyzer_Release](https://github.com/mrkim0118/LogAnalyzer_Release) repository, which the update check reads.

## Project Layout

| Path | Contents |
|---|---|
| `Program.cs` | Entry point and startup update check |
| `MainForm.cs`, `MainForm.Designer.cs` | Main window, viewers, filters and presets |
| `TimingChart.cs` | Timing chart |
| `LogData.cs` | Log reading, parsing, search and timing data |
| `IniFile.cs` | INI settings and presets |
| `SettingsForm.cs` | Log format dialog |
| `KeywordForm.cs` | Keyword dialog |
| `GitHubUpdater.cs` | GitHub release update check |
| `Tests` | Engine and UI tests |
| `installer` | Inno Setup script, build script and license |
| `assets` | App icons |
| `docs` | Performance report |
| `timing-keywords.ini` | Default keywords |
| `build.ps1` | Build and test script |

## Libraries

- [Inno Setup](https://jrsoftware.org/isinfo.php) — installer (license in `installer/InnoSetup-LICENSE.txt`)
