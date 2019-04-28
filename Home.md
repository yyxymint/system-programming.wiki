# 시스템 프로그래밍 나만의 쉘 만들기
Linux의 여러가지 기능들을 C언어를 통해 구현한
나만의 쉘 입니다.
***

## 1. 개요
쉘을 만들기 전 먼저 생각한 것은 어떤 기능들을 구현할 지 였다.
기본적으로 가장 많이 쓰는 기능들을 먼저 구현하고
추가적으로 파이프나 리다이렉션등의 고급 기능들도 구현하기로 하였다.
모든 기능들은 하나의 파일 내에 하나의 함수로 독립적으로 작성되었다.
***

## 2. 구현 내용
### 1. 전역변수
쉘 구현 중 가장 많이쓰일법한 변수들은 따로 전역변수로 지정하였다.
문자열 now_order, operation, option, now_dir과 정수 number_of_option이 그 예이다.
* now_order : 쉘 사용자가 입력하는 모든 내용이 우선 저장되는 문자열이다.
* operation : 현재 쉘이 수행해야 할 구체적 명령어이다.
* option : 명령어 뒤에 따라오는 작업 대상들이 여기 저장된다.
* now_dir : 현재 내 쉘이 실행되고 있는 절대적 위치이다.
* number_of_option : 위의 option에 해당하는 대상의 개수를 나타내는 정수이다.

> 예시 : 입력으로 들어온 문자열이 mv a.jpg home/os/Desktop 일 경우, 
now_order="mv a.jpg ~/Desktop", operation="mv", option={"a.jpg","home/os/Desktop"}, number_of_option=2


### 2. reset_prev
이전에 명령어 실행에 사용한 모든 전역변수들을 다시 초기화하는 역할을 한다.
간단하게 모든 전역변수들을 반복문을 통해 최대 크기만큼 NULL값을 지정하는 방식으로 구현했다.

### 3. remove_blank_in_now_order
꼭 필요하지는 않지만 있으면 편할 것 같기에 구현한 함수이다.
사용자가 명령어와 작업 대상들을 두 개 이상의 공백으로 분리했을 때 이를 처리하는 함수이다.
먼저는 입력 맨 앞에 들어온 의미 없는 공백들과 맨 뒤에 들어온 공백들을 제거해준다.
그 후 operation과 option사이 또는 option들 사이에 존재하는 두 개 이상의 공백을 하나의 공백으로 바꿔준다.
for문을 통해 now_order의 붙어있는 문자를 보고 두 문자가 모두 공백이라면 뒤쪽 공백을 그 뒤의 문자로 채우는 방식으로 구현했다.
뒤에서 operation과 option들을 공백 하나로 구분하기로 한 나에게 꼭 필요한 함수이다.

### 4. set_operation
현재 내가 수행할 구체적인 명령어를 operation문자열에 저장하는 함수이다.
now_order에서 첫 공백이 나오기 전까지 모든 문자를 복사해 operation에 저장하는 방식으로 구현했다.

### 5. count_blank
option의 개수를 알아내기 위해 사용하는 함수이다. 앞서 remove_blank_in_now_order함수에서 공백이 원하는대로 잘 제거되었다면 operation과 첫 번째 option사이에 하나의 공백이, 그 뒤로 option들 사이에 공백이 하나씩 있을 것이므로 전체 공백수의 개수가 전체 option의 개수가 된다.

### 6. set_option
공백이 등장한 위치를 통해 해당 option이 몇 번째 option인지 판단하여 option문자열에 저장한다. 예를 들어 두 번째 공백과 세 번째 공백 사이에 있는 option은 두 번째 option일 것이다.

### 7. command_pwd
command_로 시작하는 함수들은 모두 그 뒤에 붙어있는 리눅스 명령어를 수행하는 함수들이다. 따라서 이 함수는 리눅스에서의 pwd함수를 수행하는 함수가 된다. C언어 내의 getcwd함수를 통해 간단히 구현히 가능하다.

### 8. command_cd
C언어 내의 chdir함수를 통해 구현했다. 
* option의 개수가 0개 : 즉 사용자가 입력한 명령어가 "cd"라면 상위 폴더로 이동한다. 
* option의 개수가 1개 : 첫 번째 option에 해당하는 하위폴더로 이동한다. 이 때 첫 번째 option이 존재하지 않는다면 "No such file or directory"를 출력하고 디렉토리가 아닌 파일이라면 "Not a directory"를 출력한다.
* option의 개수가 2개 이상 : cd가 수행하기에 너무 많은 option이 들어왔으므로 "too many arguments"를 출력하고 현재 디렉토리의 위치는 변경하지 않는다.