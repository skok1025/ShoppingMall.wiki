
---
상품상세옵션리스트조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/goodsdetail/{goodsNo})

---

#### ■ request: get

#### ■ params:

-	goodsNo: 상품 번호

#### ■ response:

-	성공: 상품상세옵션리스트조회 성공 (code:200, result:success,data: 상품상세옵션리스트)
-             ※ 상품상세옵션리스트 (List<GoodsDetailsVo>)
                 - no : 상품상세옵션 번호
                 - goodsNo : 상품번호
                 - optionName : 상품옵션명
                 - inventoryQty : 재고수량
                 - availableQty : 판매가능수량
                 

#### ■ 실제동작코드

```java
	@ApiOperation(value = "상품상세옵션리스트 조회")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsNo", value = "상품 번호", required = true, dataType = "Long", defaultValue = "") 
	})
	@GetMapping("/goodsdetail/{goodsNo}")
	public JSONResult getGoodsDetailList(@PathVariable(value="goodsNo") Long goodsNo) {
		
		List<GoodsDetailVo> list = goodsService.getGoodsDetailList(goodsNo);
		
		return JSONResult.success("상품상세옵션리스트조회 성공", list);
	}
```

#### ■ TC 코드
```java
/**
	 * 상품번호 2번의 상품상세 리스트를 얻어오는 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testgetGoodsDetailList() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/goodsdetail/2"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}
```