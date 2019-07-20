
---

2 회원정보수정 API (회원계정 (Customer-Controller) API)
------------------

### (/api/customer/account)

#### ■ request: put

#### ■ params:

-	memberVo= 회원정보 수정한 Vo

#### ■ response:

-	성공: 회원수정 완료 (code:200,result:success ,data: 1)

-	실패

	-	case1. 수정한 이메일형식오류 (code: 400, result:fail)
	-	case2. 수정한 이름형식오류, 이름 2자~10자 이내 (code: 400)
	-	case3. 없는 아이디 정보수정 시도 (message: '회원정보수정 실패',code: 200)

#### ■ 실제동작코드

```java
/**
     * 회원정보수정하는 메소드
     *
     * @param memberVo 회원정보수정 vo
     * @return 응답
     */
    @ApiOperation(value = "회원정보수정 (계정 정보 수정)")
    @ApiImplicitParams({
            @ApiImplicitParam(name = "memberVo", value = "회원정보 수정한 MemberVo", required = true, dataType = "MemberVo", defaultValue = "") })
    @PutMapping("/account")
    public ResponseEntity<JSONResult> modifyAccount(@RequestBody MemberVo memberVo) {

        Validator validator = Validation.buildDefaultValidatorFactory().getValidator();

        Set<ConstraintViolation<MemberVo>> validatorResults = validator.validateProperty(memberVo, "name");

        if (validatorResults.isEmpty() == false) {
            for (ConstraintViolation<MemberVo> validatorResult : validatorResults) {
                String message = validatorResult.getMessage();
                //String message = messageSource.getMessage("Email.userVo.email", null, LocaleContextHolder.getLocale());
                JSONResult result = JSONResult.fail(message);

                return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(result);
            }

        }

        validatorResults = validator.validateProperty(memberVo, "email");

        if (validatorResults.isEmpty() == false) {
            for (ConstraintViolation<MemberVo> validatorResult : validatorResults) {
                String message = validatorResult.getMessage();
                //String message = messageSource.getMessage("Email.userVo.email", null, LocaleContextHolder.getLocale());
                JSONResult result = JSONResult.fail(message);

                return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(result);
            }

        }

        int result = customerService.modifyAccount(memberVo);
        return result == 1 ?
                ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원정보수정 완료", result))
                : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("회원정보수정 실패"));
    }
```

#### ■ TC코드

```java
/**
     * 회원정보 수정을 테스트 하는 메소드 (실패케이스1- 이름이 2자 이하)
     * @throws Exception 예외
     */
    @Test
    public void g_testModifyAccount_Fail_Name() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        // 수정할 회원번호
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        vo.setNo(1L);
        // 수정내용
        vo.setName("김");
        vo.setAddress("서울시 성동구 성수동 2가");
        vo.setBirthDate("1993-10-25");
        vo.setGender("f");
        vo.setPassword("1234");
        vo.setEmail("skok1025@naver.com");
        vo.setTel("01068669202");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/customer/account").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isBadRequest())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("fail")))
                ;   
    }
    /**
     * 회원정보 수정을 테스트 하는 메소드 (실패케이스2- 이메일 형식 오류)
     * @throws Exception 예외
     */
    @Test
    public void h_testModifyAccount_Fail_Email() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        // 수정할 회원번호
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        vo.setNo(1L);
        // 수정내용
        vo.setName("김석현");
        vo.setAddress("서울시 성동구 성수동 2가");
        vo.setBirthDate("1993-10-25");
        vo.setGender("f");
        vo.setPassword("1234");
        vo.setEmail("skok102naver.com");
        vo.setTel("01068669202");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/customer/account").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


        resultActions
        .andExpect(status().isBadRequest())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        ;   
    }
    /**
     * 회원정보 수정을 테스트 하는 메소드 (성공케이스)
     * @throws Exception 예외
     */
    @Test
    public void i_testModifyAccount_Success() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();

        // 수정할 회원번호
        vo.setNo(customerDao.getCurrentInsertNo()); // 회원가입한 회원번호를 가져올 필요성 !!!
        //vo.setNo(1L); // 회원가입한 회원번호를 가져올 필요성 !!!
        // 수정내용
        vo.setName("김석현");
        vo.setAddress("서울시 성동구 성수동 2가");
        vo.setBirthDate("1993-10-25");
        vo.setGender("f");
        vo.setPassword("1234");
        vo.setEmail("skok1025@naver.com");
        vo.setTel("01068669202");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/customer/account").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isOk())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("success")))
                .andExpect(jsonPath("$.message", is("회원정보수정 완료")))
                .andExpect(jsonPath("$.data", is(1)))
                ;   
    }

```
