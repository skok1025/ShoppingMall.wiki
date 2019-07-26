
---
장바구니조회 API (회원) (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/member/list)

---

#### ■ request: get

#### ■ params:

-	memberNo: 회원번호 


#### ■ response:

-	성공: 장바구니 조회 (회원) 완료 (code:200, result:success,data: List<BasketDTO>)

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
@ApiOperation(value = "장바구니 조회 (회원)")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "memberNo", value = "회원번호", required = true, dataType = "Long", defaultValue = "") 
	})
	@GetMapping("/member/list")
	public JSONResult Basketlist(@RequestParam Long memberNo) {
		List<BasketDTO> list = basketService.getBasketList(memberNo);
		return JSONResult.success("장바구니 조회 (회원) 완료", list);
	}
```

#### ■ TC코드

```java
/**
	 * 회원 장바구니 리스트 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testMemberBasketList() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/basket/member/list").contentType(MediaType.APPLICATION_JSON)
						.param("memberNo", "1")
						);
		
				
				resultActions
				.andExpect(status().isOk())
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				;
	}
		
	
```
