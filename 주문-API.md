
---
주문 API (주문
(Order-Controller) API)
------------------------------

### (/api/order)

---

#### ■ request: post

#### ■ params:

-	OrderVo: 고객이 주문한 orderVo 

#### ■ response:

-	성공: 고객 주문등록 성공 (code:201, result:success,data: 등록된 주문 vo -> change 1)

-	실패

	-	case1. 없는 멤버번호로 주문등록을 시도 (Error updating database)

#### ■ 실제동작코드

```java
@ApiOperation(value = "주문")
	@ApiImplicitParams({
			@ApiImplicitParam(name = "ordervo", value = "고객이 주문한 orderVo", required = true, dataType = "OrderVo", defaultValue = "") })
	@PostMapping("/")
	public ResponseEntity<JSONResult> addOrder(@RequestBody @Valid OrderVo ordervo,BindingResult bindresult) {
		// 유효성 검사 실패시
		if (bindresult.hasErrors()) {
			List<FieldError> list = bindresult.getFieldErrors();
			String errMsg = "";
			for (FieldError err : list) {
				errMsg += err.getField() +"-"+err.getDefaultMessage()+"/";
			}
			errMsg += "오류발생";
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
		}

		int result = orderService.addOrder(ordervo);
		// int result = 1;

		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("고객 주문등록 성공", ordervo))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("고객 주문등록 실패"));
	}
```

#### ■ TC코드

```java
/**
	 * 고객이 주문을 등록하는 테스트메소드 (성공케이스) 
	 * @throws Exception 예외
	 */
	@Test
	public void testAddOrder_Success() throws Exception{
		
		OrderVo vo = new OrderVo();
		
		vo.setCode("20190722-00004");
		vo.setMemberNo(1L);
		vo.setOrderName("김석현");
		vo.setOrderTel("01068669202");
		vo.setPassword("1234");
		vo.setPaymentStatus(paymentStatus.y);
		vo.setOrderStatus(orderStatus.배송대기);
		vo.setPaymentWay("카드");
		vo.setReceiverName("김은완");
		vo.setReceiverTel1("01068669202");
		vo.setReceiverTel2("01068669202");
		vo.setReceiverPostcode("152-123");
		vo.setReceiverAddress("서울시 성동구 성수이로 137 110동 1502호");
		vo.setMessage("배송중 메세지");
		
		vo.setOrderGoodsList(Arrays.asList(
				new OrderGoodsVo(1L, 1, status.배송대기, 15000),
				new OrderGoodsVo(2L, 3, status.배송대기, 45000)
				));
		
		
		
		ResultActions resultActions =
				mockMvc
				.perform(post("/api/order/").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
		
		resultActions
		.andExpect(status().isCreated())
		.andDo(print())
		.andExpect(jsonPath("$.result", is("success")))
		//.andExpect(jsonPath("$.data", is(1)))
		;	
	}
```
