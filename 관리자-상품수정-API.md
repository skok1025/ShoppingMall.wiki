
---

관리자 상품 수정 API
-------------------------------

### (/api/admin/goods)

---

#### ■ request: put

#### ■ params:

-	GoodsVo: 관리자가 수정한 상품 vo

#### ■ response:

-	성공: 관리자 2차 카테고리 수정 성공 (code:200, result:success,data: 수정한 상품 vo)
-                  ※ 수정한 상품 vo
                         - no : 수정할 상품번호
                         - name : 상품명
                         - seillingPrice : 상품 판매가격
                         - detail : 상품 설명
                         - displayStatus : 진열여부
                         - seillingStatus : 판매여부
                         - manufacturer : 제조업자명
                         - supplier : 공급업자명
                         - manufacturingDate : 제조일
                         - origin : 원산지명
                         - smallcategoryNo : 상품 소분류 번호
-	실패

	-	case1. 상품명이 20자 이상인 경우 (code: 400, result:fail, message: name 에러)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 상품수정")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsVo", value = "관리자 상품수정 goodsVo", required = true, dataType = "GoodsVo", defaultValue = "") })
	@PutMapping("/goods")
	public ResponseEntity<JSONResult> modifyGoodsInfo(@RequestBody @Valid GoodsVo goodsvo,BindingResult bindresult) {

		// 유효성 검사 실패시
		if (bindresult.hasErrors()) {
			List<FieldError> list = bindresult.getFieldErrors();
			String errMsg = "";
			for (FieldError err : list) {
				errMsg += err.getField() +"-"+err.getDefaultMessage()+"/";
			}
			errMsg += "오류발생";
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
		}
		int result = adminService.modifyGoodsInfo(goodsvo);
		return result == 1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 상품수정 성공", result))
				: ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(JSONResult.fail("관리자 상품수정 실패"));
	}
```

#### ■ TC코드

```java
/**
	 * 관리자가 상품을 수정하는 테스트 (성공 케이스1- 전체 항목을 수정한 경우)
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyGoodsInfo_Success1() throws Exception {
		testGoodsAdd_Success();
		
		GoodsVo goodsvo = new GoodsVo();
		
		goodsvo.setNo((long)adminDao.getCurrentInsertGoodsNo());
		goodsvo.setName("테스트 상품3");
		goodsvo.setSeillingPrice(15000);
		goodsvo.setDetail("교체된 상품 설명");
		goodsvo.setDisplayStatus(GoodsVo.status.y);
		goodsvo.setSeillingStatus(GoodsVo.status.y);
		goodsvo.setManufacturer("제조업자명");
		goodsvo.setSupplier("공급업자명");
		goodsvo.setManufacturingDate("2019-07-19");
		goodsvo.setOrigin("원산지명");
		goodsvo.setSmallcategoryNo(1L);
		
		goodsvo.setGoodsImagesList(Arrays.asList(
				new GoodsImagesVo((long)adminDao.getCurrentInsertGoodsNo(),"체인지메인이미지",GoodsImagesVo.status.y),
				new GoodsImagesVo((long)adminDao.getCurrentInsertGoodsNo(),"체인지테스트이미지1",GoodsImagesVo.status.n),
				new GoodsImagesVo((long)adminDao.getCurrentInsertGoodsNo(),"체인지테스트이미지2",GoodsImagesVo.status.n),
				new GoodsImagesVo((long)adminDao.getCurrentInsertGoodsNo(),"체인지테스트이미지3",GoodsImagesVo.status.n)
		));
		
		// Detail 경우는 추가된 항목만 리스트롤 넘어온다
		goodsvo.setGoodsDetailList(Arrays.asList(
				new GoodsDetailVo((long)adminDao.getCurrentInsertGoodsNo(),"black/105",5,5)			
		));
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(goodsvo)));
		
				resultActions
				.andExpect(status().isOk())
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				;	
	}
	/**
	 * 관리자가 상품을 수정하는 테스트 (성공 케이스2- 이미지는 수정하지 않은 경우)
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyGoodsInfo_Success2() throws Exception {
		testGoodsAdd_Success();
		
		GoodsVo goodsvo = new GoodsVo();
		
		goodsvo.setNo((long)adminDao.getCurrentInsertGoodsNo());
		goodsvo.setName("테스트 상품3");
		goodsvo.setSeillingPrice(15000);
		goodsvo.setDetail("교체된 상품 설명");
		goodsvo.setDisplayStatus(GoodsVo.status.y);
		goodsvo.setSeillingStatus(GoodsVo.status.y);
		goodsvo.setManufacturer("제조업자명");
		goodsvo.setSupplier("공급업자명");
		goodsvo.setManufacturingDate("2019-07-19");
		goodsvo.setOrigin("원산지명");
		goodsvo.setSmallcategoryNo(1L);
		
		// Detail 경우는 추가된 항목만 리스트롤 넘어온다
		goodsvo.setGoodsDetailList(Arrays.asList(
				new GoodsDetailVo((long)adminDao.getCurrentInsertGoodsNo(),"black/105",5,5)			
				));
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(goodsvo)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
	/**
	 * 관리자가 상품을 수정하는 테스트 (실패 케이스- 상품명이 20자 이상인 경우)
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyGoodsInfo_Fail() throws Exception {
		testGoodsAdd_Success();
		
		GoodsVo goodsvo = new GoodsVo();
		
		goodsvo.setNo((long)adminDao.getCurrentInsertGoodsNo());
		goodsvo.setName("테스트 상품이지만 정말 긴 이름을 가지고 있습니다.");
		goodsvo.setSeillingPrice(15000);
		goodsvo.setDetail("교체된 상품 설명");
		goodsvo.setDisplayStatus(GoodsVo.status.y);
		goodsvo.setSeillingStatus(GoodsVo.status.y);
		goodsvo.setManufacturer("제조업자명");
		goodsvo.setSupplier("공급업자명");
		goodsvo.setManufacturingDate("2019-07-19");
		goodsvo.setOrigin("원산지명");
		goodsvo.setSmallcategoryNo(1L);
		
		// Detail 경우는 추가된 항목만 리스트롤 넘어온다
		goodsvo.setGoodsDetailList(Arrays.asList(
				new GoodsDetailVo((long)adminDao.getCurrentInsertGoodsNo(),"black/105",5,5)			
				));
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(goodsvo)));
		
		resultActions
		.andExpect(status().isBadRequest())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;	
	}

```
