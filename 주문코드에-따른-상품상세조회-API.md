
---
주문코드에 따른 상품상세조회 API (주문
(Order-Controller) API)
------------------------------

### (/api/order/list)

---

### 고민한 내용 
      - 4개의 테이블 (tblOrder, tblOrderGoods, tblGoodsDetail, tblGoods) 를 조인한 결과에서 몇 개의 필드를 뽑아내는 작업을 했다. 
      - 이에 따라 기존의 OrderGoodsVo 에 필드를 추가하여 해결하려 했으나 많은 필드를 추가하여 Vo가 심하게 변형되는 문제가 발생
      - 이런 이유로 **주문코드에 따른 상품상세조회 API** 에서 사용하는 OrderGoodsDTO 를 만들었다.

#### ■ request: post

#### ■ params:

-	orderCode: 조회할 주문코드

#### ■ response:

-	성공: 주문코드에 따른 상품상세조회 성공 (code:200, result:success,data: List<OrderGoodsDTO> (주문코드에 따른 상품상세정보 리스트))
- List<OrderGoodsDTO> 정보
     - goodsName : 상품명
     - optionName : 상품옵션명
     - orderCnt : 주문갯수
     - orderStatus : 주문상태
     - sailingPrice : 판매가격
     - invoiceCode : 송장번호

#### ■ 실제동작코드

```java
	@ApiOperation(value = "주문코드에 따른상품상세조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "orderCode", value = "조회할 주문코드", required = true, dataType = "String", defaultValue = "") })
	@PostMapping("/list")
	public ResponseEntity<JSONResult> viewOrderGoodsList(@RequestBody String orderCode) {
		
		List<OrderGoodsDTO> orderList = orderService.getOrderGoodsList(orderCode);
		// int result = 1;
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("주문코드에 따른 상품상세조회 성공", orderList));
	}
```

#### ■ TC코드

```java
/**
	 * 주문코드(20190722-00002)에 따른 주문상품리스트를 얻어오는 테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testviewOrderGoodsList() throws Exception{
		
		
		String orderCode = "20190722-00002";
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/order/list").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(orderCode)));
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
