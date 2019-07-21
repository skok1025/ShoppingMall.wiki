
---
상품검색 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/search)

---

#### ■ request: get

#### ■ params:

-	kw: 검색할 키워드

#### ■ response:

-	성공: 상품 검색 성공 (code:200, result:success,data: 상품검색 리스트)
-             ※ 상품검색 리스트 (List<GoodsVo>)
                 - no : 상품번호
                 - name : 상품명
                 - thumbnail : 메인 썸네일 이미지
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명


#### ■ 실제동작코드

```java
/**
	 * 상품 검색
	 * @param kw 검색할 키워드
	 * @param kwkind 검색할 키워드 종류
	 * @return 응답
	 */
	@ApiOperation(value = "상품 검색")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "kw", value = "검색할 키워드", required = true, dataType = "String", defaultValue = ""),
	})
	@GetMapping("/search")
	public JSONResult search(@RequestParam String kw) {
		List<GoodsVo> list = goodsService.getGoodsList(kw);
		return JSONResult.success("상품 리스트 검색 성공",list);
	}
	

```

#### ■ TC 코드
```java

	/**
	 * 키워드('반팔')를 검색 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testSearch() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
		mockMvc
		.perform(get("/api/goods/search?kw=반팔"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}

```