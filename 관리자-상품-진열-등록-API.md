
---
관리자 상품 진열 등록 API (관리자 메인진열 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/maindisplay)

---

#### ■ request: post

#### ■ params:
   - goodsNo: 메인 진열 카테고리에 추가할 상품번호
   - maindisplayCategoryNo: 메인 진열 카테고리번호
 


#### ■ response:

-	성공: 관리자 상품 메인진열 등록 성공 (code:200, result:success,data: 1)


)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 상품 메인진열  등록")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "goodsNo", value = "메인 진열 카테고리에 추가할 상품번호", required = true, dataType = "Long", defaultValue = "") ,
		@ApiImplicitParam(name = "maindisplayCategoryNo", value = "메인 진열 카테고리번호", required = true, dataType = "Long", defaultValue = "") 		
	})
	@PostMapping("/maindisplay")
	public JSONResult addMaindisplay(
			Long goodsNo,
			Long maindisplayCategoryNo
			) {
		int result = adminService.addMaindisplay(goodsNo,maindisplayCategoryNo);
		return result >= 1 ? JSONResult.success("관리자 상품 메인진열 등록 성공", result) 
				: JSONResult.fail("관리자 상품 메인진열 등록 실패");
	}
```

#### ■ TC코드

```java
@Test
	public void testAddMaindisplay() throws Exception{
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/admin/maindisplay")
						.param("goodsNo", "1")
						.param("maindisplayCategoryNo", "2")
						.contentType(MediaType.APPLICATION_JSON));
		
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
