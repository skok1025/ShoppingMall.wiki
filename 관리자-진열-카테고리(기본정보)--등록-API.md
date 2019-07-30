
---
관리자 진열 카테고리(기본정보) 
등록 API (관리자 메인진열 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/displaycategory)

---

#### ■ request: post

#### ■ params:

-	mainDisplayName : 추가할 진열 카테고리명

#### ■ response:

-	성공: 관리자 진열 카테고리(기본정보) 등록 성공 (code:200, result:success,data: 1)

)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 진열 카테고리(기본정보) 등록")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "mainDisplayName", value = "추가할 진열 카테고리명", required = true, dataType = "String", defaultValue = "") })
	@PostMapping("/displaycategory")
	public JSONResult addMaindisplayCategory(
			String mainDisplayName
			) {
		int result = adminService.addMaindisplayCategory(mainDisplayName);
		return result >= 1 ? JSONResult.success("관리자 진열 카테고리(기본정보) 등록 성공", result) 
				: JSONResult.fail("관리자 진열 카테고리(기본정보) 등록 실패");
	}
	

```

#### ■ TC코드

```java
/**
	 * 관리자 진열 카테고리(기본정보) 등록 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testAddMaindisplayCategory() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/admin/displaycategory")
						.param("mainDisplayName", "신상품")
						.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
```
