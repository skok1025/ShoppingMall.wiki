
---
상품 메인진열 조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/maindisplay)

---

#### ■ request: get

#### ■ params:

-	maindisplayNo: 메인 진열 카테고리 번호

#### ■ response:

-	성공: 상품 검색 성공 (code:200, result:success,data: 해당 메인진열 카테고리 상품 리스트)
-             ※ 상품검색 리스트 (List<GoodsVo>)
                 - no : 상품번호
                 - name : 상품명
                 - thumbnail : 메인 썸네일 이미지
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명


#### ■ 실제동작코드

```java
@ApiOperation(value = "상품 메인진열 조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "maindisplayNo", value = "메인진열 카테고리 번호", required = true, dataType = "Long", defaultValue = "") 
})
	@GetMapping("/maindisplay")
	public JSONResult getMainDisplayList(Long maindisplayNo) {
		
		List<GoodsVo> list = goodsService.getMainDisplayList(maindisplayNo);
		
		return JSONResult.success("상품 메인진열 조회 성공", list);
	}
```

#### ■ TC 코드
```java
/**
	 * 상품 메인질열조회 탐색 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testGetMainDisplayList() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/maindisplay").param("maindisplayNo", "2"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}
```