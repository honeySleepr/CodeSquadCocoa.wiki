**doskey 설정 방법**   
(필요할진 모르겠지만 이거 찾느라 날린 시간이 아까워서 일단 기록)

* 영구적으로 바로가기키 만들기.. (참조: https://stackoverflow.com/questions/20530996/aliases-in-windows-command-prompt)  
1. 메모장으로 저장할 명령어들 입력 후 .cmd 파일로 바꿔서 아무데나 저장(이름 아무렇게나)
```
@echo off
doskey ls = dir   // dir 대신 ls 사용할 수 있다
doskey hclock = cd Desktop/CodeSquad/src $t java cocoa.week3.Clock.HangulClock // 디렉토리 이동 후 만들어놓은 class 파일 실행하는 명령 
```
2. regedit 들어가서 HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Command Processor 에 문자열 형식으로 AutoRun 추가하고 데이터값으로 위에서 만든 .cmd 파일 경로 입력(C:\Users\PC\Desktop\doskey.cmd)
	
(4)cmd 열어서 hclock 입력 하면 미리 만들어둔 HangulClock.class 바로 실행!

