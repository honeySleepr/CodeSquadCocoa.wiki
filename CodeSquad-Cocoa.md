**코드스쿼드 코코아 학습 일지** 주절주절
***
##  Week1
* ### Day1

> Java, intelliJ, Git, Github 다 처음해보는거라 멘붕이었다.   
어디서부터 시작할지를 몰라서 여기저기 방황하느라 문제풀이는 건들지도 못하다가 
막판에 구구단만 겨우 완성했다. 험난한 여정이 될 것 같다.
 
* ### Day2

Github wiki 사용법을 이제 조금 알게 되었다. 망망대해에서 드디어 미역 한줄기라도 찾은 느낌.

틈틈이 알게된 intelliJ 단축키
Alt+4  : run window <-> editor 간 키보드커서 이동
Ctrl + d : 선택된 코드를 바로 아래에 복붙.
Ctrl + Alt + L : 코드 재정렬
Alt + Shift + 마우스 선택 : 입력 커서 다중 선택 


#### Day2 수업

void는 리턴 타입이 없다는 뜻

return : 값은 반환하거나 함수를 종료함

for 문에서 continue 만나면 i++로 바로 직행
for 문에서 일반적으로 <= 보다는 < 만 쓴다.

메소드는 한 가지 일만 하도록 간결하게 짠다.

Github repository 에서 "." 키 누르면 편집기 켤 수 있다

.java 같은 파일은 소스파일

자바는 호환성을 위해 JVM(Java Virtual Machine) 위에서 실행된다

method 생성, 호출 예시:
```java
public class Hello{
    public static void printGugudan(int n){
        System.out.println(n);	
    }		
    public static void main(String[] args){
        printGugudan(5);
    }
}
```
else if, else, switch 문은 클린 코딩을 위해서 자제하는편이 좋다

객체 지향 생활 체조 원칙..? 다른게 정리가 좀 되면 찾아보자 머리 터진다

