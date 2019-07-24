
---
주문 교환신청 API (주문
(Order-Controller) API)
------------------------------

### (/api/order/change)

---

#### ■ request: post

#### ■ params:

-	ChangeApplyVo: 주문취소할 냬용 vo
```    
-  ChangeApplyVo 목록
      - orderNo : 주문번호
      - goodsDetailNo : 상품상세번호
      - cancelCnt : 취소수량
      - cancelReason : 취소사유
      - status : 처리상태
```### 
#### ■ response:

-	성공: 주문 교환신청 성공 (code:201, result:success,data: 1)

-	실패

	-	case1. 없는 주문번호로 주문 교환신청을 시도 (code:500, result:fail ,message: 무결성 위반)

#### ■ 실제동작코드

```java
@ApiOperation(value = "주문 교환신청 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "ChangeApplyVo", value = "주문취소할 냬용 vo", required = true, dataType = "CancelApplyVo", defaultValue = "") })
	@PostMapping("/change")
	public ResponseEntity<JSONResult> addChangeApply(@RequestBody ChangeApplyVo vo) {
		
		int result = orderService.addChangeApply(vo);
		
		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("주문 교환신청 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("주문 교환신청 실패"));
		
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
		vo.setGoodsDetailNo(orderdao.getCurrentInsertGoodsDetailNo());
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
