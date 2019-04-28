# 시스템 프로그래밍 나만의 쉘 만들기
Linux의 여러가지 기능들을 C언어를 통해 구현한
나만의 쉘 입니다.
***

## 1. 개요
쉘을 만들기 전 먼저 생각한 것은 어떤 기능들을 구현할 지 였다.
기본적으로 가장 많이 쓰는 기능들을 먼저 구현하고
추가적으로 파이프나 리다이렉션등의 고급 기능들도 구현하기로 하였다.
구현된 모든 리눅스 기능들은 하나의 파일 내에 하나의 함수로 독립적으로 작성되었다.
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

### 6. [set_option](https://github.com/HwangYeChan/system-programming/blob/master/setopt.c)
공백이 등장한 위치를 통해 해당 option이 몇 번째 option인지 판단하여 option문자열에 저장한다. 예를 들어 두 번째 공백과 세 번째 공백 사이에 있는 option은 두 번째 option일 것이다.

### 7. [command_pwd](https://github.com/HwangYeChan/system-programming/blob/master/pwd.c)
command_로 시작하는 함수들은 모두 그 뒤에 붙어있는 리눅스 명령어를 수행하는 함수들이다. 따라서 이 함수는 리눅스에서의 pwd함수를 수행하는 함수가 된다. C언어 내의 getcwd함수를 통해 간단히 구현히 가능하다.

### 8. [command_cd](https://github.com/HwangYeChan/system-programming/blob/master/cd.c)
C언어 내의 chdir함수를 통해 구현했다. 
* option의 개수가 0개 : 즉 사용자가 입력한 명령어가 "cd"라면 상위 폴더로 이동한다. 
* option의 개수가 1개 : 첫 번째 option에 해당하는 하위폴더로 이동한다. 이 때 첫 번째 option이 존재하지 않는다면 "No such file or directory"를 출력하고 디렉토리가 아닌 파일이라면 "Not a directory"를 출력한다.
* option의 개수가 2개 이상 : cd가 수행하기에 너무 많은 option이 들어왔으므로 "too many arguments"를 출력하고 현재 디렉토리의 위치는 변경하지 않는다.

### 9. [command_ls](https://github.com/HwangYeChan/system-programming/blob/master/ls.c)
ls명령어를 구현한 함수이다. opendir함수를 통해 현재 쉘이 실행되고 있는 위치에 접근한 뒤 readdir함수를 통해 폴더 내의 모든 파일/디렉토리의 이름을 출력한다. 이때 숨김파일은 표시해서는 안되므로 파일명이 '.'으로 시작할 때는 출력하지 않는다. 폴더가 비어있을수도 있으므로 하나라도 파일이나 폴더의 이름을 출력한 경우에는 줄바꿈을 해주고 그렇지 않다면 특별한 동작 없이 다음 명령어로 넘어간다.

### 10. [command_mkdir](https://github.com/HwangYeChan/system-programming/blob/master/mkdir.c)
mkdir는 입력한 option에 해당하는 문자열을 폴더명으로 하는 폴더를 만드는 명령어이므로 option의 개수가 0개라면 "missing operand"를 출력하고 함수를 종료한다. 그렇지 않다면 각각의 각각의 option에 해당하는 폴더명을 가지는 폴더를 만들기 위해 먼저 현재 경로위치를 알아낸 다음 "/" + "option"을 통해 절대경로를 저장한다. 이후 mkdir함수의 인자로 해당 절대경로를 지정하여 폴더를 생성한다.

### 11. [command_rmdir](https://github.com/HwangYeChan/system-programming/blob/master/rmdir.c)
현재 폴더에서 option으로 들어온 모든 문자열을 이름으로 갖는 폴더를 삭제하는 함수이다. 위의 mkdir와 구현방식은 비슷하고 mkdir함수 대신 rmdir함수를 사용한다. 이때 여러 종류의 에러를 처리했는데 폴더가 아닌경우 "Not a directory"를, 폴더에 파일이나 디렉토리가 존재할 경우 "Directory not empty"를, 해당하는 폴더명이 현재 폴더에 존재하지 않을 경우 "No such file or directory"를 출력한다.

### 12. [command_cp](https://github.com/HwangYeChan/system-programming/blob/master/cp.c)
리눅스에서 복사를 수행하는 cp함수를 구현한 함수이다. 마지막 옵션을 제외한 모든 옵션에 해당하는 파일이나 디렉토리들을 마지막 옵션에 해당하는 디렉토리로 복사해준다. 권한 수정을 위해 umask 함수를 사용하였으며 read함수의 리턴값이 0이 아닌경우 계속하여 복사대상에 복사하는 방식으로 구현했다.

### 13. [command_mv](https://github.com/HwangYeChan/system-programming/blob/master/mv.c)
폴더나 파일을 원하는 폴더로 이동하는 함수이다. 첫 번째 option으로 들어온 파일 또는 명령어를 두 번째 option에 해당하는 폴더로 이동시킨다. option에 들어온 파일 또는 폴더의 이름이 절대주소로 입력되었는지 상대주소로 입력되었는지 구분하여 명령어를 수행한다. "~/"로 시작한다면, 먼저 "/home/os"를 시작으로 그 뒤에 option에서 ~를 떼내어 문자열을 붙인다. "/"로 시작하지 않는다면 현재 폴더내의 파일이나 디렉토리를 이동하기를 원하는 것이므로 현재 위치를 알아낸 다음 그 뒤에 입력된 option의 이름을 붙인다. option이 0개이거나 1개인 경우 각각 "missing file operand"와 "missing destination file operand after"를 출력하고 함수를 종료한다.

### 14. [command_chmod](https://github.com/HwangYeChan/system-programming/blob/master/chmod.c)
파일이나 디렉토리에 대한 사용자 권한을 수정할 수 있게 해주는 chmod명령어를 구현한 함수이다. 첫 번째 option으로 들어온 mode에 해당하는 값으로 두 번째 옵션부터 마지막 옵션으로 들어온 대상들에 대하여 원하는 mode로 파일 권한을 변경한다. cp와 마찬가지로 권한 수정을 위해 umask함수를 이용하였고 권한 변경에는 chmod함수를 사용했다. command_cp에서처럼 read와 write를 반복수행하여 문자를 출력하도록 하였다.

### 15. [command_cat](https://github.com/HwangYeChan/system-programming/blob/master/cat.c)
문자열을 이어붙혀 콘솔창에 출력해주는 cat 명령어를 구현한 함수이다. 인자로 들어오는 모든 option에 대해서 해당 파일의 내용을 출력한다. 열 수 없는 파일이라면 에러를 출력하고 다음 파일에 대한 내용을 출력한다. 

### 16. [do_pipe](https://github.com/HwangYeChan/system-programming/blob/master/pipe.c)
파이프가 option으로 들어왔을 때 pipe를 처리하는 함수이다. 지금까지 위에서 구현한 함수들은 많은 추가 옵션을 구현하지 못했으므로 pipe는 위에서 구현한 함수 대신 execvp를 통해 구현하기로 했다. 먼저 앞쪽 프로세스와 뒷쪽 프로세스를 나눠야 하기 때문에 앞쪽 프로세스로 전달할 인자들을 for1문자열 포인터에, 뒷쪽 프로세스에 전달할 인자들은 for2문자열 포인터에 저장하기로 했다. 구분 기준은 문자 '|'이고 해당 문자를 기준으로 그 문자보다 앞쪽에 있는 문자열들은 모두 차례차례 for1에, 그 뒤에 문자열들은 for2에 저장했다. execvp의 특성상 마지막 문자열을 NULL로 지정하는 코드 역시 작성했다. 이후 pipe함수를 통해 파이프를 생성하고 프로세스를 생성하는데 pid1의 pid값을 가지는 프로세스가 앞쪽 프로세스, pid값이 pid2인 프로세스가 뒷쪽 프로세스이다. 각각의 프로세스 내에서 close함수를 통해 몇가지 에러를 처리해주었고 마지막에 while문을 통해 모든 프로세스가 닫히면 함수가 종료된다.

### 17. [do_redirection](https://github.com/HwangYeChan/system-programming/blob/master/redir.c)
리다이렉션 option을 처리하기위해 만든 함수이다. 프로세스 생성 전 코드는 do_pipe와 매우 비슷하지만 여기에선 구분 문자는 '>'가 된다. 프로세스 생성 준비가 끝이나면 dest하는 파일을 열어 저장을 준비한다. 옵션은 O_WRONLY, O_CREAT와 O_TRUNC인데 이는 이미 쓰여진 내용이 있어도 모두 지우고 현재 프로세스의 수행 결과를 저장하기 위함이다. 권한은 0644로 user는 읽기와 쓰기, 그룹과 other는 읽기만 가능하다. wait(NULL)을 통해 프로세스의 수행이 끝나면 함수를 종료한다.

### 18. [main](https://github.com/HwangYeChan/system-programming/blob/master/main.c)
main함수는 입력과 함수 호출이 대부분이라 크게 설명할 부분은 없다. 단 사용자의 입력이 "\n"인 경우는 아무 명령어도 수행하지 않고 다음 명령어 입력을 대기하도록 만들었다. 리눅스 쉘 처럼 매 명령어 입력 전에 현재 사용자에 대한 정보와 디렉토리의 위치를 출력한다. 구현되어 있지 않는 명령어를 처리하기위해 마지막에 system함수를 통해 모든 리눅스 명령어를 수행할 수 있도록 하였다. exit을 입력할 시 프로그램이 종료된다.

***