
---

로그인 API (회원계정 (Customer-Controller) API)
------------

### (/api/customer/auth)

#### ■ request: post

#### ■ params:

-	memberVo= 로그인 정보를 담은 정보 Vo

#### ■ response:

-	성공: 로그인 성공 (code:200,result:success ,data: authUser(유저정보))

-	실패

	-	case1. 로그인 아이디의 비밀번호가 틀린경우 (code: 200, result:fail, message: 로그인 실패)

	-	case2. 존재하지 않는 아이디를 입력한 경우 (code: 200, result:fail, message: 로그인 실패)

#### ■ 실제동작코드

```java

    /**
     * 로그인하는 메소드
     *
     * @param membervo 로그인 정보를 담은 membervo (id, password)
     * @return 응답
     */
    @ApiOperation(value = "로그인")
    @ApiImplicitParams({
            @ApiImplicitParam(name = "membervo", value = "로그인 정보를 담은 membervo", required = true, dataType = "MemberVo", defaultValue = "") })
    @PostMapping("/auth")
    public ResponseEntity<JSONResult> checkAuth(@RequestBody MemberVo membervo) {
        MemberVo authUser = customerService.getAuthUser(membervo);

        Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
        Set<ConstraintViolation<MemberVo>> validatorResults = validator.validateProperty(membervo, "id");

        if (!validatorResults.isEmpty()) {
            for (ConstraintViolation<MemberVo> validatorResult : validatorResults) {
                return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                        .body(JSONResult.fail(validatorResult.getMessage()));
            }
        }

        return authUser != null ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("로그인 성공", authUser))
                : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("로그인 실패"));
    }

```

#### ■ TC코드

```java

    /**
     * 로그인 인증처리 테스트 (실패케이스1- 비밀번호 오류)
     * @throws Exception 예외
     */
    @Test
    public void c_testCheckAuthFailPw() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();

        vo.setId("skok1025");  // 사용자 입력
        vo.setPassword("123");

        ResultActions resultActions =
                mockMvc
                .perform(post("/api/customer/auth").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        ;       
    }

    /**
     * 로그인 인증처리 테스트 (실패케이스2- 존재하지 않는 아이디)
     * @throws Exception 예외
     */
    @Test
    public void c_testCheckAuthFailId() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        vo.setId("skok102");  // 사용자 입력
        vo.setPassword("123");

        ResultActions resultActions =
                mockMvc
                .perform(post("/api/customer/auth").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        ;       
    }

    /**
     * 로그인 인증처리 테스트 (성공케이스)
     * @throws Exception 예외
     */
    @Test
    public void d_testCheckAuthSuccess() throws Exception{
        a_testJoinSuccess(); // 선행작업: 회원가입

        MemberVo vo = new MemberVo();
        vo.setId("skok1025");  // 사용자 입력
        vo.setPassword("1234");

        ResultActions resultActions =
                mockMvc
                .perform(post("/api/customer/auth").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));


                resultActions
                .andExpect(status().isOk())
                .andDo(print())
                .andExpect(jsonPath("$.result", is("success")))
                .andExpect(jsonPath("$.data.id", is(vo.getId())))
                ;       
    }
```
