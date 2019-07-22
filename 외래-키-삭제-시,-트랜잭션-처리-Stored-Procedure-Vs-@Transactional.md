## 문제 발생
 - **1차 카테고리**를 삭제하기 위해서는 그 하위에 종속되어 있는 **2차 카테고리**를 삭제해야 하고 2차 카테고리 번호를 외래키로 가지는 상품테이블의 내용을 바꿔야 한다는 문제점이 있었다.
<img src='https://github.com/skok1025/ShoppingMall_backend/blob/master/docs/quest/%EC%99%B8%EB%9E%98%ED%82%A4%EC%82%AD%EC%A0%9C.PNG'/>

### 해결책
 - 해결책은 크게 **DB 내장객체 Procedure**를 사용하여 연속적인 외래키 삭제 작업을 트랜잭션단위로 묶는 방법과
   서비스 메소드를 @Transactional 어노테이션을 이용하여 일반쿼리를 호출하는 dao 메소드를 트랜잭션 단위로 묶는 방법이 있었다.
 
 - Stored Procedure(SP) 가 mils 단위까지 비교하면 빠르고 **중요한 비지니스 로직** 의 경우는 관리적인 측면에서 SP 로 만드는 추세라고 들었다. 

## 1. procedure
<img src='https://github.com/skok1025/ShoppingMall_backend/blob/master/docs/quest/1%EC%B0%A8%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EC%82%AD%EC%A0%9C%ED%94%84%EB%A1%9C%EC%8B%9C%EC%A0%80.PNG'/>

```
    DB 내장 객체 procedure 을 이용해 트랜잭션단위로 묶었을 때,
    실행속도는 16mils
```

<img src='https://github.com/skok1025/ShoppingMall_backend/blob/master/docs/quest/%ED%94%84%EB%A1%9C%EC%8B%9C%EC%A0%80%EC%8B%A4%ED%96%89%EC%86%8D%EB%8F%84.PNG'/>



## 2. @Transactional
<img src='https://github.com/skok1025/ShoppingMall_backend/blob/master/docs/quest/%EC%84%9C%EB%B9%84%EC%8A%A4%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%94%EB%84%90.PNG'/>

```
   일반쿼리를 호출하는 dao 메소드를 @Transactional을 이용해 트랜잭션단위로 묶었을 때
   1mils + 0mils + 2mils = 4mils
```

<img src='https://github.com/skok1025/ShoppingMall_backend/blob/master/docs/quest/%EC%9D%BC%EB%B0%98%EC%BF%BC%EB%A6%AC%EC%8B%A4%ED%96%89%EC%86%8D%EB%8F%84.PNG'/>


### 결론 : 대부분은 서비스 단의 @Transactional 을 이용하기로 결정
### 결정이유
  - Stored Procedure 를 작성하였을 때, 익숙치 않기에 개발시간이 오래걸린다.
  - 중요한 비지니스 로직인 경우는 Stored Procedure를 이용하는 것이 관리적인 측면에서 옳다고 생각한다.