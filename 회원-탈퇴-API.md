
---

회원탈퇴 API (회원계정 (Customer-Controller) API)
--------------

### (/api/customer/account)

#### ■ request: delete

#### ■ params:

-	memberVo= 비밀번호를 포함한 Vo

#### ■ response:

-	성공: 회원탈퇴 성공 (code:200, result:success ,data: 1)

-	실패

	-	case1. 입력된 비밀번호가 사용자 비밀번호와 다른경우 (code: 200, result: fail, message:회원탈퇴 실패)

#### ■ 실제동작코드

```java
/**
     * 계정을 삭제하는 메소드
     *
     * @param memberVo 삭제할 회원번호, 비밀번호를 담은 VO
     * @return 응답
     */
    @ApiOperation(value = "회원탈퇴(계정정보 삭제)")
    @ApiImplicitParams({
            @ApiImplicitParam(name = "memberVo", value = "비밀번호를 포함한 MemberVo", required = true, dataType = "MemberVo", defaultValue = "") })
    @DeleteMapping("/account")
    public JSONResult removeAccount(@RequestBody MemberVo memberVo) {
        int result = customerService.removeAccount(memberVo);
        return result != 0 ? JSONResult.success("회원탈퇴 성공", result) : JSONResult.fail("회원탈퇴 실패");
    }
```

#### ■ TC코드

```java
/**
     * 계정삭제 실패 테스트 (실패케이스)
     * @throws Exception 예외
     */
    @Test
    public void l_testRemoveAccountFail() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        //vo.setNo(1L);
        vo.setPassword("124"); // 사용자입력
        // 실제 비밀번호 : 1234

        ResultActions resultActions =
                mockMvc
                .perform(delete("/api/customer/account").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        .andExpect(jsonPath("$.data", not(is(1))))
        ;       
    }

    /**
     * 계정삭제 성공 테스트 (성공케이스)
     * @throws Exception 예외
     */
    @Test

    public void m_testRemoveAccountSuccess() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        //vo.setNo(1L);
        vo.setPassword("1234"); // 사용자입력
                                // 실제 비밀번호 : 1234

        ResultActions resultActions =
                mockMvc
                .perform(delete("/api/customer/account").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isOk())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("success")))
                .andExpect(jsonPath("$.data", is(1)))
                ;       
    }

```
