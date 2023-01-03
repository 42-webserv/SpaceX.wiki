# 클래스 Class

* 클래스 이름의 첫번째는 대문자
> The first letter of the class name is a capital letter (uppercase)
```
typedef Class SomeClass {
   ...
   ...
} some_class_t;
```


# 함수 Functions


* 리턴타입 \n 함수명(전달인자)
> format {return type} (newline) function_name(arguemtns) {}
```
int
main(void){
/* main_content */
}
```



* static 함수들은 이름없는 namespace로 관리
> The static function uses an unnamed namespace

```
namespace {
 void 
 get_next_CRLF(char * str){
  ...
 }
}

```


# 변수 Variables
* 변수는 기본적으로 snake_case 사용
> The variable uses a snake_case.

* 약어는 대문자로 표기
> Abbreviations are capitalized.

`ex) get_next_CRLF (O) get_next_crlf (X)`


* 멤버변수는 끝에 _ 표기
> Use _ at the end of the member variable
ex)

```
class Parser {
private:
int number_;
}
```

