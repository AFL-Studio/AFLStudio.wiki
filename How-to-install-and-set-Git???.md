## Git Terminal 명령어

### chapter 1 - configuration
* git --version : 현재 환경에서 git 설치 여부 확인 (Win32 subsystem: cmd.exe)
* git config --list : git 환경설정
* git config --global user.name "name"
* git config --global user.email "lejcj@nate.com"
* git config --global core.autocrlf [win:true | mac:input] : win /r/n | mac /n (carriage-return & line feed issue)

### chapter 2 - the fabric of git
* working directory --(staging)--> staging area --(commit)--> .git directory ==(push)==> .git server
* untracked --(staging)--> tracked[unmodified|modified]
* echo hello world! > a.txt : to create a new file with 'hello world!' as a.txt

### chapter 3
* git status : 상태보기, new? modified? deleted 등
* git add : staging 하기 (untracked to tracked)  ex) git add .
* git rm --cached * : unstaging 하기
* git commit : commit 하기                    ex git commit -m "메시지"