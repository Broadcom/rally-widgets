# My Availability

## Purpose
Shows whether you are underutilized, overloaded, or well-balanced for the current iteration. It's most useful for people who work on more than one project at a time. For each of your capacity records in a current iteration, the widget shows:
- Project
- Iteration
- Capacity (editable)
- Task Estimates (calculated by Rally)
- Load, as a bar and a percentage

This widget replicates the legacy My Availability app without requiring the Rally SDK or ExtJS.

## Features
- **Current Iterations Only**: Lists your capacity records for iterations whose start and end dates include right now, in open projects across the workspace. It is not limited by the page's project scope.
- **Missing Capacity Records Are Added**: Like the old app, when you are a team member of an open project whose current iteration has no capacity record for you, the widget creates one with a capacity of 0 when it loads. If a record can't be created (for example, you lack permission), or your teams can't be checked, the rest of the widget still loads and a note is shown.
- **Totals Row**: The first row shows total Capacity and total Task Estimates, with the workspace's task unit (for example `12.00 H`), and the combined Load (total estimates divided by total capacity). A zero total is shown blank, as in the old app.
- **Inline Capacity Editing**: Change a value and press Enter or leave the field to save. Task Estimates, Load, and the totals refresh after the save. If the save fails, the previous value is restored and a message is shown. Negative or non-numeric values are rejected. Clearing the field saves an empty capacity.
- **Read-only When Not Editable**: If you don't have permission to update a capacity record, its Capacity is shown as text instead of an input, as in the old app.
- **Load Bar**: Green from 1% to 79%, yellow from 80% to 99%, red at 100% or more, using the rounded percentage, like the old app. The bar is capped at full width and the percentage is always shown, so color is not the only signal. Load shows `--` when Capacity is empty or 0.
- **Sorting**: Click any column header to sort ascending, and click again for descending. The default is Capacity ascending.
- **Accessibility**: Column headers are keyboard-operable buttons that announce their sort direction. Capacity inputs are labeled with their project and iteration. The load bar is exposed as a progress bar.

## How to Use

### Installation
1. Build the widget with `npm run build my-availability`, then copy the contents of `deploy/my-availability-deploy.html`. (Or add it from the Subscription Widget Catalog, if your subscription has it enabled.)
2. In Rally, create or edit a Custom View.
3. Add a Custom HTML Widget to the page.
4. Paste the deployed HTML into the HTML Source field.
5. Save the widget and exit edit mode.

### Using the widget
1. The widget loads your capacity records for the current iterations automatically. No page filter is needed.
2. Review the **Load** column and the totals row to see whether you are underutilized (low load), well-balanced (green or yellow), or overloaded (red).
3. To change your capacity for an iteration, type a new value in its Capacity field and press Enter or click out of the field. Task Estimates, Load, and the totals update after the save.
4. Click a column header to sort by that column. Click it again to reverse the order.

### Settings
None. In edit mode the widget shows a message asking you to exit edit mode to view your availability.

## Custom View Filters Supported
None. The widget always shows current iterations and ignores any Iteration, Release, or Milestone page filter, as the old app did.

## Caveats and Assumptions
- **Always "now"**: "Current" means iterations whose start and end dates include the moment the page loads. There is no way to view past or future iterations.
- **Your records only**: The widget shows the signed-in user's capacity records, never another user's. Use Team Capacity Grid to see a team.
- **Workspace only**: Only the current workspace's capacity records are shown. Projects that are not open are excluded.
- **Not limited by page scope**: The widget ignores the page's project scope and shows every qualifying project in the workspace.
- **Permission to create and update**: Automatically adding missing capacity records and editing Capacity both require permission to create and update capacity records. Without it, the affected rows are read-only or a note is shown, and the rest of the widget still works.
- **Records are created on load**: Opening the widget can create data in Rally (a Capacity 0 record for each missing current iteration of a project you are a team member of). If the page is loaded twice at once and Rally reports that a record already exists, the widget ignores that error.
- **Left-over records**: Every capacity record you have in a current iteration of an open project is listed, including one left over after you were removed from a team and have no tasks there.
- **Task Estimates and Load are calculated by Rally**: The widget doesn't compute them per row. After a save it re-reads the record, and if that read fails a note asks you to refresh the page.
- **Task unit**: The totals row uses the first letter of the workspace's task unit name (for example `H` for Hours).
- **Sort is not remembered**: The sort resets to Capacity ascending each time the page loads. Empty values sort before all numbers when ascending.
- **Locale**: Numbers and percentages use the browser's locale. Labels and messages are in English.
- **More than 200 records**: Each query requests up to 200 records (one page). Users with more current capacity records than that would not see the rest.

## App Equivalent
My Availability

## Differences from App Equivalent
- **Workspace**: Only the current workspace's capacity records are shown.
- **Data Source**: Uses the public Rally Web Services API instead of the old app's internal endpoint. The old app also added a capacity record silently on every load. This widget does the same through the public API, which needs permission to create capacity records.
- **Sort Is Not Remembered**: The old app saved your sort choice. The widget goes back to Capacity ascending each time the page loads.
- **Empty Values When Sorting**: Empty Capacity, Task Estimates, or Load values sort before all numbers when ascending.
- **Which Records Are Shown**: The widget shows every capacity record you have in a current iteration of an open project. The old app showed only projects where you were a team member or owned a task in a current iteration, so a record left over after you were removed from a team, with no tasks, appears here but not in the old app.
- **Number Formatting**: Numbers and percentages use the browser's locale. Labels and messages are in English.
- **Styling**: Updated to the Rally widget look. The load bar uses the old app's colors and thresholds.

## Performance Implications
On load, the widget makes two read requests in parallel: your capacity records, and the current iterations of open projects you're a team member of. On a view where it has to add missing capacity records, it also makes one create request per missing record and reloads your capacity records once. Each capacity save makes one update and one read.
