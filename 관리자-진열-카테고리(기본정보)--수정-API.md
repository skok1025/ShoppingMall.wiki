
---
관리자 진열 카테고리(기본정보) 
수정 API (관리자 메인진열 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/displaycategory)

---

#### ■ request: put

#### ■ params:
   - maindisplayNo : 수정할 진열 카테고리번호
   - mainDisplayName : 수정한 진열 카테고리명


#### ■ response:

-	성공: 관리자 진열 카테고리(기본정보) 수정 성공 (code:200, result:success,data: 1)


)

#### ■ 실제동작코드

```java
	@ApiOperation(value = "관리자 진열 카테고리(기본정보) 수정")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "maindisplayNo", value = "수정할 진열 카테고리번호", required = true, dataType = "Long", defaultValue = ""),
		@ApiImplicitParam(name = "mainDisplayName", value = "수정한 진열 카테고리명", required = true, dataType = "String", defaultValue = "") })
	@PutMapping("/displaycategory")
	public JSONResult modifyMaindisplayCategory(
			Long maindisplayNo,
			String mainDisplayName
			) {
		int result = adminService.modifyMaindisplayCategory(maindisplayNo,mainDisplayName);
		return result >= 1 ? JSONResult.success("관리자 진열 카테고리(기본정보) 수정 성공", result) 
				: JSONResult.fail("관리자 진열 카테고리(기본정보) 수정 실패");
	}
```

#### ■ TC코드

```java
/**
	 * 관리자 진열 카테고리(기본정보) 수정 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testModifyMaindisplayCategory() throws Exception{
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(put("/api/admin/displaycategory")
						.param("maindisplayNo", "1")
						.param("mainDisplayName", "new Item")
						.contentType(MediaType.APPLICATION_JSON));
		
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
	

```
