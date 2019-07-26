
---
장바구니상품전체삭제 API (회원)  (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/member/allremove)

---

#### ■ request: delete

#### ■ params:

-	memberNo: 삭제를 시도하는 멤버번호
   


#### ■ response:

-	성공: 장바구니상품전체삭제 완료 (code:200, result:success,data: 1)

-	실패

	-	case1. 없는 멤버 번호 (code: 200, result:fail, message: 장바구니상품전체 삭제 실패 (삭제할 장바구니가 없음))

#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니상품전체삭제(회원)")	
	@DeleteMapping("/member/allremove")
	public JSONResult allremoveMemberBasketGoods(@RequestParam Long memberNo) {
		int result = basketService.allremoveBasketGoods(memberNo);
		return result >= 1 ? JSONResult.success("장바구니상품전체삭제 완료",result) 
				: JSONResult.fail("장바구니상품전체 삭제 실패 (삭제할 장바구니가 없음)");		
	}
```

#### ■ TC코드

```java
/**
	 * 회원 장바구니 전체 삭제 테스트 (성공 케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testAllremoveMemberBasketGoods_success() throws Exception{
		//testAddBasket();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/member/allremove").param("memberNo", "1").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;
	}
	
	/**
	 * 회원 장바구니 전체 삭제 테스트 (실패 케이스 - 없는 멤버번호)
	 * @throws Exception 예외
	 */
	@Test
	public void testAllremoveMemberBasketGoods_fail() throws Exception{
		//testAddBasket();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/member/allremove").param("memberNo", "100").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;
	}
	
```
