
---
상품서브이미지리스트조회 API (고객 상품
(Goods-Controller) API)
------------------------------

### (/api/goods/subimagelist/{goodsNo})

---

#### ■ request: get

#### ■ params:

-	goodsNo: 상품 번호

#### ■ response:

-	성공: 상품 서브이미지 조회 성공 (code:200, result:success,data: 상품서브이미지 정보 리스트)
-             ※ 상품서브이미지 정보 리스트 (List<GoodsImagesVo>)
                 - no : 상품이미지번호
                 - goodsNo : 상품번호
                 - image : 이미지명
                 - ismain : 메인이미지 여부
                 

#### ■ 실제동작코드

```java
@ApiOperation(value = "상품서브이미지리스트조회")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsNo", value = "상품 번호", required = true, dataType = "Long", defaultValue = "") 
	})
	@GetMapping("/subimagelist/{goodsNo}")
	public JSONResult getSubimagelist(@PathVariable(value="goodsNo") Long goodsNo) {
		
		List<GoodsImagesVo> list = goodsService.getSubImageList(goodsNo);
		
		return JSONResult.success("상품 서브이미지 조회 성공", list);
	}
```

#### ■ TC 코드
```java
/**
	 * 상품번호 2번의 서브이미지리스트를 얻어오는 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testgetSubimagelist() throws Exception {
		//AdminControllerTest admin = new AdminControllerTest();
		//admin.testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/goods/subimagelist/2"));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is("키워드:1")))
		;
	}
```