
---
주문 교환신청 취소 API  (주문
(Order-Controller) API)
------------------------------

### (/api/order/change)

---

#### ■ request: delete

#### ■ params:

-	changeApplyNo: 주문 교환신청을 취소할 주문 교환신청번호

 
#### ■ response:

-	성공: 주문 교환신청 성공 (code:200, result:success,data: 1)
-	실패: 주문 교환신청 실패 (code:200, result:fail)


#### ■ 실제동작코드

```java

	@ApiOperation(value = "주문 교환신청 취소 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "changeApplyNo", value = "주문 교환신청을 취소할 주문 교환신청번호", required = true, dataType = "CancelApplyVo", defaultValue = "") })
	@DeleteMapping("/change")
	public ResponseEntity<JSONResult> CancelChangeApply(@RequestBody Long changeApplyNo) {
		
		int result = orderService.cancelChangeApply(changeApplyNo);
		
		return result == 1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("주문 교환신청취소 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("쭈문 꾜환씬청 씰퍠"));
		
	}
```

#### ■ TC코드

```java
/**
	 * 주문교환신청 취소하는  테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testCancelChangeApply() throws Exception{
		testAddChangeApply_Success();
		
		Long no = orderdao.getCurrentInsertChangeApplyNo();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/order/change").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(no)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
