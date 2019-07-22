
---
주문코드에 따른 주문자정보 및 배송지정보 조회 API (주문
(Order-Controller) API)
------------------------------

### (/api/order/info)

---


#### ■ request: post

#### ■ params:

-	orderCode: 조회할 주문코드

#### ■ response:

-	성공: 주문코드에 따른 주문자정보 및 배송지정보 조회  성공 (code:200, result:success,data: OrderVo (주문코드에 따른 주문자정보 및 배송지정보))
- OrderVo  정보
     - no : 주문번호
     - code : 주문코드
     - orderName : 주문자명
     - orderTel : 주문자 전화번호
     - paymentStatus : 결제상태
     - orderStatus : 주문상태
     - paymentWay : 결제방식
     - receiverName : 수령인명
     - receiverTel1 : 수령인 전화번호1
     - receiverTel2 : 수령인 전화번호2
     - receiverPostcode : 수령인 우편번호
     - receiverAddress : 수령주소
     - message : 배송메세지
     - invoiceCode : 송장번호

#### ■ 실제동작코드

```java
@ApiOperation(value = "주문코드에 따른 주문자정보 및 배송지정보 조회 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "orderCode", value = "조회할 주문코드", required = true, dataType = "String", defaultValue = "") })
	@PostMapping("/info")
	public ResponseEntity<JSONResult> viewOrderInfo(@RequestBody String orderCode) {
		
		OrderVo vo = orderService.getOrderInfo(orderCode);
		// int result = 1;
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("주문코드에 따른 주문자정보 및 배송지정보 조회  성공", vo));
	}	
```

#### ■ TC코드

```java
/**
	 * 주문코드(20190722-00002)에 따른 주문자 정보 및 배송지 정보를 얻어오는 테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testviewOrderInfo() throws Exception{
		
		
		String orderCode = "20190722-00002";
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/order/info").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(orderCode)));
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
