# Changelog (Open 5250)

> 日本語版は [`CHANGELOG_ja.md`](CHANGELOG_ja.md) を参照してください。 (Japanese version: see [`CHANGELOG_ja.md`](CHANGELOG_ja.md).)

Changes to Open 5250, most recent first.

Time-limited beta release. **Valid until 2027-03-31.** The source code is not published. Verified in a Japanese environment only (primary language 2962, QCCSID 65535).

---

## 2026-12-26 (v0.1.25-beta)

### Fixed

- **Entering symbols with the old code page 290 (cp5026_legacy)** — The characters `\`, `~`, `[`, `]`, `^` and `` ` ``, which are not in the old code page 290, were turned into blanks without any notice. They now behave as in IBM i Access Client Solutions with code page 290 (not extended).
  - `\` is sent with the same code as `¥` (X'5B') when typed, entered through the IME, or written by AUTOTYP, and as X'B2' when pasted. The "¥" key of a Japanese keyboard now enters `¥` even where that key returns `\`.
  - `~`, `[`, `]`, `^`, `` ` ``, `{`, `}` and `¢` cannot be entered. Typing them, or entering them through the IME, shows an error message; pasting skips only those characters. An AUTOTYP script stops with error code 26. Before, `{` and `}` were accepted and `¢` was sent as the substitution character.

- **Cursor jumping back** — If a screen update from the host arrived just after you moved the cursor by clicking or with the arrow keys, the cursor could jump back, and the next characters could go into a different input field. As in IBM i Access Client Solutions, an update that arrives while the keyboard is unlocked no longer moves the cursor.
- **Keyboard staying locked after a partial screen update** — When a host program updated part of the screen without an explicit unlock, the session could stay in X SYSTEM and refuse input. As in IBM i Access Client Solutions, the keyboard now stays unlocked.
- **Cursor position after some screen updates** — The cursor could end up in a different place than in IBM i Access Client Solutions when a host program redefined input fields without unlocking the keyboard, or asked for the cursor not to be moved.
- **Cursor position after System Request** — After you moved the cursor by clicking or with the arrow keys, canceling System Request or returning from a System Request screen with F3 put the cursor back where it was before the move. It now returns to the position you moved it to, as in IBM i Access Client Solutions.
- **No message when a paste failed** — The viewer now shows a message when a paste could not be completed because of a communication error or because another user has exclusive input.

- **Pasting text that contains control characters** — This now behaves as in IBM i Access Client Solutions.
  - A tab becomes a blank. Before, it was written to the input field as a control code (X'05').
  - Other control characters are sent as control codes. With cp5026_legacy, they used to become blanks.

- **Showing double-byte characters that are not in the code page** — Double-byte codes from the host that are not in the code page, and the substitution character (X'FEFE'), are now shown as "・", the same as in IBM i Access Client Solutions. They used to be shown as "�". With 5026 and 5035, characters found only in 1399 (such as ① and ㈲) are also shown as "・"; they used to be shown as they are. As in IBM i Access Client Solutions, 32 characters such as 摑, 俠, 頰 and 鷗 are still shown as they are.

- **Showing and entering kana with a semi-voiced mark and phonetic symbols in 1399** — 25 characters such as か゚, き゚, ト゚, ㇷ゚, æ̀ and ˩˥, which are one double-byte character in 1399 but two characters in Unicode, are now shown correctly and can be entered. Before, they were shown without the mark or accent, as "か" or "æ", and entering one sent two separate characters, such as "か" and the substitution character (X'FEFE').
  - 5026 and 5035 do not have these characters, so they are shown as "・", and entering one sends a single substitution character.
  - A font that contains these characters is needed to show them. With other fonts, they are shown in a different font or as "□".

## 2026-12-25 (v0.1.24-beta)

### Changed

- **Characters that are not in the session's code page** — Code pages 5026 and 5035 have a smaller set of double-byte characters than 1399, but characters found only in 1399 (such as ① and ㈲) were accepted and sent with codes that do not exist in 5026 or 5035. They are now sent as the substitution character (X'FEFE'), the same as IBM i Access Client Solutions does, and shown as "�". This applies to typing, IME input and pasting. An AUTOTYP script stops with error code 26 instead.

### Fixed

- **€ with code page 5035** — € is not in 5035, but it was sent as X'E1'. It is now handled as above.
- **Code pages 500 and 1148** — Characters such as !, [, ] and € were sent with the codes of another code page.
- **Accented characters on screen with code pages 037, 500 and 1148** — In the viewer, characters such as é could appear as other characters.

## 2026-12-22 (v0.1.23-beta)

### Changed

- **Expiry extended to 2027-03-31** — two months beyond the previous 2027-01-31.

- **Color schemes in the Colors window** — The built-in schemes no longer use product names: Solarized dark is now "Deep teal" and Gruvbox is "Warm dark" (in the Japanese display, the English names in parentheses were removed). Schemes with similar colors were merged, from fourteen to ten (High contrast into Light gray, Pale green into Cream, Nord into Soft dark, Dracula into Color-blind friendly). Saved schemes made from a removed scheme keep working.

### Fixed

- **Ctrl+V on the 5250 screen did nothing** — On a page opened over http the browser does not allow reading the clipboard, so nothing was pasted (the same happened with Caps Lock on). The screen now receives the pasted text in a way that needs no browser permission (Shift+Insert and the browser's Paste menu work as well). Ctrl+C with Caps Lock on was fixed too.
- **Pasting multi-line text left an extra character at the end of each line** — The carriage return of the Windows clipboard line ending (CR LF) was written as a character. It is now treated as part of the line break.
- **Nothing was shown when a viewer button action failed** — When connect, disconnect, new window, duplicate, running or editing an AUTOTYP script, or copy failed, the notice only went to a hidden line. The failure is now shown in a message box.

## 2026-12-14 (v0.1.22-beta)

### Fixed

- **Delete on a shift-out (SO) that has double-byte characters deleted the next double-byte character** — As in ACS, it is now rejected with the same "Cursor in protected area of display" error as on a shift-in (SI), and nothing changes. On SEU "SOSI" lines (27x132) the change could be saved with the character lost. Delete on the SO of an empty SO/SI pair still removes the pair.
- **The DUP character (X'1C') was shown as a blank** — It is now shown as "`*`", as in ACS (for example, the temporary DUP that SEU adds at the edge of a line), in both the screen text (get_screen) and the viewer.

## 2026-12-11 (v0.1.21-beta)

### Changed

- **Color schemes in the Colors window** — Solarized light was removed from the built-in schemes (too similar to Cream; fourteen schemes now). In the Japanese display, the common schemes now have Japanese names with the original name in parentheses (Solarized, Dracula, Gruvbox, Nord). Saved schemes made from Solarized light keep working.

### Fixed

- **Typing in the last position of an input field in insert mode wrote the character** — As in ACS, when the cursor is in the last position, the keystroke is now rejected with "No room to insert data" even if that position is empty (for example, the 10th character in User on the sign-on screen in insert mode). Previously the character was written and the cursor stayed in that position.
- **Opening the viewer logged a 404 error for favicon.ico in the browser console** — `/favicon.ico` now returns an empty response (the tab icon is unchanged).

## 2026-12-03 (v0.1.20-beta)

### Added

- **Color schemes in the Colors window** — fifteen built-in schemes (light backgrounds: Light gray, Cream, Pale blue, Pale green, High contrast, Solarized light; dark backgrounds: Standard, Color-blind friendly (based on the Okabe-Ito palette, distinguishable also under deuteranopia/protanopia simulation), Navy, Amber, Soft dark, Solarized dark, Dracula, Gruvbox, Nord; no pure white background, and pale backgrounds use text colors matched to their tint) can be chosen to change all element colors at once; every built-in scheme keeps text contrast at 4.5:1 or more (WCAG 2; High contrast 7:1 or more) and keeps the seven field colors distinguishable from each other. You can edit the colors and save them as a named scheme (💾 Save; the same name overwrites), and delete saved schemes (🗑 Delete). Saved schemes are kept in the browser (cookie), like the toolbar toggles.

### Fixed

- **Values typed in an input field below a selection field were not sent to the host** — when an input field was below a selection field (radio buttons, check boxes, push buttons) and overlapped its columns, the field was mistaken for the selection field, and the typed value was not sent with Enter (the host received a blank field). Present since the first version; found with a new 27x132 test screen.
- **The mouse pointer turned into an arrow over lines that are not GUI parts** — on grid lines and window borders (at the boundary between rows), the pointer became an arrow instead of the I-beam. The whole 5250 screen now shows the I-beam, and only GUI parts (push buttons, choices, scroll bars) show the arrow.
- **X SYSTEM flickered for too long** — In the version first published on 2026-12-03, on screens where the host rewrites a window at short intervals (such as a processing indicator), the viewer waited 30 ms after each screen and skipped intermediate screens that arrived in a row, so X SYSTEM flashed for longer than it actually lasted (about 0.5 s with several flashes when the window closed). The wait and the skipping have been removed, and every received screen is drawn. To match IBM i Access Client Solutions, X SYSTEM stays displayed for 50 ms after input is unlocked (ACS draws X SYSTEM for tens of milliseconds even for a lock of about 1 ms; consecutive locks when a window closes now show as one). This affects only the OIA display: keys are accepted from the moment input is unlocked, as in ACS.
- **Edit keys sent with MCP send_key did not show the error line** — Erase EOF, Field Exit, Delete, Dup and Field Mark in a protected area, and Dup and Field Mark in a field that does not allow Dup, were reported as errors in the result (JSON), but no error line appeared on the screen and the keyboard was not locked. As with key input in the Web viewer and in IBM i Access Client Solutions, the message now appears on the error line and the keyboard is locked (X II) until Reset.
- **The host alarm (ALARM) did not sound** — when the host requested the alarm (for example with WRITE TO DISPLAY), the Web viewer made no sound. It now plays a short tone.
- **Host commands now follow the 5250 specification (IBM 5494 Functions Reference)**:
  - CLEAR FORMAT TABLE was not processed, so the input field definitions remained.
  - READ IMMEDIATE, READ MODIFIED IMMEDIATE ALTERNATE and READ SCREEN TO PRINT WITH EXTENDED ATTRIBUTES were not answered, so the host kept waiting for a reply.
  - The ERASE TO ADDRESS order always erased the screen data, even when only extended attributes were selected.
  - When the host moved the cursor to the field in error with an error message (WRITE ERROR CODE), a screen write in the same response moved it back to the first input field (with the DDS ERRMSGID keyword the cursor did not move to the field in error).
  - In the Web viewer, double-clicking the right half of a double-byte character sent that column to the host as is (on screens that assign an AID key to double-click with the DDS MOUBTN keyword, the CSRLOC position was one column to the right). As with a single click, the first column of the character is now sent.
  - X'1C' (DUP) and X'1E' (field mark) in WRITE TO DISPLAY data were turned into nulls (the specification lists them as valid data characters). They are now stored as they are and returned as they are on a READ (as in IBM i Access Client Solutions).
  - A Start of Field (SF) at the address of an existing input field also replaced the field length and the FCW. As in the specification and IBM i Access Client Solutions, only the FFW and the leading attribute now change.
  - The PA1 to PA3, Clear, Help and Print keys also sent the input field data to the host. As in the specification and IBM i Access Client Solutions, only the cursor position and the key value are now sent.
  - CLEAR UNIT did not lock the keyboard and did not clear a pending READ or the error state.
  - CLEAR UNIT ALTERNATE set 27 rows by 132 columns even with the parameter that keeps the screen size (X'80').
  - A READ IMMEDIATE or READ SCREEN right after WRITE TO DISPLAY remained as a "pending READ" after it was answered (the data sent with the next AID key could change form).
  - The control character (byte 0) of WRITE TO DISPLAY did not lock the keyboard (it is unlocked by the same WRITE TO DISPLAY or by the following READ).
  - WRITE ERROR CODE TO WINDOW cleared the whole error line, including characters outside the window; only the specified column range is now rewritten.
- **Field Exit on the 5250 screen nulled the rest of a field with double-byte characters** — As in IBM i Access Client Solutions, it is now handled like Erase EOF (a double-byte run is closed with SI and the rest is filled with blanks).
- **Middle mouse button** — On a screen without a host PROGRAMMABLE MOUSE BUTTONS definition, the middle button moved the cursor and sent Roll Up; it now only moves the cursor, as in IBM i Access Client Solutions (nothing is sent to the host). On the right half of a double-byte character the cursor moves to the first column of the character. On a screen whose definition does not include the middle button, it does nothing (the cursor does not move either). This reverts the middle-button change in v0.1.19-beta, which was based on a misread measurement.
- **Attn locked the keyboard** — After Attn, the keyboard showed X SYSTEM until the host replied. As in the 5250 specification (IBM 5494 Functions Reference: Attn does not change the keyboard state or the cursor position) and IBM i Access Client Solutions, the keyboard state no longer changes.
- **Clicking a choice of a selection field left the cursor at the clicked column** — When a choice was clicked with the mouse, the cursor stayed in the clicked column (on the right half of a double-byte character, that column was sent to the host with the next AID key). As in IBM i Access Client Solutions, the cursor now moves to the first column of the choice text (the same column as when moving to the choice with the keyboard).
- **Insert mode was reset by Tab, Field Exit and Dup, and was not reset when the host cleared the screen** — The 5250 screen reset insert mode on Tab, Field Exit and Dup. As the 5250 specification (IBM 5494 reference: insert mode is reset by Reset or by pressing Insert again) and measurements of IBM i Access Client Solutions show, insert mode now stays on when you leave a field with Tab, Field Exit or the arrow keys (Dup is treated the same way). Insert mode on the 5250 screen is now reset when the host clears the screen (CLEAR UNIT, CLEAR FORMAT TABLE), as in IBM i Access Client Solutions. A Roll key in insert mode is sent to the host without an error. The specification calls it an error; this follows IBM i Access Client Solutions.
- **X SYSTEM flicker** — On screens where the host rewrites a window at short intervals (such as a processing indicator), X SYSTEM flashed for a shorter time than in IBM i Access Client Solutions; it is now shown for the same length (about 50 ms). When the window closes, X SYSTEM now appears once instead of flashing several times. When several screens arrive in a row, the viewer skips the intermediate ones and draws the latest.
- **Window frame lines** — Window frames drawn with line characters looked dotted; they are now drawn as continuous lines.
- **Shift characters when opening the 5250 screen** — The shift characters (SO and SI) around double-byte characters no longer appear briefly when the shift character display is turned off.

## 2026-11-26 (v0.1.19-beta)

### Added
- **Colors of the 5250 screen** — The window opened from the "Colors" icon on the toolbar sets the colors of the same elements as the "Colors" of IBM i Access Client Solutions (the 7 field colors, the 4 OIA indicators and the OIA background, the screen background, the active field, the crosshair ruler and the column separator). The cursor inverts the colors under it, as in IBM i Access Client Solutions. IBM i Access Client Solutions color settings (*.col) can be imported and exported from the same window. "Save" records them in the preset (quick connect always starts with the defaults).
- **Aspect ratio of the 5250 screen** — Drag the handle at the bottom-right of the 5250 screen to change the aspect ratio; double-click it to restore the default. The number of columns and rows and the column positions of characters do not change (only the column width and row height change). "Save" records it in the preset.
- **Crosshair ruler** — A toolbar button shows or hides a horizontal line on the cursor row and a vertical line on the cursor column (hidden by default). The line color can be set in the "Colors" window, and the crosshair ruler color in *.col files is read and written.
- **Cursor blink and shape** — The cursor icon to the right of the mouse wheel button on the toolbar opens a window to choose whether the cursor blinks (on/off), the blink speed (a slider) and its shape (block/underline). The default is a blinking block. It is saved the same way as the shift character display.
- **Dedicated release time** — The time after the tab using a dedicated session is closed until other tabs can open it can be set in the admin screen settings (0–60 minutes, default 5; previously fixed at about 5 seconds).
- **User-defined character list** — Copy is now an icon only, and the explanatory text was removed. The list is shown in the display language only (Japanese or English). Hovering over a glyph enlarges it.
- **Manual for using the 5250 screen is included** — The IBM 5250 MCP User Guide (PDF, Japanese and English) is now included. Behavior and restrictions that differ from IBM 5250 MCP are listed in section 4.7 of the manual.
- **IBM i user-defined character management** — "Get user-defined characters" on the administration screen gets the UDC glyphs (QIGC3232 and QIGC2424) of this partition over FTP, and UDCs on the 5250 screen are drawn with those glyphs (32×32 first; a UDC without a glyph is drawn as a dotted box with a diagonal line). "Show user-defined characters" opens a list (headed by the system name and host; EBCDIC, PC (Shift-JIS) and Unicode codes and glyphs) in a new tab, and the copy icon lets you paste a UDC into the 5250 screen. See manual section 3.10.
- **The "Status" column of the session list shows the user, function and status of the signed-on job** — In the same form as WRKACTJOB (e.g. MYUSER / CMD-WRKACTJOB / DSPW). Hover over it to see the full text.
- **English guide** — When the display language is English, "Help" opens the English guide.

### Changed
- **Toolbar toggles are saved in the browser you use** — Input field highlighting, column separators, shift character display, blinking, crosshair ruler, cursor, toolbar hiding and the display language are saved in the browser (a cookie) and start the same whatever the port number (previously saved in the preset, and quick connect always started with the defaults). The font is still saved in the preset.
- **ILE API waits for the IBM i response after sending a key** — I5250KEY and I5250TXT (and the RPG procedures) now wait up to 30 seconds for the IBM i response after a key that gets a response (ENTER, F keys and so on). I5250SCR called afterwards reads the next screen directly (previously the screen had to be read every second until it changed). The SMPSGN sample in manual section 5.12 was simplified accordingly.
- **Initial display language and quick connect code page follow the primary language** — When the primary language of the IBM i is Japanese (2962 or 2930), the sign-in page, administration page and 5250 screen are shown in Japanese; otherwise in English (the 5250 screen used to follow the browser language when not Japanese). The default host code page for quick connect is 5026 for Japanese and 037 otherwise.
- **Buttons on the administration screen** — Settings (gear) and "Get" / "Show" of IBM i user-defined character management now have an icon, a label and a border. Icon buttons show a tooltip on hover.
- **The empty box below the 5250 screen is no longer shown** — It showed the communication phase for a moment only, so usually only an empty box was visible. The 5250 screen gets that space.
- **Section colors and the place of user-defined characters on the administration screen** — "Active sessions" has a light blue background and "Start a new session" a light green one, to tell them apart. "IBM i user-defined character management" (Get / Show) moved into the Settings window (the gear).
- **Code page and screen size of active sessions** — Hovering over the preset name in the list shows the host code page and screen size of that session (also for quick connect).
- **Layout of the administration screen** — "Start" is placed next to the "Start a new session" heading, and quick connect (the default) or a preset is chosen with radio buttons. The preset list and the AUTOTYP script list are folded. The settings moved to a window opened from the gear at the right end of the "Active sessions" heading. The mode of a shared session is shown as "Shared (n)".

### Fixed
- **A tab of a previous session no longer takes the next session** — A tab left open from a session that used the same port could reconnect automatically to the next session started on that port by someone else and become its owner. Each session now gets a new internal identifier when it starts, so old tabs cannot connect (the identifier is not shown on screen).
- **Pressing Help after a host error (such as "Function key not allowed") did not show the message help** — As in IBM i Access Client Solutions, the IBM i "Additional Message Information" is now shown (Help is sent as Help in the error state, as the 5494 specifies). Reset after returning from the help restores the original last line.
- **The glyphs of GUI elements were changed to be close to those of ACS** — Window borders, scroll bars, selection indicators and so on. The menu bar separator is a double line, and the top corners of a pull-down have the same shape as in IBM i Access Client Solutions.
- **A session that never received the sign-on screen was shown as "Signed on"** — When the connection is made but the sign-on screen does not arrive (the IBM i subsystem is not active, an English session connected to a Japanese subsystem, and so on), the status is now "Waiting for sign-on". A lost connection is now shown as "Disconnected" instead of "Not connected".
- **Ending a "Waiting for sign-on" session with "Wait" (*CNTRLD) never finished** — There is no job to sign off, so it is now disconnected without waiting (ENDI5250 DELAY(*NOLIMIT) and STRI5250 RESTART(*YES) used to hang).
- **"Immediate" (*IMMED) was not accepted for a session already ending with "Wait" (*CNTRLD)** — As with ENDJOB, a later "Immediate" now takes priority.
- **In an English (037 etc.) session, programs that read the screen (QsnRtvScr etc.) failed with CPFA306** — The query reply now reports the ideographic (kanji) capability only for the Japanese terminal (5555).
- **A paste that entered no characters (the field did not accept the first character) still marked the field as modified** — The field content did not change, but the field was sent to the host as modified with the next AID key, and a following Erase Input cleared the value the host had displayed. As when a typed key is rejected, the field is no longer marked modified (5494: pasting is the same as typing the keys).
- **Copying a multi-row selection copied nothing when a later row started on the right half of a double-byte character** — As in IBM i Access Client Solutions, nothing is copied only when the first row starts on a right half; on later rows that character is dropped and the rest is copied.
- **Backspace right after an SI (shift-in) stopped on the SI column** — As in IBM i Access Client Solutions, the cursor skips the SI and moves to the start of the preceding double-byte character.
- **Paste while input-inhibited (X SYSTEM) was written to the screen immediately** — As in IBM i Access Client Solutions, it is discarded (typed characters are still kept as type-ahead).
- **Arrow, Delete, Backspace and End (Erase EOF) keys pressed while input-inhibited had no effect after the unlock** — Like typed characters, they are now kept as type-ahead and applied in order after the unlock (as in IBM i Access Client Solutions).
- **A right click (also Shift + right click and Shift + middle click) moved the cursor to the clicked position** — As in IBM i Access Client Solutions, it does nothing unless the host defines the mouse button.
- **A middle click only moved the cursor** — As in IBM i Access Client Solutions, it moves the cursor and then sends Roll Up (next page), unless the host defines the button.
- **In an English (037 etc.) session, confirming kanji with the IME was rejected ("Field data must be alphanumeric")** — As in IBM i Access Client Solutions, characters not in the code page are written as "?" one column each (same as paste).
- **The slider position and size of short scroll bars differed from IBM i Access Client Solutions** — Now drawn the same way as the 27 cases measured in IBM i Access Client Solutions.
- **Scroll bar clicks sent different data from IBM i Access Client Solutions** — The cursor is no longer moved (only when the definition requests it), the scroll bar column is sent correctly, an arrow sends nothing when the slider is already at that end, and a click in the shaft sends the scroll bar size as the increment (5494 specifies 0; this follows IBM i Access Client Solutions as an exception).
- **Message when the file of a FILE:// URL hotspot does not exist** — As in IBM i Access Client Solutions, it is now "Path not found: FILE://…" (the URL as shown on the screen; previously "File not found: /…", or only an English reason when the host is not this partition or the share does not exist).
- **Window borders had no shadow** — As in IBM i Access Client Solutions, the right and bottom borders have a shadow.
- **The second and later push buttons placed side by side in one field were shifted one column to the left** — They now use the same spacing as IBM i Access Client Solutions (button frame width plus the gap between buttons).

## 2026-11-24 (v0.1.18-beta)

### Added
- **Per-session inactivity timeout and post-sign-on command when starting a session with an HTTP request** — `inactivity_timeout` (0 to 300 minutes, 0 = none) and `signon_command` (1 to 255 characters) of `POST /api/sessions`. The session status now has `last_activity_at` (time of the last exchange) and `inactivity_timeout` (for integration with other systems; User and Administration Guide section 4.6).
- **Sessions per process** — Added to "Settings" on the administration page (1 / 10 / unlimited, default 10). One server process handles several sessions, and a new session goes to the process with the fewest sessions. Starting 30 sessions went from 41.5 to 6.9 seconds and memory from 1,976 MB to 134 MB (both when put in one process). The risks (an abnormal end or forced end of a process ends all of its sessions; heavy processing makes other sessions wait) are described in the administration page help and manual section 3.7. A session's screen cannot see or operate other sessions of the same process.

### Changed
- **The browser tab icon is now a terminal** — The 5250 screen shows a terminal icon with a blue frame and green text, and the administration page one with a blue frame and amber text (previously the default globe icon).
- **Messages of the commands and the ILE API are now CPF9897 (previously CPF9898)** — The text of CPF9898 is "&1。" and adds a period, which was shown after a blank. Programs that use `MONMSG MSGID(CPF9898)` must be changed to `CPF9897`.
- **Message texts were cleaned up** — Blanks between double-byte and single-byte characters were removed (EBCDIC inserts shift characters there, so the blanks were doubled), and texts ending in a double-byte character end with a period. Messages returned from the server are in uppercase (lowercase letters turn into katakana in 5026 jobs). Command prompts and object texts follow the same rules.
- **The license is now an expiry date only** — Previously it started only on an IBM i with the licensed machine serial number and partition. It now starts on any IBM i until the expiry date (2027-01-31).
- **Published** — Distributed on GitHub (GuriCat/Open5250).
- **Library I5250 is distributed as a save file** — The ILE API and CL commands are restored from `I5250.SAVF` in the package (IBM i V7R4M0 or later; manual section 2.2).
- **The administration page job runs at run priority 20** — The administration page job runs `CHGJOB RUNPTY(20)` at startup, and session processes inherit it (previously the QSYSWRK default of 50). Typed input is less likely to be delayed even when other batch jobs keep using the CPU.
- **Session logs are deleted after 7 days** — Dated session logs in `log/` (`*_YYYYMMDD-HHMMSS.log`) older than 7 days are deleted by the administration page at startup and once a day.
- **Host names in URL hotspot file:// and in STRPCCMD `\\host\…` are checked by name resolution** — Previously they were only compared as strings with the names of this partition (localhost, system name, host name, own IP), so aliases in the host table or DNS (for example LOOPBACK) were treated as "not this partition" and not opened. They are now resolved to an IP address and opened if it is this partition's IP. Because name resolution on IBM i can take time (8 seconds per name on the test system), resolution starts as soon as a file:// appears on the screen, and the result is remembered for 10 minutes.
- **A session started on the same port right after a session ended could not be opened from the 5250 screen** — The step that closes the ended session's 5250 screen port 0.5 seconds later also closed the 5250 screen of a new session started on the same port in the meantime. A port used by a new session is no longer closed, and when the specified port is in use the number no longer shifts to another one (that made the number in the administration page list differ from the actual one).
- **The administration page heading and browser tab name are now "Open 5250"** — The heading is "Open 5250 セッション管理" ("Open 5250 Session Manager" in English) and the tab name is "Open 5250" (previously "IBM 5250 セッション管理" and "IBM 5250").

### Fixed
- **Viewer selection could not select a single column** — Mouse drag and Shift+Arrow can now select one column (including half of a double-byte character). Shift+Arrow moves the corner of the selection without moving the cursor (as in IBM i Access Client Solutions).
- **Copy included a whole double-byte character when only half of it was in the selection** — As in IBM i Access Client Solutions, that character is not copied. When the left edge of the selection is the right half of a double-byte character, nothing is copied. Shift-character columns become blanks.
- **Grid lines of the screen behind a window showed through inside the window** — As 5494 specifies (creating a window clears its area), grid lines inside the window area are cleared.
- **Double-byte line-drawing characters (such as ━) were drawn in a different font from other characters and did not join** — They are now drawn in the same font as the rest of the screen.
- **Clicking the right half of a double-byte character put the cursor in the middle of the character** — As in IBM i Access Client Solutions, it goes to the start of the character.
- **Paste put single-byte characters into J and G fields (double-byte only) and mixed single- and double-byte characters in E fields** — As 5494 specifies (paste is checked like typing), each character is checked and the paste stops at the first error. As in IBM i Access Client Solutions, no message is shown.
- **Paste in insert mode overwrote, and the cursor moved after a paste** — In insert mode the following characters are now shifted right. After a paste the cursor stays at the paste start in both modes (as in IBM i Access Client Solutions).
- **Paste stopped silently when there was no room to insert, did nothing at a protected position, and wrote nothing (not even "12") when "12A" was pasted into a numeric field** — It now matches measurements in IBM i Access Client Solutions. When there is no room to insert, it inserts what fits, shows "No room to insert data", and leaves the cursor where it stopped. At a protected position, it pastes into the next input field (the cursor does not move; 5494 specifies an operator error, so this is an exception that follows IBM i Access Client Solutions). In fields such as numeric-only fields, it writes the characters before the first one that is not accepted (no message).
- **Pasting kanji or half-width katakana in an English (037 or other single-byte) session garbled the screen** — they were written as double-byte characters. As in IBM i Access Client Solutions, characters not in the code page are now written as "?" in one column (the host receives the same characters).
- **The notice shown on the 5250 screen when a PC command (STRPCCMD) ran is no longer displayed** — The result of the run is not shown on the screen.
- **Mixing half-width letters and half-width katakana in an E-type (DBCS-either) field was rejected** — In 5026 (katakana) sessions, the input check of MCP send_text and AUTOTYP counted half-width katakana as double-byte and rejected "Aｱ" with "Field data must be alphanumeric". It now uses the code page table, like the viewer.
- **In an error line inside a window, the error text overlapped the area left of the window when that area had half-width katakana** — half-width katakana were counted as two columns.
- **Half-width katakana confirmed with the IME was rejected with "Field data must be alphanumeric" in fields that do not accept double-byte characters** — In 5026 (katakana) sessions, characters confirmed with the IME are now classified as single- or double-byte by the code page table (typing one character at a time was fixed on 2026-11-10).
- **When the same PC command (STRPCCMD) string was run twice in a row, the second one was not run and the IBM i program stopped waiting for the reply** — The second one is now run too.
- **An English sign-on screen (Sign On) was not recognized as a sign-on screen** — With an interactive subsystem whose primary language is English, in cp1399 and similar sessions, the status display on the administration page and the controlled end of ENDI5250 (waiting for the sign-on screen) did not finish. The screen bytes are now also read as 037 to decide.
- **The share name of files in shared folders (URL hotspot `file://`, PC command `\\host\…`) is now converted to an IFS path using the NetServer file share definitions** — Previously the share name was only treated as a directory name directly under the root, so files in shares whose name differs from the path (for example share LMS → /tmp/PCDOC) could not be opened. Share names not in the definitions (QSYS2.SERVER_SHARE_INFO) are not opened.
- **The description of PC commands (STRPCCMD) was expanded** — How the target is decided (the target of START; URLs and shared-folder files decided by the leading characters) and the restrictions are described in sections 4.5.1 and 3.8.4 of the User and Administration Guide.
- **Starting sessions at the same time assigned the same port** — When several sessions were started almost simultaneously from the administration page, the same port was assigned and the same session could be returned to two people.

---

## 2026-11-10 (v0.1.17-beta)

### Changed
- **Names with "N" were unified to "I"** — Mixed names were aligned to I5250.

  | Old | New |
  |---|---|
  | Library `NODE5250` | `I5250` |
  | Install dir `/node5250` | `/i5250` |
  | Commands `STRN5250` / `ENDN5250` | `STRI5250` / `ENDI5250` |
  | Administration page job `N5250ADM` | `I5250ADM` |
  | Help `N5250H`, data area `N5250DIR` | `I5250AH`, `I5250DIR` |
  | Log `log/n5250cmd.log` | `log/i5250cmd.log` |

  RPG declarations and binding become `/COPY I5250/QRPGLESRC,I5250API_H` and `H BNDDIR('I5250/I5250')`.
- **The connection target of a preset can be specified** — On the connection configuration screen you can enter a host name (or IP address) and port (blank = this partition 127.0.0.1:23). A "Target" column was added to the list. Quick connect connects to this partition.
- **The default of shared/dedicated is now dedicated** — For the preset rows on the administration page and the default of MODE of `I5250STR` (*DEDICATED). Shared is a special use where several people view and operate the same session at the same time.
- **Quick connect no longer opens the screen automatically** — As with presets, "Start" starts the session and "Open" in the list shows the screen.
- **Dedicated is the default everywhere** — The administration page API, `start-session.sh`, and ILE `I5250_Start` (when Mode is blank) are now dedicated too (previously shared). Shared is a special use where several people view and operate the same session at the same time.
- **The product name shown on 5250 screens is now "OPEN 5250"** — The prompt titles and help of STRI5250 and ENDI5250, the end messages, and the object descriptions of library I5250. It is in uppercase so that it is not garbled on Katakana code pages. The footer of the administration page is also "Open 5250".
- **Added the manual `docs/Open5250-Guide.pdf` (User and Administration Guide)** — Operating procedures, CL command syntax, ILE RPG procedure specifications, with pictures.
- **Presets are now one file per preset** — `/i5250/presets/<name>.i5250` ("key=value" per line). The settings screen on the administration page is unchanged.
- **5250 screen display settings (input field highlighting, column separators, shift character display, blinking, font, toolbar hiding) start from the defaults each time for quick connect** — Previously they were saved in the browser, but the storage was per session port and ports are reused, so a session started with the state of the previous user of that port. For sessions started from a preset, the switched state is saved in that preset's file and used the next time that preset is started. Only the display language is saved in the browser.
- **"End" in the list was merged into a "Disconnect" button** — Choose "Immediate" (default) or "Wait" (seconds) on its right.
- **"Saved" and "Deleted" on the administration page are shown in green** — Previously they were red like errors.
- **The window mode switch and microphone (voice input) buttons were removed from the 5250 screen toolbar** — They did nothing in Open 5250.
- **The person icon on the 5250 screen toolbar shows whether the session is dedicated (one person) or shared (two people)** — It has no button background and does not toggle (previously it always showed shared and did nothing when pressed).

### Added
- **Inactivity timeout** — When 5 to 300 minutes is set in "Settings" on the administration page, a signed-on session with no exchange with the IBM i for that time is ended by the same procedure as immediate. Sessions on the sign-on screen and sessions running a command (keyboard locked) are excluded.
- **"Device name" column in the list** — Shows the display device assigned by the IBM i (for example QPADEV0003).
- **"Copy link" next to "Open" in the list**, and **a choice of how to open the screen (new tab / new window)**.
- **Elapsed seconds are shown while a session is starting**.
- **Help** — "Help" at the top right of the administration page and ℹ️ on the 5250 screen open the Open 5250 guide. A chapter on the ILE API (command syntax, RPG procedures, key names, samples) was added to the guide.
- **URL hotspots** (same as ACS) — URLs shown on the screen (http / https / www / mailto / ftp / file / gopher) are underlined and open in a new window when clicked. URLs in input fields are excluded. `file://` (for example `FILE://MYSYS/IMG/658.JPG`) is read from the IFS and returned by Open 5250, only when it is shown on the screen. Because the share name is treated as a directory name directly under the IFS root, only shares whose share name and directory name are the same can be opened (Open 5250 guide chapter 2).
- **Opening files with PC commands (STRPCCMD)** — Files that an IBM i program asks the PC to open with STRPCCMD (PDF, text, images such as `START \\MYSYS\TMP\…\x.PDF`) are opened in a new window of the 5250 screen's browser. The command itself is not run (starting Excel and the like is not available). Previously all STRPCCMD were ignored.
- **Auto-refresh indicator on the administration page** — "Refresh" and a round icon that cycles every 5 seconds are shown next to the "Sessions" heading. Refreshing stops and the icon dims while an input field or selection is being operated.

### Fixed
- **Pressing ℹ️ on the 5250 screen did not show the help**.
- **"mcp" appeared in the 5250 screen tab name** — It now shows the device name, target and port.
- **Selection fields (radio buttons, check boxes, push buttons) are sent as described in the IBM manual** — Only changed selection fields, one byte per choice for check boxes, in position order. Push button clicks are also sent with which button was clicked. The display of check boxes in windows (□/☒), red blinking (toggled with the light bulb icon), and resending of input fields outside a window were also fixed. The keyboard input target, mouse and wheel settings on the toolbar were moved to the second row.
- **Choosing a menu bar or pull-down choice with a click or space was not passed to the IBM i** — The Enter key and the chosen choice are now sent when it is chosen (auto-enter selection fields).
- **Double-click did not send the Enter key** — A double-click with no assignment on the screen side becomes the Enter key. A second click or double-click at the position where the cursor was moved sometimes did not work; this was also fixed.
- **"mcp" appeared in the 5250 screen address and tab title** — The session ID is no longer added to the address (also for windows opened from image hotspots). The title also switches immediately when the language is switched.
- **After closing a screen overlaid on another (such as help), the input fields and push buttons of the original screen could not be used** — After the screen was restored (RESTORE SCREEN), the field list was lost and push buttons, choices and scroll bars became plain input fields.
- **Layout of the administration page** — Split into "Active sessions" (list and settings) and "Start a new session" (quick connect and presets), with the preset list and AUTOTYP script list in the preset frame. AUTOTYP scripts can be edited and deleted from the list.
- **With 5026 Katakana (old 290), lowercase letters sent by the host were displayed as blanks** — Display now uses the current 290 table, which has lowercase letters (same as other IBM emulators). Input is old 290 as before (lowercase becomes uppercase).
- **Half-width Katakana could not be entered with 5026** — Deciding whether an input character is single-byte or double-byte now uses the code page table.
- **The ATTN key disconnected the session (CPF5140)** — The response to QUERY STATION STATE now follows the 5494 specification.

## 2026-11-09 (v0.1.16-beta)

### Fixed
- **"Started on port n" remained on the administration page after the session ended** — It is now cleared when the session disappears from the list or when an end operation is done.
- **Nothing was shown on the administration page when communication failed** — An error is now shown when it cannot connect or there is no valid response. It is also shown during auto-refresh of the list and cleared when communication returns.
- **In a dedicated session, if the PC in use crashed or the line stayed disconnected, other tabs could not use it** — The server asks the tab in use every 15 seconds and releases it after about 1 minute without a response (reloads and short line interruptions do not release it).
- **Ending a session with "wait" (*CNTRLD) kept waiting for the full wait time even after the connection to the IBM i was lost** — It now ends when the connection is lost.

### Added
- **"Quick connect" on the administration page** — Under the "Presets" row, choose a code page and screen size and press "Connect" to start a new session without creating a preset and open the 5250 screen in another browser tab. The defaults follow IBM i Access Client Solutions (930 = 5026 Japanese Katakana, 24x80). Shared/dedicated is also chosen in this row, and the default is dedicated. The target is that partition (127.0.0.1:23), as with presets.
- **CL commands `STRN5250` / `ENDN5250` (library NODE5250)** — `STRN5250` starts the administration page in batch job N5250ADM (default job queue QSYS/QSYSNOMAX). `RESTART(*YES)` ends all 5250 sessions and the administration page and then starts again. `ENDN5250` ends all 5250 sessions and the administration page. The values and defaults of `OPTION(*CNTRLD|*IMMED)` and `DELAY(1-99999|*NOLIMIT)` follow ENDSBS. Only users with user class *SECOFR can run them. Each parameter is described in the F1 help.
- **Help for the 8 ILE API commands (I5250STR to I5250ATP)** — Press F1 at the prompt (F4) to show descriptions of the command and each parameter.

### Changed
- **When a dedicated session is opened in a second tab, that tab is closed after a warning** — Previously it remained as a blank screen. Because of browser restrictions, only tabs opened with "Open" or "Connect" on the administration page (and their duplicates) can be closed. Tabs opened by entering the URL in the address bar and the like remain blank as before.
- **Tabs duplicated with the browser's "Duplicate tab" are treated as separate tabs** — Previously a duplicated tab could also use a dedicated session.
- **"共有" was changed to "共用"** — To match the HMC 5250 console wording (共用 / 専用, shared / dedicated), the administration page, documents and command displays use "共用". The values (`*SHARED` / `shared`) are unchanged.
- **Added the manual "Open 5250 guide"** (`docs/open5250-guide.html`) — Starting sessions (presets, quick connect), operation in the browser, multiple sessions, the behavior of shared and dedicated, starting and ending the administration page (STRN5250 / ENDN5250), and the list of ILE API commands. It is a separate file from the IBM 5250 MCP manual.
