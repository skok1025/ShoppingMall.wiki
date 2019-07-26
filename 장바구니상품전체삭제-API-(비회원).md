
---
장바구니상품전체삭제 API (비회원)  (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/member/allremove)

---

#### ■ request: delete

#### ■ params:

-	basketCode: 삭제를 장바구니 코드
   


#### ■ response:

-	성공: 장바구니상품전체삭제 완료 (code:200, result:success,data: 1)

-	실패

	-	case1. 없는 장바구니코드 (code: 200, result:fail, message: 장바구니상품전체 삭제 실패 (삭제할 장바구니가 없음))

#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니상품전체삭제(비회원)")	
	@DeleteMapping("/nonmember/allremove")
	public JSONResult allremoveNonMemberBasketGoods(@RequestParam String basketCode) {
		int result = basketService.allremoveBasketGoods(basketCode);
		return result >= 1 ? JSONResult.success("장바구니상품전체삭제 완료",result) 
				: JSONResult.fail("장바구니상품전체 삭제 실패 (삭제할 장바구니가 없음)");		
	}
	
	
```

#### ■ TC코드

```java
/**
	 * 비회원 장바구니 전체 삭제 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testAllremoveNonMemberBasketGoods_success() throws Exception{
		//testAddBasket();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/nonmember/allremove").param("basketCode", "c-101").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;
	}
	
	/**
	 * 비회원 장바구니 전체 삭제 테스트 (실패케이스 - 없는 장바구니 코드)
	 * @throws Exception 예외
	 */
	@Test
	public void testAllremoveNonMemberBasketGoods_fail() throws Exception{
		//testAddBasket();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/nonmember/allremove").param("basketCode", "bbb-101").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;
	}
```
