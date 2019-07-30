
---
관리자 진열 카테고리(기본정보) 
조회 API (관리자 메인진열 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/displaycategory)

---

#### ■ request: get

#### ■ params:


#### ■ response:

-	성공: 관리자 진열 카테고리(기본정보) 조회 성공 (code:200, result:success,data: 진열 카테고리 리스트)
```
- List<MaindisplayCategoryVo> 목록
          - no : 메인진열카테고리 번호
          - name : 메인진열카테고리명
```

)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 진열 카테고리(기본정보) 조회")
	@GetMapping("/displaycategory")
	public JSONResult maindisplayCategoryList() {
		List<MaindisplayCategoryVo> result = adminService.getMaindisplayCategoryList();
		return JSONResult.success("관리자 진열 카테고리(기본정보) 조회 성공", result);
	}

```

#### ■ TC코드

```java

	/**
	 * 관리자 진열 카테고리(기본정보) 조회 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testMaindisplayCategoryList() throws Exception{
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/displaycategory")
						.contentType(MediaType.APPLICATION_JSON));
		
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
```
