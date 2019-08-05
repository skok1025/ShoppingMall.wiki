
---
전체 상품리스트 조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/list/{startNo})

---

#### ■ request: get

#### ■ params:

-	startNo: 조회를 시작할 상품번호

#### ■ response:

-	성공: 상품 검색 성공 (code:200, result:success,data: 상품 리스트)
-             ※ 상품검색 리스트 (List<GoodsVo>)
                 - no : 상품번호
                 - name : 상품명
                 - thumbnail : 메인 썸네일 이미지
                 - detail : 상품설명
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명


#### ■ 실제동작코드

```java

	@ApiOperation(value = "전체 상품리스트 조회 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "startNo", value = "시작할 상품번호", required = true, dataType = "Integer", defaultValue = ""),
	})
	@GetMapping("/list/{startNo}")
	public JSONResult list(@PathVariable("startNo") Integer startNo) {
		List<GoodsVo> list = goodsService.getGoodsList(startNo);
		return JSONResult.success("전체 상품리스트 조회 성공",list);
	}
```

#### ■ TC 코드
```java
/**
	 * 전체 상품 리스트를 조회 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testList() throws Exception {
		addCategory("남성의류", Arrays.asList("카라티","후드티","반팔"));
		addGoods();
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/list/0"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}
```