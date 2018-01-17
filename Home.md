Welcome to the ClipRetain wiki!

## Initial work (v1.0 goals)
1. Text only operations/abilities for this tool
2. Save the history list in some database (SQLite, most likely)
3. Add some sort of a "Toast" like notification --- instead of the boring "alert" like (i.e. `MessageBox.Show("...")`) dialog boxes!

## ToDo (in no particular order)
> Not all of these are necessarily part of version 1.0
1. Capability of swapping contents
   - i.e. item #4 with #8 etc., in the ClipRetain history list

~~2. Add notifications functionality so that we can notify users on certain events (copy/remove/etc.)~~

~~3. Removal of multiple items from the ClipRetain history list~~

~~4. Monitor clipboard; on new copied item, add to ClipRetain history~~

5. Export to popular places such as DropBox etc.
6. Allow the setting of `max` records (5, 10, 15, 25, 50, 75, 100, unlimited)
7. Saving of ClipRetain history
   - SQLite db?
   - Option for encrypting the entire db
8. Stash ClipRetain into the tray
9. Auto-start option
10. Turn it into a service? (might have to, if copied item cannot be added whilst ClipRetain is minimized/in tray)
11. Come up with, and subsequently add, an icon for this app!
12. Remove seed/dummy data and populate with actual data from the saved history list
13. In the listview, add the counter column
14. Add settings / configuration window
15. Add copy and swap button which:
    - will copy the item from the history list and (either add to the end of history list? or replace the item, with what's in the clipboard, in history list?... hmmmm... think think!)
16. Splash screen? (or is that too much... hmmmm... think think think!)
17. When you double click one of the items, it opens a window showing full contents
18. Add four columns to the history list view:
    - `#`
    - `Content`
    - `Size` (bytes / kb / etc.)
    - `Secured / Password Protected`
19. `Save to disk` option...
20. Option to allow user to open "other" ClipRetain History Lists
    - e.g. on a computer, ClipRetain History is saved under the logged in user's username; this option will allow `User A` to open `User B`'s list
    - in order to open, however, the user will be prompted the *Administrator* password (in case the user is logged in as `Standard User`)
21. Option to allow user to Import ClipRetain History List (e.g. from DropBox / Flash Drive etc.)
22. Combine the imported ClipRetain History List with existing ClipRetain History List (the imported list will be appended to the existing list for the user who invokes the import action)
23. Password protect on export and require password for password protected imports (duh!)

~~24. Open the main window on bottom right (right above the task bar --- a la Jing)~~

25. Add __F__ ile menu and/or a toolbar menu
26. Double click a row in the list and open another window to view full content of the row
27. Upon loading the app, display detailed stats on the right side of "Currently in Clipboard"
28. Add `Move Up` and `Move Down` to the history list view

## Current/Future References & Bookmarks
- [WindowsIdentity Class](https://docs.microsoft.com/en-us/dotnet/api/system.security.principal.windowsidentity?view=netframework-4.7.1)