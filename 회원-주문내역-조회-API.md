
---
회원 주문내역 조회 API  (주문
(Order-Controller) API)
------------------------------

### (/api/order/list)

---

#### ■ request: post

#### ■ params:

-	memberNo: 주문내역을 확인할 회원번호

 
#### ■ response:

-	성공: 고객 주문내역조회 성공 (code:200, result:success,data: List<OrderDTO>)

```
  - OrderDTO 목록
        - code : 주문코드
        - regdate : 주문날짜
        - titleGoodsName : 대표상품명
        - orderGoodsCnt : 주문상품갯수
        - total : 주문 총 금액
```


#### ■ 실제동작코드

```java
/**
	 * 주문내역조회
	 * @param memberNo 주문내역을 확인할 회원번호
	 * @return 응답
	 */
	@ApiOperation(value = "회원 주문내역조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "memberNo", value = "주문내역을 확인할 회원번호", required = true, dataType = "Long", defaultValue = "") })
	@PostMapping("/list")
	//@ExceptionHandler(DataIntegrityViolationException.class)
	public ResponseEntity<JSONResult> getOrderList(@RequestBody Long memberNo) {
		
		
		List<OrderDTO> result = orderService.getOrderList(memberNo);
		// int result = 1;
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("고객 주문내역조회 성공", result));
				
	}
	
```

#### ■ TC코드

```java
/**
	 * 고객 주문 내역을 주문 코드로 조회하는  테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testGetOrderList_Success() throws Exception{
		testAddOrder_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/order/list").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(2L)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
