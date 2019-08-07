
---
관리자 상품 등록 API (관리자 상품 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/goods)

---

#### ■ request: post

#### ■ params:

-	GoodsVo: 관리자 상품등록 goodsVo

#### ■ response:

-	성공: 관리자 1차 카테고리 등록 성공 (code:201, result:success,data: 등록된 상품 vo (x) 1 (o))

-	실패

	-	case1. 상품명 20자 이상 (code: 400, result:fail, message: name 에러)

#### ■ 실제동작코드

```java
/**
	 * 관리자 상품등록 메소드
	 * 
	 * @param vo 관리자 상품등록할 vo 객체
	 * @return 응답
	 */
	@ApiOperation(value = "관리자 상품등록")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsVo", value = "관리자 상품등록 goodsVo", required = true, dataType = "GoodsVo", defaultValue = "") })
	@PostMapping("/goods")
	public ResponseEntity<JSONResult> addGoods(@RequestBody @Valid GoodsVo goodsvo,BindingResult bindresult) {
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

		int result = adminService.addGoods(goodsvo);
		// int result = 1;

		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("관리자 상품등록 성공", goodsvo))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("관리자 상품등록 실패"));
	}
```

#### ■ TC코드

```java
/**
	 * 관리자가 상품을 등록하는 테스트 하는 메소드
	 * @throws Exception 예외
	 */
	@Test
	public void testGoodsAdd_Success() throws Exception{
		testAddSmallCategory_Success();
		
		GoodsVo goodsvo = new GoodsVo();
		
		goodsvo.setName("테스트 상품3");
		goodsvo.setSeillingPrice(15000);
		goodsvo.setDetail("많은 설명");
		goodsvo.setDisplayStatus(GoodsVo.status.y);
		goodsvo.setSeillingStatus(GoodsVo.status.y);
		goodsvo.setManufacturer("제조업자명");
		goodsvo.setSupplier("공급업자명");
		goodsvo.setManufacturingDate("2019-07-19");
		goodsvo.setOrigin("원산지명");
		goodsvo.setSmallcategoryNo(1L);
		
		goodsvo.setGoodsImagesList(Arrays.asList(
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"메인이미지",GoodsImagesVo.status.y),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지1",GoodsImagesVo.status.n),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지2",GoodsImagesVo.status.n),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지3",GoodsImagesVo.status.n)
		));
		
		goodsvo.setGoodsDetailList(Arrays.asList(
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/90",5,5),
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/95",5,5),
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/100",5,4)				
		));
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(goodsvo)));
		
				resultActions
				.andExpect(status().isCreated())
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				;	
	}
	
	/**
	 * 관리자가 상품을 등록하는 테스트 하는 메소드 (실패 케이스 - 상품명 20자 이상)
	 * @throws Exception 예외
	 */
	@Test
	public void testGoodsAdd_Fail() throws Exception{
		testAddSmallCategory_Success();
		
		GoodsVo goodsvo = new GoodsVo();
		
		goodsvo.setName("테스트 상품3테스트 상품3테스트 상품3테스트 상품3");
		goodsvo.setSeillingPrice(15000);
		goodsvo.setDetail("많은 설명");
		goodsvo.setDisplayStatus(GoodsVo.status.y);
		goodsvo.setSeillingStatus(GoodsVo.status.y);
		goodsvo.setManufacturer("제조업자명");
		goodsvo.setSupplier("공급업자명");
		goodsvo.setManufacturingDate("2019-07-19");
		goodsvo.setOrigin("원산지명");
		goodsvo.setSmallcategoryNo(1L);
		
		goodsvo.setGoodsImagesList(Arrays.asList(
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"메인이미지",GoodsImagesVo.status.y),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지1",GoodsImagesVo.status.n),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지2",GoodsImagesVo.status.n),
				new GoodsImagesVo(adminDao.getCurrentInsertGoodsNo()+1L,"테스트이미지3",GoodsImagesVo.status.n)
				));
		
		goodsvo.setGoodsDetailList(Arrays.asList(
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/90",5,5),
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/95",5,5),
				new GoodsDetailVo(adminDao.getCurrentInsertGoodsNo()+1L,"black/100",5,4)				
				));
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(goodsvo)));
		
		resultActions
		.andExpect(status().isBadRequest())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;	
	}
```
