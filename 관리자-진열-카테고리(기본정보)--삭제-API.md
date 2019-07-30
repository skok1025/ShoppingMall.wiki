
---
관리자 진열 카테고리(기본정보) 
수정 API (관리자 메인진열 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/displaycategory)

---

#### ■ request: delete

#### ■ params:
   - no : 삭제할 진열 카테고리번호


#### ■ response:

-	성공: 관리자 진열 카테고리(기본정보) 삭제 성공 (code:200, result:success,data: 1)


)

#### ■ 실제동작코드

```java
	@ApiOperation(value = "관리자 진열 카테고리(기본정보) 삭제")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "NO", value = "삭제할 진열 카테고리번호", required = true, dataType = "Long", defaultValue = "") })
	@DeleteMapping("/displaycategory")
	public JSONResult deleteMaindisplayCategory(Long no) {
		int result = adminService.DeleteMaindisplayCategory(no);
		return result == 1 ? JSONResult.success("관리자 진열 카테고리(기본정보) 삭제 성공", result) 
				: JSONResult.fail("관리자 진열 카테고리(기본정보) 삭제 실패");
	}	
```

#### ■ TC코드

```java
/**
	 * 관리자 진열 카테고리(기본정보) 삭제 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testDeleteMaindisplayCategory() throws Exception{
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(delete("/api/admin/displaycategory")
						.param("no", "2")
						.contentType(MediaType.APPLICATION_JSON));
		
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}

```
