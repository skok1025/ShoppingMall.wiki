
---

관리자 상품 삭제 API
-------------------------------

### (/api/admin/goods)

---

#### ■ request: delete

#### ■ params:

-	goodsNo:관리자가 삭제할 상품번호

#### ■ response:

-	성공: 관리자 상품삭제 성공 (code:200, result:success,data: 1)



#### ■ 실제동작코드

```java
	/**
	 * 관리자 상품삭제 메소드
	 * 
	 * @param goodsNo 관리자가 삭제할 상품번호
	 * @return 응답
	 */
	@ApiOperation(value = "관리자 상품삭제")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "goodsNo", value = "관리자가 삭제할 상품번호", required = true, dataType = "Long", defaultValue = "") })
	@DeleteMapping("/goods")
	public ResponseEntity<JSONResult> removeGoodsInfo(@RequestBody Long goodsNo) {

		int result = adminService.removeGoodsInfo(goodsNo);
		return result == 1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 상품삭제 성공", result))
				: ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(JSONResult.fail("관리자 상품삭제 실패"));
	}
```

#### ■ TC코드

```java
/**
	 * 관리자가 상품을 삭제하는 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testRemoveGoodsInfo() throws Exception {
		testGoodsAdd_Success();
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/admin/goods").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(1L)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
