
---
장바구니수량수정 API (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/modify)

---

#### ■ request: put

#### ■ params:

-	BasketVo: 수정된 장바구니 정보
    - BasketVo
        - basketCode : 장바구니 코드
        - goodsDetailNo : 상품 상세번호
        - cnt : 수정된 장바구니 수량
   


#### ■ response:

-	성공: 장바구니수량 수정 완료 (code:200, result:success,data: 1)

-	실패

	-	case1. 없는 장바구니 번호 (code: 200, result:fail, message: 장바구니수량 수정 실패)

#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니수량 수정")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "basketvo", value = "수정된 장바구니 정보 (tblBasket.no, cnt)", required = true, dataType = "String", defaultValue = "") 
	})
	@PutMapping("/modify")
	public JSONResult modifyBasketInfo(@RequestBody BasketVo basketvo) {
		int result = basketService.modifyBasketInfo(basketvo);
		return result == 1 ? JSONResult.success("장바구니수량 수정 완료",result) : JSONResult.fail("장바구니수량 수정 실패");	
	}
```

#### ■ TC코드

```java
/**
	 * 장바구니 수량수정 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyBasketInfo_success() throws Exception{
		BasketVo vo = new BasketVo();
		vo.setNo(1L);
		vo.setCnt(4);
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/basket/modify").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
		
				resultActions
				.andExpect(status().isOk())
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				;
	}

	/**
	 * 장바구니 수량수정 테스트 (실패케이스 - 없는 장바구니번호)
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyBasketInfo_fail() throws Exception{
		BasketVo vo = new BasketVo();
		vo.setNo(100L);
		vo.setCnt(4);
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/basket/modify").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;
	}
	
```
