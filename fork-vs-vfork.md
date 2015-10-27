### fork
기존 프로세스가 새 프로세스를 생성하는 방법 중 하나. 이 함수는 생성한 새 프로세스를 자식 프로세스 child process라 부른다. 이 함수는 한번 호출 되나 두번 반환 된다. 
자식 프로세스는 부모 프로세스(fork 를 수행한 프로세스)의 복사본이다. 예를 들어 자식은 부모의 자료구역과 힙, 스텍의 복사본을 가진다. 

##### example 8.1
```
#include “apue.h"
int     globvar = 6;  /* external variable in initialized data */
char    buf[] = "a write to stdout\n";
int main(void) {
  int     var;
  pid_t   pid;
  /* automatic variable on the stack */
  var = 88;
  if (write(STDOUT_FILENO, buf, sizeof(buf)-1) != sizeof(buf)-1)
    err_sys("write error”);
  printf("before fork\n”);
  if ((pid = fork()) < 0) {
    err_sys("fork error");
  } else if (pid == 0) {
    printf("child process\n");
    globvar++;
    var++;
  } else {
    printf("parent process\n");
    sleep(2);
    /* we don’t flush stdout */
    /* child */
    /* modify variables */
    /* parent */
  }
  printf("pid = %ld, glob = %d, var = %d\n",(long)getpid(),globvar,var);
  exit(0);
}
```
##### 실행 결과 
```
$ ./8.1.out 
a write to stdout
before fork
parent process
child process
pid = 2596, glob = 7, var = 89 // child의 변수들은 바뀐다.
pid = 2595, glob = 6, var = 88 // parent의 변수들은 바뀌지 않는다.
```
fork이후에 자식이 부모보다 먼저 실행 되는지(또는 나중에 실행되는지)는 알수없고, 순서는 커널의 스케줄링 알고리즘에 따라 달라진다.


### vfork

vfork는 fork처럼 새 프로세스를 생성하나, 부모의 공간을 자식에게 복사하지 않는다는 차이가 있다. 자식은 vfork를 호출한 직후 exec를 호출 하는데, 자신만의 주소 공간을 가질 필요가 없기 때문이다. 
그리고 또한 자식이 먼저 실행됨을 보장한다. 자식이 exec나 exit를 호출하기 전까지는 부모의 실행이 유보된다. 

##### example 8.3
```
#include "apue.h"
int     globvar = 6;
int main(void)
{
    int     var;
    pid_t   pid;
    /* external variable in initialized data */
    /* automatic variable on the stack */
    var = 88;
    printf("before vfork\n");
    if ((pid = vfork()) < 0) {
      err_sys("vfork error");
    } else if (pid == 0) {
      printf("child process\n");
      globvar++;
      var++;
      _exit(0);
    } else {
      printf("parent process\n");
    }

    /* parent continues here */
    printf("pid = %ld, glob = %d, var = %d\n", (long)getpid(), globvar,var);
    exit(0);
}
```

##### 실행 결과
```
$ ./8.3.out
before vfork
child process
parent process
pid = 2626, glob = 7, var = 89
```
자식 프로세스가 변수들을 증가하니 실제로 부모의 변수들도 변경된다. 
자식이 부모의 주소 공간에서 실행됨
위의 함수에서 exit 대신 _exit 함수를 호출 하였는데. _exit는 표준 입출력 버퍼들을 전혀 방출하지 않는다고 한다. 만일 exit를 호출하면 출력 결과가 불확실 하다고 책에서 이야길 했는데, 그 결과는 아래와 같이 _exit 실행한 결과와 같다.(MACOS ver10.11)

```
$ ./8.3.out
before vfork
child process
parent process
pid = 2643, glob = 7, var = 89
```