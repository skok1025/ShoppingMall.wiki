## 문제발생 
  - API Test 메소드가 실행되고 난 후, DB의 상태는 초기화가 되어야 한다고 들었다. 그런 이유에서 아래와 같이 메소드가 끝난 뒤, 롤백이 일어나도록 했다.
<img src='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/Rollbacktrue.PNG'/>

  - 관리자가 상품 등록 API 를 만들면서 문제가 발생했는데 adminDao.getCurrentInsertGoodsNo() 에서 max(no) 값으로 가장 최근에 insert된 goodsNo 를 받아와 1이 증가된 값을 새로운 goodsNo 값으로 넣어주려고 했지만 문제가 발생했다.
  
<img src='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/%EC%B5%9C%EA%B7%BC%EC%9D%B8%EC%84%9C%ED%8A%B8no.PNG'/>

  - ***외래키 위반***이라는 문제가 발생한 것이다. 없는 상품번호를 tblGoodsImages 넣으려고 하니 문제가 발생한다는 것이었다.
  - 무엇이 문제인지 한참을 고민한 결과, 테스트 메소드가 종료된 후에 **롤백**이 일어난다는 문제가 있었다. 
  - **Auto Increment** 를 설정한 tblGoods 의 no 컬럼은 **롤백을 하더라도 증가한 상태를 유지**하지만
  - max(no)를 가지고 오려 해도 DB는 깨끗해진 상태여서 0이 나왔기 때문에 adminDao.getCurrentInsertGoodsNo() + 1 은 항상 1이 나오는 상태였다 
 

  - 이를 해결하기 위해 클래스 변수 currentInsertGoodsNo 을 만들어 메소드 마지막에 증가시켜 다음 작업에도 영향이 없도록 하였다. 
<img src='https://github.com/skok1025/ShoppingMall/blob/master/docs/quest/%EC%B5%9C%EA%B7%BC%EC%9D%B8%EC%84%9C%ED%8A%B8no2.PNG'/>

