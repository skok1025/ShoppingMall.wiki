---

회원비밀번호 수정 API (회원계정 (Customer-Controller) API)
-----------------------

### (/api/customer/account/pw)

#### ■ request: put

#### ■ params:

-	memberVo= 회원번호,회원 기존 비밀번호,회원 새로운 비밀번호, 회원 새로운 비밀번호 확인 포함 Vo

#### ■ response:

-	성공: 회원비밀번호 수정 완료 (code:200,result: success, data: 1)

-	실패

	-	case1. 기존 비밀번호가 틀린경우 (code: 200, result: fail, nmessage: 회원비번수정 실패)
	-	case2. 입력 필드 형식오류 (code: 200, result: fail, message: 회원비번수정 실패)

#### ■ 실제동작코드

```java
/**
     * 회원비밀번호 수정하는 메소드
     *
     * @param memberVo 회원번호,회원 기존 비밀번호,회원 새로운 비밀번호, 회원 새로운 비밀번호 확인 포함 MemberVo
     * @return 응답
     */
    @ApiOperation(value = "회원정보수정 (계정 정보 수정)")
    @ApiImplicitParams({
    @ApiImplicitParam(name = "memberVo", value = "회원번호,회원 기존 비밀번호,회원 새로운 비밀번호, 회원 새로운 비밀번호 확인 포함 MemberVo", required = true, dataType = "MemberVo", defaultValue = "")})
    @PutMapping("/account/pw")
    public ResponseEntity<JSONResult> modifyAccountPassword(
            @RequestBody MemberVo memberVo) {


        Validator validator = Validation.buildDefaultValidatorFactory().getValidator();

        Set<ConstraintViolation<MemberVo>> validatorResults = validator.validateProperty(memberVo, "password");

        if (validatorResults.isEmpty() == false) {
            for (ConstraintViolation<MemberVo> validatorResult : validatorResults) {
                String message = validatorResult.getMessage();
                //String message = messageSource.getMessage("Email.userVo.email", null, LocaleContextHolder.getLocale());
                JSONResult result = JSONResult.fail(message);

                return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(result);
            }

        }

        int result = customerService.modifyAccountPw(memberVo);
        return result == 1 ?
                ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원비번수정 완료", result))
                : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("회원비번수정 실패"));
    }

```

#### ■ TC코드

```java
/**
     * 회원정보 수정(pw)을 테스트 하는 메소드 (실패케이스 - 기존 비밀번호가 아닌경우)
     * @throws Exception 예외
     */
    @Test
    public void j_testModifyAccountPw_Fail()  throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        // 수정할 회원번호
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        vo.setNo(1L);

        vo.setPassword("1233424"); // 비번 : 1234
        vo.setNewPw("12345");
        vo.setConfirmPw("12345");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/customer/account/pw").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isOk())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("fail")))
                .andExpect(jsonPath("$.message", is("회원비번수정 실패")))
                .andExpect(jsonPath("$.data", not(is(1))))
                ;

    }

    /**
     * 회원정보 수정(pw)을 테스트 하는 메소드 (성공케이스)
     * @throws Exception 예외
     */
    @Test
    public void k_testModifyAccountPw_Success()  throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();


        // 수정할 회원번호
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        //vo.setNo(1L);

        vo.setPassword("1234");
        vo.setNewPw("12345");
        vo.setConfirmPw("12345");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/customer/account/pw").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isOk())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("success")))
                .andExpect(jsonPath("$.message", is("회원비번수정 완료")))
                .andExpect(jsonPath("$.data", is(1)))
                ;

    }
```
