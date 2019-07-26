
---
관리자 회원 정보 조회 API (관리자 회원 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/member)

---

#### ■ request: get

#### ■ params:

-	id: 검색 아이디
-	orderdateStart: 시작 주문날짜 
-	orderdateEnd: 마지막 주문날짜

#### ■ response:

-	성공: 관리자 회원정보 조회 성공 (code:200, result:success,data: 관리자 회원정보 조회리스트)
-             ※ 관리자 회원조회 리스트
                 - no : 회원번호
                 - name : 회원명
                 - address : 주소
                 - birthDate : 생일
                 - gender : 성별
                 - id : 아이디
                 - email: 이메일
                 - tel: 연락처
                 - regdate: 가입일
                 - currentOrderDate: 최근 주문 날짜

- case1 : 회원 아이디 검색필터 적용
- case2 : 회원 주문날짜 검색필터 적용
- case3 : 회원 아이디, 주문날짜 검색필터 적용

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 회원정보 조회")

	@GetMapping("/member")
	public ResponseEntity<JSONResult> getMemberList(
			@RequestParam String id, 
			@RequestParam String orderdateStart,
			@RequestParam String orderdateEnd) {

			List<MemberVo> memberList = adminService.getMemberList(id,orderdateStart, orderdateEnd);

		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 회원정보 조회 성공", memberList));

	}

```

#### ■ TC코드

```java
/**
	 * 관리자 회원정보 조회 테스트 메소드 (성공케이스1 - 검색필터 적용 x)
	 * @throws Exception
	 */
	@Test
	public void testGetMemberlist_success1() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/member")
						.param("id", "")
						.param("orderdateStart", "")
						.param("orderdateEnd", "")
						.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
	
	/**
	 * 관리자 회원정보 조회 테스트 메소드 (성공케이스2 - 검색필터 적용 id)
	 * @throws Exception
	 */
	@Test
	public void testGetMemberlist_success2() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/member")
						.param("id", "skok1025")
						.param("orderdateStart", "")
						.param("orderdateEnd", "")
						.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}
	/**
	 * 관리자 회원정보 조회 테스트 메소드 (성공케이스3 - 검색필터 적용 주문날짜)
	 * @throws Exception
	 */
	@Test
	public void testGetMemberlist_success3() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/member")
						.param("id", "")
						.param("orderdateStart", "2019-07-25")
						.param("orderdateEnd", "2019-07-26")
						.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		;	
	}	
	

```