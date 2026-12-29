# Quarterly Utilization Tracker — Detailed Summary

## Purpose

The Quarterly Utilization Tracker is a local, single-file browser app for consultants who need to monitor project/customer work against a quarterly productive-utilization bonus threshold. The default target is 65% of scheduled hours for the quarter.

## Logging assignments

- Add an entry with a work date, customer/project/assignment name, and productive hours.
- Multiple assignments can be recorded on the same day.
- Hours are entered in quarter-hour increments. The combined total for assignments on a workday cannot exceed 8 hours.
- Existing entries can be edited or removed. Entries may be corrected for earlier dates in the selected quarter.

## Schedule and utilization calculations

- The default schedule is Monday through Friday, 8 hours per workday.
- Polish public holidays are excluded from the automatic calendar calculation, including Easter Monday and Corpus Christi. Christmas Eve is excluded starting in 2025.
- The default quarterly scheduled-hours total is the eligible weekday count multiplied by 8.
- The productive-hours target is `scheduled hours × 65%`.
- The dashboard shows utilization to date, the quarter target, productive hours still needed, and remaining workdays.
- A user can set a manual scheduled-hours total for an individual quarter and reset it to the calendar estimate later. The override is saved per quarter and affects the dashboard and quarter reports. For current-quarter estimates, the manual total is prorated across that quarter's eligible workdays.

## Reports

- **Quarter report:** Select a quarter and year. It uses the full quarter's scheduled hours, including a manual override when present, and lists the recorded assignment entries.
- **Custom date range:** Select start and end dates (up to today). Scheduled hours are calculated from the weekday/Polish-holiday calendar; quarter overrides are not distributed into custom ranges.
- Report rows can be sorted by date, customer/project, or productive hours. Click a heading to sort and click it again to reverse the order.
- Filter report rows by a specific day or by text contained in a customer/project name. The summary figures remain for the full selected report period while filters narrow only the detailed rows.
- The 65% comparison in a custom-range report is informational. Bonus eligibility is based on the full quarter.

## Data storage and portability

- The app has no server account or cloud sync.
- In normal use, entries and scheduled-hours overrides are stored in the browser's local storage on the current device.
- **Download portable copy** creates a new standalone HTML file with the currently saved entries and quarter overrides embedded. Open that downloaded file on another device to continue with the included data.
- After making changes in a portable copy, download a new portable copy and move the newest file. The original HTML file does not update itself.
- Portable HTML contains assignment names and hours in readable form. Store it securely and follow company data-handling rules.

## Technical notes and limitations

- The app is implemented in one HTML file with inline CSS and JavaScript. It uses browser APIs only and has no external libraries, services, or network requests.
- Use a modern browser with JavaScript enabled.
- Clearing browser storage can remove the browser-local copy of data. Portable copies are a manual transfer/backup mechanism, not automatic synchronization.
- Holiday rules and scheduled-hours overrides should be checked against the consultant's applicable company policy and calendar.
