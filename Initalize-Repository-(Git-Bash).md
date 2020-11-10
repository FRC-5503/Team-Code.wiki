How to add files to Git Repository (assuming you have Git installed on your computer)

TO FORK A REPOSITORY:
1. Open your web browser and navigate to https://github.com/FRC-5503/Team-Code

2. In the top left corner of the screen, you should see a "Fork" button. Click it.

3. This will create a copy of the repository on your account.

4. Choose which account to fork it to.

TO INITIALIZE REMOTE REPOSITORY:
1. Open Git Bash. A command line should appear.

2. Type "cd /c/" without quotes.

3. Type "mkdir Github" without quotes.

4. Type "cd /c/Github" without quotes.

5. Type "mkdir 2020-Team-Code" without quotes.

6. Type "cd /c/Github/2020-Team-Code" without quotes.

7. Type git clone "https://github.com/FRC-5503/Team-Code.git" WITH QUOTES!

8. Type git remote add Team-Code "https://github.com/FRC-5503/Team-Code.git" WITH QUOTES!

9. Make sure it worked by typing "git remote -v" without quotes.