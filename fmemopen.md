## 교재 5.14 fmemopen example 코드에 대한 설명


### 교재의 예제코드
```
#include "apue.h"
#define BSZ 48

int
main()
{
        FILE *fp;
        char buf[BSZ];

        memset(buf, 'a', BSZ-2);
        buf[BSZ-2] = '\0';
        buf[BSZ-1] = 'X';
        if ((fp = fmemopen(buf, BSZ, "w+")) == NULL)
                err_sys("fmemopen failed");
        printf("initial buffer contents: %s\n", buf);
        fprintf(fp, "hello, world");
        printf("before flush: %s\n", buf);
        fflush(fp);
        printf("after fflush: %s\n", buf);
        printf("len of string in buf = %ld\n", (long)strlen(buf));

        memset(buf, 'b', BSZ-2);
        buf[BSZ-2] = '\0';
        buf[BSZ-1] = 'X';
        fprintf(fp, "hello, world");
        fseek(fp, 0, SEEK_SET);
        printf("after  fseek: %s\n", buf);
        printf("len of string in buf = %ld\n", (long)strlen(buf));

        memset(buf, 'c', BSZ-2);
        buf[BSZ-2] = '\0';
        buf[BSZ-1] = 'X';
        fprintf(fp, "hello, world");
        fclose(fp);
        printf("after fclose: %s\n", buf);
        printf("len of string in buf = %ld\n", (long)strlen(buf));

        return(0);
}
```

### 설명
line 13
```
| address | 0 | 1 | 2 | 3 | ... | 43 | 44 | 45 | 46 | 47 |
|  value  | a | a | a | a | ... | a  | a  | a  | \0 | 'X'|
```

line 14 (w+ mode truncate value to 0, fp goes to 0)
```
           fp
| address | 0 | 1 | 2 | 3 | ... | 43 | 44 | 45 | 46 | 47 |
|  value  | a | a | a | a | ... | 0  | 0  | 0  | 0  | 0  |
```

line 19 (after flush, note that fp is 12)
```
                                                           fp
| address | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | ... | 11 | 12 | 13 | ... | 47 |
|  value  | h | e | l | l | o | , |   | w | o | ... | d  | \0 | 0  | ... | 0  |
```
line 25 (fp is still 12)
```
                                  fp
| address | 0 | 1 | 2 | 3 | ... | 12 | 13 | 14 | 15 | ... | 46 | 47 |
|  value  | b | b | b | b | ... | b  | b  | b  | b  | ... | \0 | 'X'|
```
line 27 ("hello, world" is attached at fp which means address 12, then seek makes fp opsition 0)
```
            fp
| address | 0 | 1 | 2 | 3 | ... | 12 | 13 | 14 | 15 | ... | 22 | 23 | 24 |...| 46 | 47 |
|  value  | b | b | b | b | ... | h  | e  | l  | l  | ... | d  | \0 | b  |...| b  | 'X'|
```
line 33
```
            fp
| address | 0 | 1 | 2 | 3 | ... | 44 | 45 | 46 | 47 |
|  value  | c | c | c | c | ... | c  | c  | \0 | 'X'|
```
line 35
```
            
| address | 0 | 1 | 2 | 3 | ... | 11 | 12 | ... | 45 | 46 | 47 |
|  value  | h | e | l | l | ... | d  | c  | ... | c  | \0 | 'X'|
```

