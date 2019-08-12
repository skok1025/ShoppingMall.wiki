
---
장바구니특정상품 삭제 API (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/remove/{goodsDetailNo}/{basketCode})

---

#### ■ request: delete

#### ■ params:

-       goodsDetailNo : 삭제할 상품 상세번호
-	basketCode : 삭제할 장바구니 코드 
   


#### ■ response:

-	성공: 장바구니 상품 삭제 완료 (code:200, result:success,data: 1)

-	실패

	-	case1. 없는 장바구니 번호 (code: 200, result:fail, message: 장바구니 상품 삭제 실패)

#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니특정상품 삭제")	
	@DeleteMapping("/remove")
	public JSONResult removeBasketGoods(@RequestParam Long basketNo) {
		int result = basketService.removeBasketGoods(basketNo);
		return result == 1 ? JSONResult.success("장바구니 상품 삭제 완료",result) : JSONResult.fail("장바구니 상품 삭제 실패");		
	}

```

#### ■ TC코드

```java
/**
	 * 장바구니 특정상품 삭제 테스트 (성공 케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testRemoveBasketGoods_success() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/remove").param("basketNo", "2").contentType(MediaType.APPLICATION_JSON));
		
				resultActions
				.andExpect(status().isOk())
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				;
	}
	
	/**
	 * 장바구니 특정상품 삭제 테스트(실패 케이스 - 없는 장바구니 번호)
	 * @throws Exception 예외
	 */
	@Test
	public void testRemoveBasketGoods_fail() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/basket/remove").param("basketNo", "100").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;
	}
	
```
