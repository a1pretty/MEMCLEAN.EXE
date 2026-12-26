# MEMCLEAN
MemClean is a tiny memory monitor and cleaner for Windows 3.1. It shows free memory, largest free block, and USER and GDI resources, updated every 2 seconds. One click compacts memory and can empty the clipboard too. Run it with /q for a silent clean, or /qc to clear the clipboard as well. Under 5 KB, no install needed.

MemClean 1.1
============
A small memory monitor and cleaner for Windows 3.1


WHAT IT DOES
------------
MemClean shows, updated every 2 seconds:

  - Free memory
  - Largest free block
  - Free USER and GDI resources (in percent)

"Clean now" asks Windows to compact memory and discard code and
data that it can load again from disk when needed.


REQUIREMENTS
------------
  - Windows 3.1 or later 3.x version
  - TOOLHELP.DLL (supplied with Windows 3.1)


INSTALLING
----------
1. Copy MEMCLEAN.EXE to any directory, for example C:\MEMCLEAN.
2. In Program Manager choose File, New, Program Item.
3. Enter the path to MEMCLEAN.EXE and choose OK.

To remove MemClean, delete the file and its icon. It does not
create any files or change any .INI settings.


USING IT
--------
  Clean now             Compact memory (Alt+C)
  Exit                  Close the program (Alt+X)
  Empty clipboard too   Also clear the clipboard when cleaning
                        (Alt+B). Anything on it will be lost.

After a clean, the "Last clean" line shows how much memory was
gained and the largest block before and after. A minus sign means
other programs took more than was freed.

Enter cleans (or exits, if Exit is selected). Esc closes the window.

Only one copy runs at a time. Starting it again brings the
open window to the front.


COMMAND LINE
------------
  MEMCLEAN        Open the window
  MEMCLEAN /q     Clean silently, then exit
  MEMCLEAN /qc    Same, and empty the clipboard as well
                  (/c does the same)
  MEMCLEAN /?     Show this list


GOOD TO KNOW
------------
  - The gain can be temporary, because Windows reloads discarded
    code and data when programs need them again.
  - MemClean cannot recover USER or GDI resources lost by other
    programs. Restart Windows to get those back.
  - "Largest free block" is an estimate and never shows more than
    16320 KB, the most one block can be in Windows 3.1.


CHANGES IN 1.1
--------------
  - No longer stays loaded without a window when resources are too
    low. It shows a message and closes instead.
  - Opens a window even if another copy is stuck without one.
  - "Largest free block" is limited to memory that is really free,
    and reading it no longer compacts memory every 2 seconds.
  - Enter, Space and Esc work as soon as the window opens.
  - No flicker: only figures that change are redrawn, and nothing
    is updated while minimized.
  - Checkbox and text follow the button colors in Control Panel.
  - Tells you if the clipboard could not be emptied, or if no
    Windows timer was free.
  - The window adjusts to large display fonts.
  - Command line options must be whole words.
  - Program memory is moveable instead of fixed.
 

