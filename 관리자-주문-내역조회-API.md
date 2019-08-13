
---
관리자 주문 내역조회 API (관리자 주문 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/member)

---

#### ■ request: get

#### ■ params:

-	orderdateStart: 시작 주문날짜 
-	orderdateEnd: 마지막 주문날짜

#### ■ response:

-	성공: 관리자 주문 내역조회 성공 (code:200, result:success,data: 관리자 주문 조회리스트)
-             ※ 관리자 회원조회 리스트
                 - code: 주문코드
                 - regdate : 주문날짜
                 - titleGoodsName : 대표 상품명
                 - orderGoodsCnt : 주문한 상품의 종류갯수
                 - total : 총 금액
                 - memberId : 아이디
                 - memberName: 회원명
                 - orderName: 주문자명
                 - orderTel: 주문자이름
                 - thumbnail : 상품 대표이미지


#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 주문 내역조회")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "orderdateStart", value = "주문 시작날짜", required = true, dataType = "String", defaultValue = ""),
		@ApiImplicitParam(name = "orderdateEnd", value = "주문 마지막날짜", required = true, dataType = "String", defaultValue = ""),		
	})
	@GetMapping("/orderlist")
	public JSONResult adminOrderList(
			@RequestParam String orderdateStart,
			@RequestParam String orderdateEnd
			) {
		List<OrderDTO> result = adminService.getAdminOrderList(orderdateStart,orderdateEnd);
		return result != null ? JSONResult.success("관리자 주문 내역조회 성공", result) 
				: JSONResult.fail("관리자 주문 내역조회 실패");
	}
```

#### ■ TC코드

```java
/**
	 * 관리자 주문 내역조회 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void testAdminOrderList() throws Exception{
		ResultActions resultActions =
				mockMvc
				.perform(get("/api/admin/orderlist")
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