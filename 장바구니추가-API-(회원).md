
---
장바구니추가 API (장바구니
(Basket-Controller) API)
------------------------------

### (/api/basket/member/add)

---

#### ■ request: post

#### ■ params:

-	memberNo : 장바구니 추가를 하는 멤버번호 
-       goodsDetailNo : 장바구니에 등록할 상품상세번호
-       cnt : 장바구니에 등록할 상품갯수

#### ■ response:

-	성공: 회원 장바구니 상품등록 완료 (code:201, result:success,data: 1)

-	실패

	-	case1. 없는 회원번호를 넘기는 경우 (code: 500, result:fail, message: 무결성 제약조건 위반)

#### ■ 실제동작코드

```java
@ApiOperation(value = "장바구니추가 API (회원)")
	@ApiImplicitParams({
		
		@ApiImplicitParam(name = "memberNo", value = "회원번호", required = true, dataType = "Long", defaultValue = ""), 
		@ApiImplicitParam(name = "goodsDetailNo", value = "장바구니에 등록할 상품상세번호", required = true, dataType = "Long", defaultValue = ""), 
		@ApiImplicitParam(name = "cnt", value = "장바구니에 등록할 상품갯수", required = true, dataType = "Integer", defaultValue = "1") 
		})
	@PostMapping("/member/add")
	public ResponseEntity<JSONResult> addBasket(@RequestParam Long memberNo ,@RequestParam Long goodsDetailNo, @RequestParam Integer cnt) {
		int result = basketService.addMemberBasket(memberNo,goodsDetailNo,cnt);
		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("회원 장바구니 상품등록 완료",result)) 
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("회원 장바구니 상품등록 실패"));
	}
```

#### ■ TC코드

```java
/**
	 * 회원이 상품을 장바구니에 추가하는 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testAddBasket_success() throws Exception{
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/basket/member/add")
						.param("memberNo", "1")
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
	 * 회원이 상품을 장바구니에 추가하는 테스트 (실패케이스 - 없는 회원번호)
	 * @throws Exception 예외
	 */
	@Test
	public void testAddBasket_fail() throws Exception{
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/basket/member/add")
						.param("memberNo", "100")
						.param("goodsDetailNo", "1")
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
