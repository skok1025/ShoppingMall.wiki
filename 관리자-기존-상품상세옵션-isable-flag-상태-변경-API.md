
---
관리자 기존 상품상세옵션 isable flag 상태 변경 API (관리자 상품 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/goods/option)

---

#### ■ request: put

#### ■ params:
   - goodsNo: 상세 옵션값을 초기화할 상품번호
  


#### ■ response:

-	성공: 관리자 기존 상품상세옵션 isable flag 상태 변경 성공 (code:200, result:success,data: 초기화된 상품상세옵션 수)


)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 기존 상품상세옵션 isable flag 상태 변경")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "goodsNo", value = "옵션값을 초기화할  상품번호", required = true, dataType = "Long", defaultValue = "") })
	@PutMapping("/goods/option")
	public JSONResult modifyOptionDisable(
				Long goodsNo
			) {
		int result = adminService.modifyOptionDisable(goodsNo);
		return result >= 1 ? JSONResult.success("관리자 기존 상품상세옵션 isable flag 상태 변경 성공", result) 
				: JSONResult.fail("관리자 기존 상품상세옵션 isable flag 상태 변경 실패");
	}
	
```

#### ■ TC코드

```java
/**
	 * 관리자 기존 상품상세옵션 isable flag 상태 변경 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyOptionDisable() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/admin/goods/option")
						.param("goodsNo", "2")
						.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
