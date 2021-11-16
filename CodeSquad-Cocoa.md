**코드스쿼드 코코아 일지** 

 
여기는 학습 내용 보다는 회고 위주로! 학습한건 새 위키 페이지에 정리
***

##  Week1
* **Day1**

> Java, intelliJ, Git, Github 다 처음해보는거라 멘붕이었다.   
어디서부터 시작할지를 몰라서 여기저기 방황하느라 문제풀이는 건들지도 못하다가 
막판에 구구단만 겨우 완성했다. 험난한 여정이 될 것 같다.
 
*  **Day2**

Github wiki 사용법을 이제 조금 알게 되었다. 망망대해에서 드디어 미역 한줄기라도 찾은 느낌.   

* 수업 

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

> IntelliJ 사용법, Java 기본 문법(생활코딩 강의), IntelliJ와 Git 연동 방법,  
Github wiki 사용법 등을 조금씩 공부하여 익히고 있다.  
Wiki와 Readme를 잘 활용하고 싶어서 마크다운 문법도 공부를 해야겠다.   
Day1 때 밀린 미션을 조금은 해놨지만, 당장은 문제 푸는 것보다 모르는걸 배우는 거에 우선 순위를 두려고 한다. 

- [ ] (마크다운 wiki 페이지 만들기)  

*  **Day3**

@meatsby가 공유해준 링크(안겹치게 랜덤 뽑기) :https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=roboholic84&logNo=220863333925  

@Jhin이 공유해준 자신의 블로그 https://javamyhand.tistory.com/5

> 몸이 안좋아서 집중을 너무 못했다. 내일 밀린걸 마저 해봐야겠다

*  **Day4**

아래는 @Jun이 알려준 코드. 랜덤 이름 뽑기 만들 때 사용하였는데 자세히 더 공부해보자 
```java 
 public static List<String> getNames(int number) {
        Collections.shuffle(members);
        return members.subList(0, number);
    }
```
primitive: boolean, byte, short, char, int, long, float, double  
객체: 그 외 나머지 다, 클래스의 인스턴스, 배열, String  

힙, 스택 등 메모리 구조를 기반으로 call by value와 call by reference 차이를 이해하자.  
@노리가 알려준 https://jeong-pro.tistory.com/148 참고

*  **Day5**  
```
String num2 = sc.next();
num2.charAt(i)-'0';
```
문자열에서 i 자리의 문자를 반환  

##  Week2

**Day8 (수)**  


**[ 어제 한 일 ]**


* 피어세션 시간을 이용해 팀원들의 코드 리뷰  
* 호눅스 수업 수강  
* 생활코딩 자바 강의 시청    


**[ 소감 ]** 


* 라이브 코딩을 통해 어떤식으로 생각을 하면서 코드를 짜는지 알 수 있어서 좋았습니다  


**[ 오늘 할 일 ]**   


* 홀짝 게임에 기능 추가하기  
* 랭킹 시스템  
* 프로그램 종료 후 재시작 시 이어가기 옵션 추가  
* 호눅스 수업 코드 보면서 몰랐던 개념 정리하기  
* (그리고 시간 남으면.. 메모장에 흩뿌려져 있는 공부 내용 정리하기..언제 하지..?)  


**[ 미션에 대한 느낌 ]**  


* 저는 가계부는 어려워서 홀짝게임을 만들었는데, 어제 미션 제목만 보고 가계부를 다시 만들어야 되는 줄 알고 식겁했습니다..  
홀짝 게임으로도 추가 미션 진행 할 수 있게 옵션을 주셔서 감사합니다 :웃으며_눈물을_흘리는_얼굴: (편집됨)   

**Day9 (목)**

  **[ 어제 한 일 ]**

* [Git CLI](https://github.com/honeySleepr/CodeSquad/wiki#git-cli) 관련 학습한것 정리 
* 홀짝 게임 클래스 나누려다가 삽질  

**[ 소감 ]**  

알아야할게 너무 많다. 기초부터 쭉 개념을 잡고 오면 좋겠지만, 그만큼 코딩 시간이 줄어들고,  
코딩만(미션) 하자니 계속 막혀서 진전은 없는데 시간만 많이 걸리고..  
적절한 밸런스를 찾아야겠다.

**[ 오늘 할 일 ]**   

* @Dan이 슬랙에 올려줬던 [TCP School](http://tcpschool.com/java/java_datatype_variable) 에서 기본기 익히기(코딩도 많이 해봐야하니까 눈으로만 이해하지 않고 코드 따라 치면서!)
* (미션은 일단 스톱..)  


**Day10 (금)**   

[ 어제 얻은 지식(?) ]   
* 기본기가 없으니 수업을 따라가기 힘들구나
* 배운건 많아도 제대로 이해하지 않았다면 지식이 아니다!!


[ 오늘 할 일 ]   
* TCP School 코드 따라 치면서 자바 공부


[ 느낀점 ]  
* 코딩하면서 문제에 부딪히더라도, 뭐 때문에 안되는건지를 대략적으로 알아야 진행이 수월할 것 같아서 기본개념을 더 공부해야겠다.  
물론 눈으로만 보지 않고 코딩을 해보면서!


**Day11 (월)**   

[ 주말에 한 일 ]   
* 운동도 하고 듄도 보고 잘 놀았다
* 틈틈이 TCP School과 호눅스 수업 코드를 보며 공부했다.


[ 오늘 할 일 ]   
* 쉬운 미션인 한글 시계 만들기 먼저 해보기
* 여유 되면 셸 미션도 건드리기


[ 느낀점 ]  
* 저번 주에는 클래스를 나누려고 하면 분해된 장난감 마냥 코드가 실행이 안되는 문제가 많았는데,
주말 동안 Static 변수나 메소드, 인스턴스 변수 사용 방법 등에 대해 공부하고 오니 클래스를 나누거나   
여기저기서 변수를 호출하는게 조금 더 자연스러워졌다. 하지만 언제나 그렇듯 새로운 개념들 때문에 또 막힌다^^
***  


변수 선언시 final 붙이는건 상수(constant)라는 뜻 - 상수는 전부 대문자로 표기하는게 일반적

```
switch (ch) {

    case 'a':
    case 'u':
        System.out.println("소문자 모음.");
        break;   ///// 얘 지우면 ch = a 더라도 아래 "대문자 모음" 도 같이 인쇄됨
    
case 'A':
    case 'E':
        System.out.println(" 대문자 모음.");
        break;

    default:
        System.out.println("모음이 아닙니다.");
        break;
}
```
- 위처럼 여러개의 case 절을 사용할 수도 있음. 입력값에 해당되는 case가 없으면 default 실행
- break; 붙여주지 않으면 switch 문 밖으로 빠져나오지 않고 그 아래 case 도 실행

```
do{
//명령//
} while(j<10)
```
- 일단은 명령이 한번 실행 되고나서 while 문을 돌리는 형태

```
allLoop :
        for (int i = 2; i < 10; i++) {
            for (int j = 2; j < 10; j++) {
                if (i == 5) {
                    break allLoop;
                }
                System.out.println(i + " * " + j + " = " + (i * j));
            }
        }
```
- break; 는 원래 하나의 반복문만 빠져나오는데, 이렇게 label을 붙여 주고 빠져 나오고자 하는 반복문 바로 앞에 label을 달아주면 break  
를 만났을때 여러 반복문을 한번에 빠져나올 수 있다.


메소드 영역 (낮은 주소) : 클래스에 대한 정보와 클래스 변수가 저장되는 영역  
힙 영역 : new 키워드를 사용했을 때 생기는 인스턴스 변수가 저장되는 영역. 낮은 주소에서 -> 높은 주소 방향으로 할당됨   
스탭 영역 (높은 주소) :  메소드가 호출될 때 메소드의 스택 프레임이 저장되는 영역. 메소드와 관련된 지역변수와 매개변수가 저장된다. 메소드의 호출이 완료되면 소멸한다. 높은 주소 -> 낮은 주소 방향으로 할당된다.  

배열도 객체다  
타입[] 배열이름 = new 타입[배열길이]  
타입[] 배열이름 = new 타입[]{"요소1","요소2" ..}  
Arrays.toString() : 배열을 [요소1, 요소2, ...] 형태의 문자열로 만들어준다  
Arrays.copyOf(arr1, newLength) : 배열(arr1)을 복사하여 newLength 의 크기를 가진 배열에 앞에서부터 붙여넣는다  
Enhance for 문( for(String e : arr) ) 에서 배열 요소 e 는 실제 배열의 복사본이기 때문에 e의 값을 변경하여도 원본 배열값에는 영향을 주지 않는다. 그러므로 이 경우에는 일반 for문을 사용해야한다.  

클래스의 예  
클래스(class)  
- 차(Car) : 설계도  

필드(field)  
- car.modelName = "람보르기니"  
- car.modelYear = 2016  
- car.color = "주황색"  
- car.maxSpeed = 350  
  
메소드(method)  
- car.accelerate()  
- car.brake()  
  
인스턴스(instance)  
- 내 차(myCar) : 설계도에 의해 생산된 차량  
- 친구 차(friendCar) : 설계도에 의해 생산된 또 다른 차량  
  
  
즉, 자동차 인스턴스는 모두 위와 같은 필드와 메소드를 가지게 된다.  
하지만 각 인스턴스마다 가지고 있는 프로퍼티의 값은 다르다  

```
class Car {
    static int modelOutput; // 클래스 변수
    String modelName;       // 인스턴스 변수

    void method() {
        int something = 10; // 지역 변수
    }
}
```
클래스변수와 인스턴스 변수는 자동으로 초기화됨. 지역 변수(메소드에 생성)는 직접 초기화 해줘야함    

인스턴스 변수는 인스턴스 마다 값이 달라질 수 있다.  

클래스 변수는 Car.modelOutput 으로 불러오든, car1 이라는 인스턴스를 만들어 car1.modelOutput으로 불러오든 모두 같은 값을 공유한다. (다만 후자의 경우 Static 변수를 인스턴스로 참조할 필요 없다며 밑줄이 생긴다)  

