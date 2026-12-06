# DEBUG LOG

## Mari

### Station 1 — Terminal and Git

#### Bug 1: Running a Git command outside the repository

- **What happened:** I moved one directory up with `cd ..` and then ran `git status`. The command did not work because I was no longer inside the Git repository.
- **My guess:** I thought Git would find the repository automatically from the parent directory.
- **How I checked:** I checked the current directory with `pwd` and listed its contents with `ls`.
- **The fix and did it work?:** I returned to the repository folder with `cd bughunt` and ran `git status` again. It worked once I was inside the repository.

**Important sequence note:** After completing this task, return to the `bughunt` directory before doing the remaining Station 1 tasks. The following commands assume that you are working from the repository root.

#### Bug 2: Typo in the file name

- **What happened:** The command tried to display `tolmaa.txt`, but the file was named `tolma.txt`.
- **My guess:** I suspected that the file name in the command had an extra letter.
- **How I checked:** I listed the files and checked the exact spelling.
- **The fix and did it work?:** I used `cat tolma.txt`. The file opened correctly.

#### Bug 3: File was not staged before committing

- **What happened:** I created `lavash.txt` and tried to commit it without staging the file first.
- **My guess:** I thought creating the file was enough for Git to include it in a commit.
- **How I checked:** I ran `git status` and saw that `lavash.txt` was untracked.
- **The fix and did it work?:** I ran `git add lavash.txt`, then `git commit -m "Add lavash recipe"`. The file was included in the commit.

#### Bug 4: Incorrect branch name

- **What happened:** The command `git switch desert` did not work because the intended branch name was `dessert`.
- **My guess:** I suspected that I had typed the branch name incorrectly or that the branch did not exist.
- **How I checked:** I listed the branches with `git branch`.
- **The fix and did it work?:** If the branch already exists, I use `git switch dessert`. If it does not exist, I create and switch to it with `git switch -c dessert`.

### Station 2 — Python Bugs

#### Bug 5: Misspelled variable name

- **What happened:** The code tried to print `totl`, but the variable was named `total`.
- **My guess:** I suspected a spelling mistake in the variable name.
- **How I checked:** I compared the variable assignment with the name used in the `print` statement.
- **The fix and did it work?:** I changed `totl` to `total`. The corrected average calculation is `print(total / len(grades))`, and the result is `15.0`.

#### Bug 6: Multiplying a string instead of a number

- **What happened:** The expression `"500" * 3` repeated the text instead of calculating a numeric result.
- **My guess:** I suspected that `500` had been stored as a string.
- **How I checked:** I checked the quotation marks around the value and identified its type as a string.
- **The fix and did it work?:** I converted the value to an integer before multiplying: `int("500") * 3`. The result is `1500`.

#### Bug 7: Incorrect input file name

- **What happened:** The program tried to open `recipe.txt`, but the available file was named `recipes.txt`.
- **My guess:** I suspected that the program was using the wrong file name.
- **How I checked:** I checked the actual file name in the folder and compared it with the name in the code.
- **The fix and did it work?:** I changed the code to use `recipes.txt`. The program could then find the file.

#### Bug 8: List index out of range

- **What happened:** The code tried to access `days[3]`, but the list did not contain an item at index 3.
- **My guess:** I suspected that the code was using the wrong index.
- **How I checked:** I checked the list positions. Python indexes start at 0, so the third item is at index 2.
- **The fix and did it work?:** I used `days[2]` to access `"Wed"`. It worked.

## Treasure Map — Answers

1. **What is the program designed to do?** It reads ingredient amounts from a recipe file, scales the amounts for a different number of people, saves the new recipe to an output file, and prints the output file name.
2. **Which file does the program read?** `tolma.txt`.
3. **Which file does the program create?** `tolma_for_6.txt`.
4. **How many people is the original recipe for?** 4 people.
5. **What should be changed to make the recipe for 10 people?** Set `PEOPLE = 10`. The scaling factor becomes `10 / 4 = 2.5`. The output file name should also be changed to something clear, such as `tolma_for_10.txt`.
6. **What happens if `tolma.txt` is missing?** Python raises a `FileNotFoundError` when the program tries to open the file. The program stops and does not create the output file.

## My Own Coursework Problem — Opening the Downloaded File Outside the Project Folder

- **What happened:** I downloaded `DEBUG_LOG.md` and opened it directly in VS Code. At first, I had opened the file on its own rather than opening the project folder, so the file was not shown inside the project in the Explorer panel.
- **My guess:** I thought that opening the file in VS Code automatically placed it inside my project folder.
- **How I checked:** I checked the file location and the folder shown in the VS Code Explorer. The file was in Downloads, while the project folder was a different location.
- **The fix and did it work?:** I saved or copied `DEBUG_LOG.md` into the intended project folder, then opened that folder in VS Code. The file appeared inside the project. This fixed the file-location problem; it did not by itself upload the file to GitHub.
