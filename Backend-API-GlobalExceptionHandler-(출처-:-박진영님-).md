## 문제발생
<img src ='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/%EC%B0%B8%EC%A1%B0%EA%B4%80%EA%B3%84.PNG'/>

- 위와 같이 tblOrder.member_no 가 tblMember.no 를 참조하는 외래키라고 한다면 주문 시, 없는 멤버번호를 넣게 된다면 **무결성 위반**으로 인해  DataIntegrityViolationException 이 발생하게 된다.
<img src='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/%EB%AC%B4%EA%B2%B0%EC%84%B1%EC%9C%84%EB%B0%981.PNG'/>

- 백엔드 API 는 프론트엔드 쪽에서 요청을 하면 ResponseEntity<JSONResult> 형태로 응답하도록 만들었지만,  Exception 이 발생하면 응답을 하지 않는다는 문제가 있었다.

- 이를 해결하기 위해서 아래와 같이 GlobalExceptionHandler 를 만들었다.
```java

@ControllerAdvice
public class GlobalExceptionHandler {

	//무결성 제약조건 예외
	   @ExceptionHandler(DataIntegrityViolationException.class)
	   public ResponseEntity<JSONResult> dataIntegrityViolationException() {
	      System.out.println("------------------------무결성 제약조건 위반------------------------");
	      JSONResult result = JSONResult.fail("무결성 제약조건 위반");
	      return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(result);
	   }
}


```
<img src='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/%EB%AC%B4%EA%B2%B0%EC%84%B1%EC%9C%84%EB%B0%98%ED%95%B4%EA%B2%B0.PNG'/>

## 출처 : 박진영님 