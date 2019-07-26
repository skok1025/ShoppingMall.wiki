
---
장바구니조회 API (비회원) (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/nonmember/list)

---

#### ■ request: get

#### ■ params:

-	basketCode: 장바구니 코드 


#### ■ response:

-	성공: 장바구니 조회 (비회원) 완료 (code:200, result:success,data: List<BasketDTO>)

```
      - BasketDTO 목록
             - no : 장바구니 번호 (삭제를 할 때 필요)
             - goodsDetailNo : 상품상세번호
             - thumbnail : 상품 대표이미지
             - goodsName : 상품명
             - optionName : 상품 옵션명
             - cnt : 수량
             - price : 상품가격
```


#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니 조회 (비회원)")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "basketCode", value = "장바구니 코드", required = true, dataType = "String", defaultValue = "") 
	})
	@GetMapping("/nonmember/list")
	public JSONResult Basketlist(@RequestParam String basketCode) {
		List<BasketDTO> list = basketService.getBasketList(basketCode);
		return JSONResult.success("장바구니 조회 완료", list);
	}
	
```

#### ■ TC코드

```java
/**
	 * 비회원 장바구니 리스트 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testNonMemberBasketList() throws Exception{
		String basketCode = "c-101";
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/basket/nonmember/list").contentType(MediaType.APPLICATION_JSON)
						.param("basketCode", basketCode)
						);
		
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;
	}
		
	
```
