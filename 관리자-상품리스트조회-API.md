
---
관리자 상품리스트조회 API (관리자 상품 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/goodslist)

---

#### ■ request: get

#### ■ params:

-	pageNum: 상품목록 페이지 번호

#### ■ response:

-	성공: 관리자 상품조회 성공 (code:200, result:success,data: 관리자 상품조회 리스트)
              ※ 관리자 상품조회 리스트
                 - no : 상품번호
                 - name : 상품명
                 - seillingPrice : 판매가격
                 - displayStatus : 진열여부
                 - seillingStatus : 판매여부
                 - regdate : 등록일
                 - thumbnail : 메인 썸네일 이미지


#### ■ 실제동작코드

```java
/**
	 * 관리자 상품리스트조회 메소드
	 * 
	 * @return 응답
	 */
	@ApiOperation(value = "관리자 상품리스트조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "pageNum", value = "상품목록 페이지 번호", required = true, dataType = "long", defaultValue = "") })
	@GetMapping("/goodslist/{pageNum}")
	public ResponseEntity<JSONResult> goodsList(@PathVariable(value="pageNum") Long pageNum) {
		List<GoodsVo> list = adminService.getGoodsList(pageNum);
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 상품조회 성공", list));
	}

```

#### ■ TC코드

```java
	/**
	 * 관리자가 상품 리스트조회하는 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testgoodsList() throws Exception {
		//testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/goodslist/1").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
	

```