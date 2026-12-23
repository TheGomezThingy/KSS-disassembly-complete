# Kirby Super Star Disassembly
This is a work in progress disassembly of the US version of Kirby Super Star. The purpose of this disassembly is to gain a general understanding of how the game operates for research purposes, as well as to make it easier to make modifications to the game. There will also be focus on code readability and recreating many of the scripting utilities that HAL used while developing KSS.

# How to Assemble
Since this is currently a work in progress disassembly, you will need an original US Kirby Super Star ROM to fill in the blanks until the assembly is in a complete state.
1. Clone the repository (click the big green button at the top)
2. Compile [asar 2.0](https://github.com/RPGHacker/asar/tree/asar_2_beta) and place it in the project folder.
3. Place an original US ROM of Kirby Super Star in the folder and name it "Kirby Super Star (USA).sfc".
4. Run make_test_file.bat.
5. You should now have "out.sfc" which is the assembled file. The batch file will notify if the assembled ROM matches.

# Status
The build includes 12 bank source files. Together they cover 14 of the 128 bank slots.
- Banks 00-07, 15, and BE-BF have full bank coverage in the source and re-assemble to matching bytes. They still need more descriptive labels in many areas.
- Label pass started for Milestone 2. Bank 07's two open data notes are resolved: $079238 is a 142-entry object placement table (5 bytes per entry), and $07BE3D is 6000 bytes of palette data (375 blocks of 16 bytes). File-select helper and cursor data labels were added.
- Bank 15 has descriptive corkboard labels for cursor pulse, cursor input, cursor position/pose, and panel graphics dispatch.
- Banks 02-06 have first descriptive labels for ability state dispatch, the ActionScript offset-spawn helper, helper initialization, average-position calculation, and draw callbacks. Most labels in these banks are still automatic.
- The SPC engine now has labels for its main loops, voice processing, sequence command table and handlers, DSP writes, and upload protocol. Notes/spc.txt records the upload header and engine layout.
- Bank 16 is only partly covered. The current file ends at $CB94D9, and the boundary between banks 16 and 17 still needs work.
- Banks 88-89 contain the SPC engine and some music data, but gaps remain.
- The other banks have not been disassembled yet.

# Contribution
Anyone can contribute to this project. Most of this disassembly is being done through [DiztinGUIsh](https://github.com/DizTools/DiztinGUIsh) and Mesen's CDL, though any other disassembly tools are permitted.

There are no plans to use LLMs or generative AI to assist in the process of this disassembly in any form.

# License
This project is licensed under the MIT License. See [LICENSE](LICENSE).
