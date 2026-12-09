# Virtual-crime-scene-investigation-game-2D
A 2D detective game developed in C++ using WinBGIm (graphics.h), combining Human-Computer Interaction and Computer Graphics. Investigate crime scenes, collect and analyze evidence, interview suspects, connect clues, and identify the culprit across three playable cases.
==============================================================================
  VIRTUAL CRIME SCENE INVESTIGATION SYSTEM                         v1.0.0
  Semester project - Human Computer Interaction + Computer Graphics
  C++  |  Dev-C++ 5.11  |  TDM-GCC 4.9.2 (32-bit)  |  WinBGIm (graphics.h)
==============================================================================

A 2D detective game. You log in, open a case, read the police report, search
an illustrated crime scene for evidence, examine and compare clues, interview
suspects (who change their story when you confront them with evidence),
connect clues on an investigation board and finally accuse the culprit.

Three complete, playable cases are included:
  C01  The Midnight Affair           Homicide   Hard    12 clues, 4 suspects
  C02  Poison at the Grand Meridian  Poisoning  Medium   6 clues, 3 suspects
  C03  The Vanishing Diamonds        Burglary   Easy     7 clues, 3 suspects

Demo account (already in data/users.txt):   username  demo
                                            password  detective1
You can also register your own account from the Welcome screen.


------------------------------------------------------------------------------
 1. SETUP IN DEV-C++ 5.11
------------------------------------------------------------------------------
 a) WinBGIm must be installed in the TDM-GCC folder (once per computer):
      graphics.h, winbgim.h  ->  C:\TDM-GCC-32\include
      libbgi.a               ->  C:\TDM-GCC-32\lib
 b) Open VirtualCSI.dev in Dev-C++.
 c) Tools > Compiler Options: choose the "TDM-GCC 4.9.2 32-bit Release"
    compiler set (32-bit is required - WinBGIm does not work in 64-bit).
 d) The project already contains the linker parameters
      -lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
      -static-libgcc -static-libstdc++
    (Project > Project Options > Parameters > Linker).
 e) Press F11 (Compile & Run).

 Command line alternative: double-click build.bat (or run it in cmd). It uses
 C:\TDM-GCC-32 when present, otherwise C:\MinGW with the WinBGIm copy in
 ..\build_tools\winbgim (see section 7).

 The program needs its "data" folder next to VirtualCSI.exe. If the folder
 or any file in it is missing or damaged, it is recreated automatically.


------------------------------------------------------------------------------
 2. HOW TO PLAY (short version - full help is inside the program: F1)
------------------------------------------------------------------------------
 1. Log in (demo / detective1) -> Dashboard -> open "The Midnight Affair".
 2. Read the Crime Report, then "Enter Crime Scene".
 3. Move the magnifier over the room; objects light up. Click one ->
    Investigate -> Collect Evidence. Press H to outline unsearched places.
    The locked desk drawer needs a key that is somewhere else in the room.
 4. Evidence Locker: Examine every clue (reveals hidden details), Compare
    pairs of clues.
 5. Suspects: interview everyone. Locked questions open when you hold the
    evidence. Contradictions are shown in red and recorded as statements.
 6. Board: click a card, then another card, to tie them with red string.
 7. Accusation: choose the culprit and up to 3 supporting clues. Final!
 8. Results: verdict, the true story, timeline, key clues, score (max 1000).

 Keys: Esc = back / cancel, F1 = help, Tab/Enter in forms, arrows/PgUp/PgDn
       scroll, H = clues (scene), E = examine (evidence locker),
       Y / N in confirmation dialogs.


------------------------------------------------------------------------------
 3. PROJECT STRUCTURE
------------------------------------------------------------------------------
 main.cpp                 entry point, main loop, screen dispatcher,
                          navigation history, automated test runner
 app.h                    screen ids + shared state (user, open case)

 Graphics
 graphics_utils.h/.cpp    palette, fonts/text layout, panels, gradients,
                          double buffering, off-screen cache, transitions
 cg_algorithms.h/.cpp     DDA, Bresenham, midpoint circle/ellipse,
                          flood fill, boundary fill (written from scratch)
 icons.h/.cpp             vector UI icons, 24 evidence illustrations,
                          parametric suspect portraits (2D transformations)
 ui_components.h/.cpp     input, buttons, text fields, scroll bars, top bar,
                          status bar, tooltips, toasts, confirmation dialogs
 scene_art.h/.cpp         the three crime-scene illustrations

 Data
 file_manager.h/.cpp      safe text-file I/O (temp file + rename, recovery)
 data_defaults.h/.cpp     built-in copy of all case data files
 game_data.h/.cpp         data model, loading/validation, progress, scoring
 authentication.h/.cpp    accounts, demo password hashing, sessions

 Screens
 menu.h/.cpp              Welcome (animated) + About
 login_screens.cpp        Login + Register
 dashboard.h/.cpp         Dashboard with live statistics
 case_manager.h/.cpp      Case Files, Crime Report, in-case sidebar
 crime_scene.h/.cpp       interactive crime scene
 evidence.h/.cpp          Evidence Locker (examine / compare)
 suspects.h/.cpp          Suspects + Interview
 investigation_board.h/.cpp  cork board with strings
 accusation.h/.cpp        final accusation
 results.h/.cpp           verdict, solution, score, replay
 help.h/.cpp              Help (4 tabs)

 version.rc               Windows version information
 VirtualCSI.dev           Dev-C++ project       build.bat   command-line build
 data\                    all saved data (see section 4)
 tests\                   automated UI test scripts (see docs\TESTING.txt)
 docs\                    HCI notes, graphics algorithms, testing, demo guide


------------------------------------------------------------------------------
 4. DATA FILES  (plain text, one record per line, fields separated by |,
                 lines starting with # are comments)
------------------------------------------------------------------------------
 data\users.txt       USER|username|hash|salt|created
 data\session.txt     SESSION|lastUsername|remember(0/1)|loginTime
 data\cases.txt       CASE|id|title|crimeType|location|dateTime|difficulty|
                           summary|sceneStyle
                      VICTIM|case|name|details     FINDING|case|text
                      WITNESS|case|name|statement  OBJECTIVE|case|text
                      SOLUTION|case|culpritId|explanation
                      TIMELINE|case|time|event
 data\evidence.txt    EVIDENCE|case|id|name|icon|importance|foundAt|
                               relatedSuspect|description|hiddenDetail|isKey
 data\hotspots.txt    HOTSPOT|case|id|label|x|y|w|h|evidenceId|requires|
                              lookText|lockedText     (scene is 560 x 400)
 data\suspects.txt    SUSPECT|case|id|name|age|occupation|relationship|
                              motive|alibi|background|portrait
 data\interviews.txt  Q|case|suspect|qid|requires|question|answer|contra|note
                      ALT|case|suspect|qid|requires|answer|contra|note
                      requires: -  (always)   E04 (collected)   E04* (examined)
 data\comparisons.txt CMP|case|evidenceA|evidenceB|result
 data\results.txt     RESULT|user|case|accused|correct|score|evidencePct|
                             rank|date
 data\progress\<user>\<case>_case.txt        STATUS, REPORT, VISITED, VERDICT
 data\progress\<user>\<case>_evidence.txt    EV|evidenceId|examined
 data\progress\<user>\<case>_interviews.txt  ASKED|suspectId|questionId
 data\progress\<user>\<case>_board.txt       LINK|cardA|cardB , POS|card|x|y

 Error handling: missing folders are created; missing/empty/damaged case
 files are rebuilt from data_defaults.cpp; invalid and duplicate records are
 skipped; every save writes "file.tmp" first and then renames it, and a
 left-over .tmp file from an interrupted save is recovered on the next start.

 PASSWORD HASHING IS FOR DEMONSTRATION ONLY. Passwords are stored as a salted
 FNV-1a hash repeated 1000 times. FNV-1a is fast and not cryptographic - a
 real system must use bcrypt, scrypt or Argon2.


------------------------------------------------------------------------------
 5. TECHNICAL NOTES
------------------------------------------------------------------------------
 * The code is C++98 (it also compiles as C++11), so it works with the
   default settings of TDM-GCC 4.9.2.
 * Flicker-free drawing: every frame is drawn on a hidden page and shown with
   setvisualpage() (page flipping). Expensive artwork (crime scenes, cork
   board, backgrounds) is drawn once on page 2 and copied with
   getimage()/putimage().
 * WinBGIm text: settextstyle() leaks one Windows font per call and only has
   stretched fixed sizes, and text is drawn on an opaque box. graphics_utils
   fixes this with three Win32 calls on WinBGIm's own drawing surface
   (fonts created once, transparent text). All drawing still uses graphics.h.
 * setcolor()/setfillstyle() are wrapped (usePen/useFill) to avoid creating
   new pens and brushes when the colour has not changed (about 2x faster).
 * Strings are passed to WinBGIm as (char*) because the graphics.h shipped
   with many Dev-C++ setups declares char* instead of const char*.


------------------------------------------------------------------------------
 6. TROUBLESHOOTING
------------------------------------------------------------------------------
 "graphics.h: No such file"   -> WinBGIm is not installed (section 1a).
 "undefined reference to initwindow / BGI__GetWinbgiDC"
                              -> linker parameters missing, or a 64-bit
                                 compiler set is selected. Use 32-bit.
 "redeclaration of 'int right'" in graphics.h
                              -> known bug in some WinBGIm copies: in the
                                 printimage() declaration change the second
                                 "int right=INT_MAX" to "int bottom=INT_MAX".
 Program window opens and closes immediately
                              -> run it from the project folder so it finds
                                 (or can create) the data folder.
 "An Application Control policy has blocked this file"
                              -> Windows 11 Smart App Control sometimes blocks
                                 newly compiled, unsigned programs. Rebuild,
                                 or turn Smart App Control off in Windows
                                 Security > App & browser control.


------------------------------------------------------------------------------
 7. HOW THIS PROJECT WAS BUILT AND TESTED
------------------------------------------------------------------------------
 Dev-C++ / TDM-GCC 4.9.2 was not installed on the development computer, so
 all builds and tests were done with MinGW GCC 6.3.0 (32-bit) and WinBGIm 6.0
 compiled from source (..\build_tools\winbgim). The code was checked with
 both -std=gnu++98 and -std=c++11 (no warnings with -Wall -Wextra), and a
 Dev-C++ style build (each file compiled separately, then linked) was tested.
 The VirtualCSI.dev file itself has not been opened in Dev-C++ yet - please
 do a test build in Dev-C++ before the presentation.
 Automated UI tests (tests\*.txt, see docs\TESTING.txt) played all three
 cases from start to verdict (two correct accusations, one deliberately
 wrong), tested damaged data files, and passed.

 More documentation:  docs\HCI_PRINCIPLES.txt   docs\GRAPHICS_ALGORITHMS.txt
                      docs\TESTING.txt          docs\DEMO_GUIDE.txt
==============================================================================
