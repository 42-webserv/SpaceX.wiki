기본적으로 스네이크 케이스
SnakeCase


약어는 대문자로 표기
acronym = Uppercase

ex)` get_next_CRLF` (O) `get_next_crlf` (X)

클래스 이름의 첫번째는 대문자

멤버변수의 끝에 _ 표기
ex)

```
class Parser {
private:
int number_;
}
```

리턴타입 \n 함수명(전달인자)
```
int
main(void){}
```

static 함수들은 이름없는 namespace로 관리
```
namespace {
 void 
 get_next_CRLF(char * str){
  ...
 }
}

```



