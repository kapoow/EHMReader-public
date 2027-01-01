# EHM Reader

A companion app for **Eastside Hockey Manager 1.5 beta**. It runs beside the game and shows the
players, staff, clubs and competitions of the save you have loaded: filter and compare players and
staff, keep a shortlist, see your roster, practice and your bench boss's tactics at a glance, and
export any list to Excel.

![Players tab](screenshots/players.png)

## Download

Get `EhmReader.exe` from the [latest release](../../releases/latest). It is one file with everything
included: nothing to install (Windows 10 or 11, 64-bit).

**Windows may say "Windows protected your PC"** the first time, because the file is not signed.
Click **More info → Run anyway**. Some antivirus programs are wary of tools that read another
program's memory.

## How to use it

1. Start Eastside Hockey Manager and load your save.
2. In EHM Reader choose **File → Load Game** (Ctrl+L).
3. Use **Filter…** or **All** on a tab to fill the list, then double-click a row for details.

Values refresh when you switch back to the reader (F5 refreshes by hand). After loading another
save in the game, choose **Load Game** again.

![Player details](screenshots/player-details.png)

## What's in it

- **Players**: detailed filters, the trade block, the NHL waiver list, draft rights and the upcoming
  NHL Entry Draft pool, and saved filters. Player details show attributes, positions, personality,
  contracts and draft history.
- **Shortlist**: players you pick, saved between sessions. It can open and save the game's own
  shortlist files, so you can load it on the game's Scouting → Shortlist screen.
- **Player and staff comparison**: two players, or two staff members, side by side with the
  differences highlighted.
- **Staff, Clubs, Nations and Competitions**: lists, filters and details windows. A coach's details
  show what he would do as bench boss with your squad.
- **My club → Roster**: your contracted players and unsigned prospects, with one-click buttons for each
  position, for players on your farm team or on loan, and for the unsigned.
- **My club → Staff**: your club's staff as on the game's Personnel screen, with salaries, contract ends and how
  many coach, scout and physio places are filled.
- **My club → Practice**: your coaches, your practice schedules, and how each player's training is
  going this week.
- **My club → Tactics**: who runs the bench when the head coach coaches your games, what he sets
  every game, and the tactic he picks against each opponent and in your next game.
- **Export to CSV** (Ctrl+E) for any list, and **Columns…** to choose and order columns on every tab.
- Club crests, nation flags and player portraits from your game folders and Workshop subscriptions.

![My club: practice and training](screenshots/my-club-practice.png)

## Is it safe for my save?

EHM Reader only reads the game. It never changes anything unless you turn on **Edit → Edit mode**,
which is off every time the app starts.

Edit mode lets you click a player's attribute, personality value, role, position rating, current or
potential ability in his details window and type a new value. The change goes straight into the
running game and stays in your save when you save in EHM. **Keep a backup of your save before
editing.** Every edit is logged and the last one can be undone (Edit → Undo).

Editing more than players, such as the salary cap and other league rules, is planned for a later
version.

## Game version

It works with the EHM 1.5 beta build it was made for. After a game update it tells you it does not
recognise the game until a new version of EHM Reader is released.

## Questions and problems

Open an [issue](../../issues) with what you did, what you expected and, if you can, a screenshot.

Settings, column layouts, the shortlist and the edit log are stored in `%APPDATA%\EhmReader`.
Delete that folder to start fresh.

## Thanks

- **Garfild**, for EHMAssistant, the tool that inspired this one.
- **xECK29x**, for sharing code and notes.
- **archibalduk**, for the EHM Editor, which helped me more than once during development.

## Legal

EHM Reader is a free fan-made tool. It is not affiliated with or endorsed by Sports Interactive,
SEGA or the makers of Eastside Hockey Manager. It is provided as is, without warranty: use it at your
own risk. You may use and share the downloaded program freely; the source code will be published later.

Third-party components and their licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
(also shown in Help → About).
