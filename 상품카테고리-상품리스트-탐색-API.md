
---
상품카테고리 상품리스트 탐색 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/category)

---

#### ■ request: get

#### ■ params:

-	smallcategoryNo: 2차 카테고리 번호

#### ■ response:

-	성공: 상품 검색 성공 (code:200, result:success,data: 해당 카테고리 상품 리스트)
-             ※ 상품검색 리스트 (List<GoodsVo>)
                 - no : 상품번호
                 - name : 상품명
                 - thumbnail : 메인 썸네일 이미지
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명


#### ■ 실제동작코드

```java
/**
	 * 상품카테고리를 통한 상품 리스트 탐색
	 * @param smallcategoryNo 2차 카테고리 번호
	 * @return 응답
	 */
	@ApiOperation(value = "상품카테고리 상품리스트 탐색")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "smallcategoryNo", value = "검색할 키워드", required = true, dataType = "String", defaultValue = ""),
	})
	@GetMapping("/category")
	public JSONResult search(@RequestParam Long smallcategoryNo) {
		List<GoodsVo> list = goodsService.getGoodsList(smallcategoryNo);
		return JSONResult.success("상품카테고리 상품리스트 탐색 성공",list);
	}
```

#### ■ TC 코드
```java
/**
	 * 2차 카테고리 번호(1L)를 탐색 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testSearchByCategory() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/category").param("smallcategoryNo", "1"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;
	}
```