
---

관리자 회원 정보 삭제 API
-------------------------------

### (/api/admin/member)

---

#### ■ request: delete

#### ■ params:

-	memberNo: 삭제할 회원번호

#### ■ response:

-	성공: 관리자 회원정보 삭제 성공 (code:200, result:success,data: 1)



#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 회원 정보 삭제")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "memberNo", value = "삭제할 회원번호", required = true, dataType = "Long", defaultValue = "") })
	@DeleteMapping("/member")
	public JSONResult removeMemberInfo(@RequestBody Long memberNo) {
		int result = adminService.removeMemberInfo(memberNo);
		return result == 1 ? JSONResult.success("관리자 회원 정보 삭제 성공", result) : JSONResult.fail("관리자 회원 정보 삭제 실패");
	}
```

#### ■ TC코드

```java
/**
	 * 관리자가 회원정보를 삭제하는 테스트 (성공케이스)
	 * @throws Exception 예외
	 */
	@Test
	public void testRemoveMemberInfo() throws Exception {
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/admin/member").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(4)));
		
		resultActions
		.andExpect(status().isOk())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
