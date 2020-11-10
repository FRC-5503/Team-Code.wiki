(Assuming Git is installed on your computer)

## To Fork a Repository:

1. Open your web browser and navigate to https://github.com/FRC-5503/Team-Code

2. In the top left corner of the screen, you should see a "Fork" button. **Click it.**

3. This will create a copy of the repository on your account.

4. Choose which account to fork it to.

## To Initialize the Remote Repository:

1. Open Git Bash. A command line should appear.

2. Type `cd /c/ `

3. Type `mkdir Github`

4. Type `cd /c/Github`

5. Type `mkdir 2020-Team-Code`

6. Type cd /c/Github/2020-Team-Code

7. Type `git clone "https://github.com/FRC-5503/Team-Code.git"` WITH QUOTES!

8. Type `git remote add Team-Code "https://github.com/FRC-5503/Team-Code.git"` WITH QUOTES!

9. Make sure it worked by typing `git remote -v`