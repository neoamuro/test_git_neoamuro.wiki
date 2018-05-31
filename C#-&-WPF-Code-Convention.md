# Code Convention

## 1. 프로젝트 구성방법  

예) 솔루션 > 폴더 > 프로젝트  

\- 모듈 분해 레이어  
: 어느 수준으로 프로젝트를 나눌지에 대한 고민  

\- 프로젝트명  
: 작명 문제  

## 2. Name casing

\- Pascal case  
: 첫 문자를 대문자로 시작한다. 복합어일 경우 단어 단위로 첫 글자를 대문자, 나머지를 소문자로 표시한다.  

\- 적용 대상  
Type: class, Struct, enum, interface  
public, method, event, delegate, property

예시)
``` c#
public class ClientActivity // class
{
}
 
 
public enum AlarmPriority // enum
{
    Normal, // enum field
    Middle,
    Critical,
}
 
 
public struct ThreadHolder // sturct
{
    public bool IsHolding { get; set; }
}
 
public class Convention
{
    public const string Name = "C# Coding Convention"; // const field
    
    public static int RuleSize = 100; // static field
    
    private void GetClientGuid() // method 
    {
    } 
 
    public string UserName { get; set; } // property 
 
    public event EventHandler OnClosed; // event 
 
    public delegate void Send(Message message); // delegate
}
```
<br><br><br>
\- Camel case  
: 첫 문자를 소문자로 시작한다. 복합어일 경우 단어 단위로 첫 글자를 대문자, 나머지를 소문자로 표시한다.  

\- 적용 대상 
member field, local variable, parameter




지역변수 언더바 및 private 붙이기
_myvalue
Dependency Property private 필드 하단 배치
nameof 필수 사용 여부
x:name 및 x:key 규칙
xaml 주석
cs 주석
region 묶음 방식
컨트롤 작성시 attribute 우선 순위
한줄짜리 if문 리턴일 경우
Linq foreach 사용여부
Command 이름
Command Delegate
Class 는 멤버와 행위를 포함하는 명사를 사용한다
method 는 동사형을 사용한다.
member field, property 는 명사를 사용한다.
Event handler
제거할 필요가 없는 Event handler 는 초기화 지점에서 람다로 선언할 수도 있다.
collection 형식의 변수와 Field 이름은 복수형 접미를 사용한다.
Enum 이름은 복수형 접미를 사용한다.
Custom EventArgs 
- "On" 접두를 제외한 Event 이름에 EventArgs 접미를 붙인다.
엔터 띄어쓰기

참조:
https://m.blog.naver.com/vactorman/221190520002

