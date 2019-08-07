
---
상품상세조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/view/{goodsNo})

---

#### ■ request: get

#### ■ params:

-	goodsNo: 상품 번호

#### ■ response:

-	성공: 상품 상세 조회 성공 (code:200, result:success,data: 상품상세 정보)
-             ※ 상품정보 (GoodsVo)
                 - no : 상품번호
                 - name : 상품명
                 - seillingPrice : 판매가격
                 - detail : 상품설명
                 - regdate : 등록일
                 - material : 원재료
                 - supplier : 공급업자명
                 - manufacturer : 제조업자명
                 - manufacturingDate : 제조일
                 - origin : 원산지명
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명


#### ■ 실제동작코드

```java
@ApiOperation(value = "상품상세조회")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsNo", value = "상품 번호", required = true, dataType = "Long", defaultValue = "") 
	})
	@GetMapping("/view/{goodsNo}")
	public JSONResult view(@PathVariable(value="goodsNo") Long goodsNo) {
		
		GoodsVo vo = goodsService.getView(goodsNo);
		
		return JSONResult.success("상품 상세 조회 성공", vo);
	}
```

#### ■ TC 코드
```java
/**
	 * 상품상세조회 (상품상세번호 : 1) 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testView() throws Exception {
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/view/{goodDetailNo}",1L)).andExpect(status().isOk());
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("상품상세번호:1")))
		;
	}
	
```