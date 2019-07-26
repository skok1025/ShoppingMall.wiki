
---
장바구니추가 API (비회원) (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/nonmember/add)

---

#### ■ request: post

#### ■ params:

-	basketCode: 장바구니 코드 
-       goodsDetailNo : 장바구니에 등록할 상품상세번호
-       cnt : 장바구니에 등록할 상품갯수

#### ■ response:

-	성공:
        -       case1. 기존에 있는 장바구니 코드를 이용 (code:201, result:success,data: 1)
        -       case2. 기존에 없는 장바구니 코드를 이용 (code:201, result:success,data: 1)

-	실패

	-	case1. 없는 상품상세번호를 넘기는 경우 (code: 500, result:fail, message: 무결성 제약조건 위반)

#### ■ 실제동작코드

```java
	@ApiOperation(value = "장바구니추가 API (비회원)")
	@ApiImplicitParams({
		
		@ApiImplicitParam(name = "basketCode", value = "장바구니코드", required = true, dataType = "String", defaultValue = ""), 
		@ApiImplicitParam(name = "goodsDetailNo", value = "장바구니에 등록할 상품상세번호", required = true, dataType = "Long", defaultValue = ""), 
		@ApiImplicitParam(name = "cnt", value = "장바구니에 등록할 상품갯수", required = true, dataType = "Integer", defaultValue = "1") 
	})
	@PostMapping("/nonmember/add")
	public ResponseEntity<JSONResult> addBasket(@RequestParam String basketCode ,@RequestParam Long goodsDetailNo, @RequestParam Integer cnt) {
		int result = basketService.addNonMemberBasket(basketCode,goodsDetailNo,cnt);
		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("비회원 장바구니 상품등록 완료",result)) 
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("비회원 장바구니 상품등록 실패"));
	}
```

#### ■ TC코드

```java
	/**
	 * 비회원이 상품을 장바구니에 추가하는 테스트 (성공 케이스 - 기존에 있는 장바구니 코드)
	 * @throws Exception 예외
	 */
	@Test
	public void testNonmemberAddBasket_success() throws Exception{
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/basket/nonmember/add")
						.param("basketCode", "c-101")
						.param("goodsDetailNo", "1")
						.param("cnt", "1")
						.contentType(MediaType.APPLICATION_JSON)
						);
		
		
		resultActions
		.andExpect(status().isCreated())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

	/**
	 * 비회원이 상품을 장바구니에 추가하는 테스트 (성공 케이스 - 기존에 없는 장바구니 코드)
	 * @throws Exception 예외
	 */
	@Test
	public void testNonmemberAddBasket_success2() throws Exception{
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/basket/nonmember/add")
						.param("basketCode", "bk-101")
						.param("goodsDetailNo", "1")
						.param("cnt", "1")
						.contentType(MediaType.APPLICATION_JSON)
						);
		
		
		resultActions
		.andExpect(status().isCreated())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

	/**
	 * 비회원이 상품을 장바구니에 추가하는 테스트 (실패 케이스 - 없는 상품번호)
	 * @throws Exception 예외
	 */
	@Test
	public void testNonmemberAddBasket_fail() throws Exception{
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/basket/nonmember/add")
						.param("basketCode", "bk-101")
						.param("goodsDetailNo", "123")
						.param("cnt", "1")
						.contentType(MediaType.APPLICATION_JSON)
						);
		
		
		resultActions
		.andExpect(status().is(500))
		.andDo(print())
		.andExpect(jsonPath("$.result", is("fail")))
		;	
	}
	
	
```
