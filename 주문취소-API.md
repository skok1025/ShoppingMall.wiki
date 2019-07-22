
---
주문취소 API (주문
(Order-Controller) API)
------------------------------

### (/api/order/cancel)

---


#### ■ request: post

#### ■ params:

-	CancelApplyVo: 주문취소할 냬용 vo

#### ■ response:

-	성공: 주문취소신청 성공 (code:201, result:success,data: 1)


#### ■ 실제동작코드

```java
@ApiOperation(value = "주문취소 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "CancelApplyVo", value = "주문취소할 냬용 vo", required = true, dataType = "CancelApplyVo", defaultValue = "") })
	@PostMapping("/cancel")
	public ResponseEntity<JSONResult> addCancelApply(@RequestBody CancelApplyVo vo) {
		
		int result = orderService.addCancelApply(vo);
	
		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("주문취소신청 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("주문취소신청 실패"));
	
	}	
```

#### ■ TC코드

```java
/**
	 * 주문취소신청 하는 테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testAddCancelApply_Success() throws Exception{
		testAddOrder_Success();
		
		CancelApplyVo vo = new CancelApplyVo();
		
		vo.setOrderNo(orderdao.getCurrentInsertOrderNo());
		vo.setGoodsDetailNo(1L);
		vo.setCancelCnt(1);
		vo.setCancelReason("제가 원하는 색상이 아닌거 같아요");
		vo.setStatus(CancelApplyVo.status.n);
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/order/cancel").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
		
		resultActions
		.andExpect(status().isCreated())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
