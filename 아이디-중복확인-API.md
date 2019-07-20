
---

아이디 중복확인 API (회원계정 (Customer-Controller) API)
---------------------

### (/api/customer/checkId)

---

#### ■ request: get

#### ■ params:

-	id : 중복체크를 할 아이디

#### ■ response:

-	성공: 사용가능한 아이디 (code:200, result:success,data: 1)

-	실패

	-	case1. 중복된 아이디 (code: 200, result:fail, message: 중복된 아이디입니다.)

#### ■ 실제동작코드

```java
/**
 * 아이디 중복체크하는 메소드
 *
 * @param id 중복체크를 할 아이디
 * @return 응답
 */
@ApiOperation(value = "아이디 중복 체크")
@ApiImplicitParams({
    @ApiImplicitParam(name = "id", value = "중복체크를 할 아이디", required = true, dataType = "String", defaultValue = "") })
@GetMapping("/checkId")
public ResponseEntity<JSONResult> CheckId(String id) {
  int count = customerService.getIdCount(id);
  return count == 0 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("사용가능한 아이디입니다.", count))
      : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("중복된 아이디입니다."));
}

```

#### ■ TC코드

```java
/**
     * 존재하는 아이디('skok1025')의 아이디(사용불가)를 체크하는 테스트
     * @throws Exception 예외
     */
    @Test
    public void e_testCheckExistingId() throws Exception {
        a_testJoinSuccess(); // 선행작업: 회원가입

        ResultActions resultActions =
        mockMvc
        .perform(get("/api/customer/checkId?id={id}","skok1025")).andExpect(status().isOk());

        resultActions
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        .andExpect(jsonPath("$.data", not(is(0))));
    }

    /**
     * 존재하지 않는 아이디('test')의 아이디(사용가능)를 체크하는 테스트
     * @throws Exception 예외
     */
    @Test
    public void f_testCheckNotExistingId() throws Exception {
        a_testJoinSuccess(); // 선행작업: 회원가입 skok1025

        ResultActions resultActions =
        mockMvc
        .perform(get("/api/customer/checkId?id={id}","test")).andExpect(status().isOk());

        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", is(0)));
    }

```
