　  
   **[코드스쿼드 코코아 학습일지](https://github.com/honeySleepr/CodeSquadCocoa/wiki/CodeSquad-Cocoa)**
  
---  

###  IntelliJ 
* F2 : 오류나 수정이 필요한 부분으로 바로 이동
*  Alt+4  : run window <-> editor 간 키보드커서 이동  
* Ctrl + d : 선택된 코드를 바로 아래에 복붙.  
* Ctrl + Alt + L : 코드 재정렬  
* Alt + Shift + 마우스 선택 : 입력 커서 다중 선택   
* Shift + F6 : 같은 변수 한꺼번에 수정
* Alt + Inset (또는 소스 화면에서 우측 마우스 > Generate) : getNumber() 같은 메서드를 빠르게 만들 수 있다.  

**디버깅 기능** :  main 메소드의 시작 줄과 끝 줄 좌측에 마우스로 클릭하면  
아래와 같은 빨간 점이 생기면서 디버그 구간이 설정된다.  
> 아직 사용법을 제대로 안찾아봤다. 연습해보고 정리해보자  

![ㅇㅇㅇㅇㅇ](https://user-images.githubusercontent.com/92678400/141041629-039a84ac-8b35-4f12-8a7e-2f8105378596.PNG)
　  
***

### Git CLI 

깃 브랜칭을 연습해볼 수 있는 사이트.. 최고다bb..  https://learngitbranching.js.org/?locale=ko

* ls -al   
현재 디렉토리의 파일/폴더 확인  
* cd {경로}   
해당 경로로 이동  
* cd ..   
직전 경로로 돌아감  
* touch {파일명}   
파일 생성  

* git log    
commit log 확인 (--graph : 그림으로 tree 보여줌)  

* git reflog   
한줄로 정리된 commit log 확인  

* git status   
add(Staged) 내역 확인  
* git diff   
stage 되지 않은 변경사항과 HEAD를 비교하여 보여줌  
* git show {커밋 id}   
해당 Commit의 Log와 변경사항을 보여줌(id 입력 안하면 가장 최근 커밋과 비교)   
　  
* git add {파일/폴더명}   
폴더 또는 파일을 Stage 시킨다.  
* git add .    
현재 위치한 폴더의 Unstage 파일 전부 Stage 시킨다   
* git add -u   
Untracked File을 제외한 수정/삭제된 파일만 Stage 시킨다.  
* git restore .   
add 하지 않은 worktree 내역의 수정 내역을 되돌린다.(이전 커밋 상태로 돌아감)   
* git restore --staged .   
add 를 취소 시키지만 수정 내역을 되돌리진 않는다. (git reset 과 같은 것 같다) >> 수정 하고 add 한  파일을 커밋하기 전에 이전 상태로 되돌리려면 git restore --staged .  한 후 git restore . 을 다시 해주면 된다.  
* git reset --hard HEAD^   
이전 커밋과 수정 내역을 전부 지우고 지정 커밋으로 돌아간다. (그냥 reset만 하면 커밋을 지우고 이전 커밋으로 돌아가는건 같지만 수정 내역은 지워지지 않고 working tree 에 그대로 남아있게 된다. 그래서 또 restore를 해줘야 하므로, 그냥 --hard 를 쓰자) HEAD^대신 HEAD~2(헤드보다 2개 이전 커밋) 또는 commit id 입력 가능  
 * git revert {commit id 또는HEAD^ 등등}   
해당 커밋을 무력화 시키는 새 커밋을 만든다.   
* git rm --cached {파일명}   
실수로 add 하거나 원치않게 Track 된 파일을 Untrack 시킨다.(= Git 저장소에서만 파일을 삭제하고 디스크에는 파일을 그대로 둔다?)  
　  
> **아래는 아직 정리가 안되었지만 안적어두면 나중에 또 찾게 될 것 같다**
 * git branch -a   
모든 branch 목록 보기  
 * git branch -m {기존 Branch 이름} {새로운 Branch 이름}   
branch 이름 바꾸기  
 * git branch -d {삭제할 Branch 이름}   
branch 삭제  
 * git checkout {이동할 브랜치 이름}   
HEAD를 해당 브랜치로 이동  
 * git remote add {원격 저장소 별칭} {원격 저장소 주소}   
현재 원격 저장소의 별칭을 origin으로 만들었던 것이었다!  
 * git remote -v   
git remote url 보기  
 * git rebase {다른 브랜치명}    
현재 branch의 커밋들을 복사하여 {다른브랜치} 뒤에 재배치  
 * git merge {다른 브랜치명}   
{다른브랜치}의 커밋들을 현재 branch와 합친 새 커밋을 만든다(두 branch 에서 같은 파일, 같은 줄의 코드가 다를 경우 conflict 생겨서 둘중 하나 수정해줘야 merge 됨)  
* git branch -f main HEAD~3    
(강제로) main 브랜치를 HEAD에서 세번 뒤로 옮긴다.     
　  
 > 기타  

 **Git 파일 상태 구분**  
Untracked : Git의 관리 대상에 포함되지 않는다  
Tracked : Git의 관리 대상에 포함된다. 해당 파일에 변동사항이 생기면 Unstaged 가 된다.  
Unstaged : Git의 관리 대상인 파일 중 변동이 생겼으나 add 되지 않은 상태. git status 로 확인 가능  
Staged : 변동 사항이 add 되어 저장된 상태. Commit 준비 완료  


* 파일 이름 선택시 대소문자 구분!!
  
* 복사 : Ctrl+Shift
* 붙여넣거ㅣ : Shift + insert
  
* https://jobc.tistory.com/177 이것 때문에 진짜;;후;;  덕분에 해결했다. Github에서 먼저 README.md를 만든 상태에서, 로컬 저장소에서 새로 만든 README.md 를 push 하려고 해서 그랬던 것 같다. 즉 원격 저장소에서 이루어진 readme.md를 추가하는 커밋이 로컬 저장소의 커밋 로그에는 없기 때문이다.

* Bash 에서 (END) 뜨면서 입력 안될땐 q 누르면 됨

* git config --global core.editor "vim" :  git commit 입력하면 vim editor가 뜨도록 바꿨다(고마워요 @David)  
* 이제 git commit 만 입력하면 vim이 켜지면서 여러줄의 커밋을 작성할 수 있다. 
  * 처음 vim 창에서 insert 키를 누르면 커밋을 입력할 수 있다. 다 입력 후 ESC 를 누르고 :wq 치고 엔터하면 커밋 완성!


***

### 마크다운 문법 

정리를 한번 해볼까! 
* [체크박스](https://jihyehwang09.github.io/2019/05/06/TIL-2019-05-06/)  
https://heropy.blog/2017/09/30/markdown/  
https://theorydb.github.io/envops/2019/05/22/envops-blog-how-to-use-md/#markdown-%EB%AC%B8%EB%B2%951%EB%B0%98%EB%93%9C%EC%8B%9C-%EC%95%8C%EC%95%84%EC%95%BC-%ED%95%98%EB%8A%94  
글자 크기 수정이 원래 안되나?  