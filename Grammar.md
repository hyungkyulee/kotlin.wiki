Machine learning is a method of data analysis that automates analytical model building. It is a branch of artificial intelligence based on the idea that systems can learn from data, identify patterns and make decisions with minimal human intervention.

https://facebook.github.io/react-native/ 

***

# Kotlin

## Introduction
### 1. What is Kotlin
1) Basic
 - JetBin에서 개발하였고, Android공식언어로 채택되어 사용성이 확대되고 있다. 
 - 정적언어
 - 다양한 플랫폼에서 사용가능(JVM, JS, Native등)
   * Kotlin/Native에서의 타깃 (iOS, MacOS, Android, Windows, Linux, WebAssembly등)


2) Benefits
 - 자료형 오류를 미리 잡을 수 있는 정적언어
 - NPE를 피하기 쉽게 Null 선언을 위해서는 변수에 ?를 지정해 줘야한다. NPE에서 자유롭다
 - 간결.효율
 - 함수형/객채형 프로그래밍이 모두 가능
 - ; 생략가능

3) 
 - 자바 : 한번 작성한 코드를 멀티플랫폼에서 동작시키자를 모토로 시작 (JVM을 통해 가능) by James Gosling, 및 Sun -> Oracle인수이후 유료전환 (open JDK + Oracle JDK), Open JDK를 잘 패키징한 Julu를 활용하자. Oracle JDK는 몇가지 상용화기능 및 빠른 보안패치가 가능하다.
 - 

## Grammar
### 1. What is Kotlin
1) 변수 선언
 - val(불변), var(가변) 
 - Formula : [declaration keyword] [variable name]: [Data Type] = [value] (e.g. val username: String = "Albert"
 - Example and Exception
   . 자료형은 생략할 수 있다. (컴파일러가 유추함)
   . 자료형만 있고 값이 없는 경우는 사용전/생성자시점에 변수를 초기화해야함
   . 자료형과 값이 모두 생략되면 사용불가 
   . 변수명에 숫자가 먼저 못옴
   . 예약어 사용하면 안됨
   . 카멜표기법 사용권장 (변수/함수명은 첫 단어를 소문자로 시작하여 조합, 클라스/인터페이스명은 각 단어를 대문자로 시작하여 조합)

2) 자료형
  - 코틀린에서는 참조형만 사용 (컴파일러 내부에서는 기본형으로 변경된다.)
    * 기본형은 스택에 바로 들어가고, 참조형은 heap에 저장되고 스택에 해당값에 대한 주소를 저장한다.
    * 자바가 기본형/참조형을 혼합해 사용함으로서 발생할 수 있는 잠재이슈를 제거하였다. 
  - 정수자료형 : Byte(8it), Short(16), Int(32), Long(64)이며, 부호없는 자료형은 U를 붙인다. 범위는 Byte는 -2^7 ~ (+2^7 -1) = -128 ~ +127, UByte가 0 ~ 2^8 = 0 ~ 255
  - 자료형 생략시 기본 Int 또는 Long(Int범위를 넘어설경우)로 컴파일함
  - 16진법(0x)및 2진법(0b)를 접두어로 붙여 사용할 수 있다.
  - 실수자료형 : Double(64bit), Float(32)로 첫 bit는 부호(+=0 or -=1), 8 bit는 지수, 나머지는 가수를 표현 
    * 부동소숫점중에 2진법변환시 무한반복되는 경우는 메모리 공간상의 제약으로 인하여 약간의 오차가 존재한다. (e.g. double = 0.1)
  - 자료형의 범위를 출력해 볼수 있다. (e.g. println("Long min: " + Long.MIN_VALUE + "Max: " + Long.MAX_VALUE)




### 2. Why Kotlin
1) concise, Safe, IoT with java and other JVM based languages, Tool friendly

### 3. Who is using Kotlin
1) Google, Amazon, Netflix, Pinterest, Uber, Foursquare Trello, Pinterest, Capital One, Coursera, Basecamp, JetBrains


   ```
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
2) Install adb and Starting adb
   ```
   brew cask install android-platform-tools
   adb devices
   ```

### 2. To install minimum SDK
1) Do the basic steps
   ```