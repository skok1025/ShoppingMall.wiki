
---
상품 메인이미지 조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/mainimage/{goodsNo})

---

#### ■ request: get

#### ■ params:

-	goodsNo: 상품 번호

#### ■ response:

-	성공: 상품 메인이미지 조회 성공 (code:200, result:success,data: 상품메인이미지 정보)
-             ※ 상품메인이미지 정보 (GoodsImagesVo)
                 - no : 상품이미지번호
                 - goodsNo : 상품번호
                 - image : 이미지명
                 - ismain : 메인이미지 여부
                 

#### ■ 실제동작코드

```java
@ApiOperation(value = "상품 메인이미지 조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "goodsNo", value = "상품 번호", required = true, dataType = "Long", defaultValue = "") 
	})
	@GetMapping("/mainimage/{goodsNo}")
	public JSONResult getMainImage(@PathVariable(value="goodsNo") Long goodsNo) {
		
		GoodsImagesVo vo = goodsService.getMainImage(goodsNo);
		
		return JSONResult.success("상품 메인이미지 조회 성공", vo);
	}
```

#### ■ TC 코드
```java
/**
	 * 상품번호 2번의 메인이미지를 얻어오는 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testgetMainImage() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/mainimage/2"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}
	
```