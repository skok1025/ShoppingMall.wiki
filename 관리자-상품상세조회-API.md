
---
관리자 상품상세조회 API (관리자 상품 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/goods/{goodsno})

---

#### ■ request: get

#### ■ params:

-	goodsno: 상품번호

#### ■ response:

-	성공: 관리자 상품상세조회 성공 (code:200, result:success,data: 관리자 상품상세정보 vo)
```
             ※ 관리자 상품상세 정보 (GoodsVo)
                 - no : 상품번호
                 - name : 상품명
                 - seillingPrice : 판매가격
                 - detail : 상품 설명
                 - displayStatus : 진열여부
                 - seillingStatus : 판매여부
                 - regdate : 등록일
                 - material : 원재료
                 - supplier : 공급업자명
                 - manufacturer : 제조업자명
                 - manufacturingDate : 제조일
                 - origin : 원산지명
                 - smallcategoryNo : 상품 소분류 번호
                 - goodsImagesList : 이미지 리스트
                 - goodsDetailList : 상품 옵션 리스트
                 - bigcategoryName : 1차 카테고리명
                 - smallcategoryName : 2차 카테고리명
```             


#### ■ 실제동작코드

```java
/**
	 * 관리자 상품상세조회 메소드
	 * 
	 * @return 응답
	 */
	@ApiOperation(value = "관리자 상품상세조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "goodsno", value = "상품 번호", required = true, dataType = "long", defaultValue = "") })
	@GetMapping("/goods/{goodsno}")
	public ResponseEntity<JSONResult> goodsInfo(@PathVariable(value="goodsno") Long goodsno) {
		
		GoodsVo goods = adminService.getGoods(goodsno);
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 상품상세조회 성공", goods));
	}
```

#### ■ TC 코드
```java
/**
	 * 관리자가 상품 상세조회하는 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testGoodsInfo() throws Exception {
		//testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/goods/1").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
