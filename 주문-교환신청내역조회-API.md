
---
주문 교환신청내역조회 API (주문
(Order-Controller) API)
------------------------------

### (/api/order/change/{orderCode})

---

#### ■ request: get

#### ■ params:

-	orderCode: 주문 교환신청내역을 조회할 주문코드

 
#### ■ response:

-	성공: 주문 교환신청 성공 (code:200, result:success,data: List<ChangeApplyDTO>)

```
  - ChangeApplyDTO목록
       - no : 번호
       - orderCode : 주문코드
       - goodsName : 상품명
       - optionName : 옵션명
       - changeOptionName : 바꿀 옵션명
       - changeCnt : 바꿀 수량
       - status : 처리여부
```



#### ■ 실제동작코드

```java
@ApiOperation(value = "주문 교환신청내역 조회 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "orderCode", value = "주문 교환신청내역을 조회할 주문코드", required = true, dataType = "CancelApplyVo", defaultValue = "") })
	@GetMapping("/change/{orderCode}")
	public ResponseEntity<JSONResult> ChangeApplyList(@PathVariable(value = "orderCode") String orderCode) {
		
		List<ChangeApplyDTO> result = orderService.getChangeApplyList(orderCode);
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("주문 교환신청내역 조회 성공", result));
		
	}
```

#### ■ TC코드

```java
/**
	 * 주문교환신청 내역을 주문 코드로 조회하는  테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testChangeApplyList_Success() throws Exception{
		testAddOrder_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/order/change/20190724-00028").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
