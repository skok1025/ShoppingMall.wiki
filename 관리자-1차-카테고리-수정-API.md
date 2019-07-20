
---

관리자 1차 카테고리 수정 API (관리자 카테고리 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/bigcategory)

---

#### ■ request: put

#### ■ params:

-	BigCategoryVo : 관리자가 수정할 1차카테고리 vo

#### ■ response:

-	성공: 관리자 1차 카테고리 수정 성공 (code:200, result:success,data: 관리자가 수정한 1차 카테고리 vo)

-	실패

	-	case1. 카테고리명 10자 이상 (code: 400, result:fail, message: name 에러)
	-	case2. 없는 카테고리번호fmf (x-> 윗옷) 으로 수정하는 경우(code:200, result:fail, message: 관리자 1차 카테고리수정 실패)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 1차 카테고리 수정")
    @ApiImplicitParams({
        @ApiImplicitParam(name = "vo", value = "관리자가 수정할 1차카테고리 vo", required = true, dataType = "Long", defaultValue = "")
    })
    @PutMapping("/bigcategory")
    public ResponseEntity<JSONResult> modifyBigCategory(@RequestBody @Valid BigCategoryVo vo, BindingResult bindresult) {
        if(bindresult.hasErrors()) {
            List<FieldError> list = bindresult.getFieldErrors();
            String errMsg = "";
            for(FieldError err: list) {
                errMsg += err.getField()+"/";
            }
            errMsg += "오류발생";
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
        }
        int result = adminService.modifyBigCatergory(vo);
        return result==1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 1차 카테고리 수정 성공", vo)) : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("관리자 1차 카테고리수정 실패"));
    }

```

#### ■ TC코드

```java
/**
     * 관리자가 1차 카테고리 (상의 -> 윗옷) 으로 수정하는 테스트 메소드 (성공케이스)
     * @throws Exception
     */
    @Test
    public void testModifyBigCategory_Success() throws Exception{
        testAddBigCategory("상의"); // 선행작업 : 1차 카테고리 등록 (상의)

        BigCategoryVo vo = new BigCategoryVo();
        vo.setNo(adminDao.getCurrentInsertBigCategoryNo());
        vo.setName("윗옷");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/admin/bigcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")))
        //.andExpect(jsonPath("$.data", is(1)))
        ;
    }

    /**
     * 관리자가 1차 카테고리 (상의 -> 아름다운상의꼼데가르송) 으로 수정하는 테스트 메소드
     * (실패케이스1 - 카테고리명 10자 이상)
     * @throws Exception 예외
     */
    @Test
    public void testModifyBigCategory_Fail1() throws Exception{
        testAddBigCategory("상의"); // 선행작업 : 1차 카테고리 등록 (상의)

        BigCategoryVo vo = new BigCategoryVo();
        vo.setNo(adminDao.getCurrentInsertBigCategoryNo());
        vo.setName("아름다운상의꼼데가르송");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/admin/bigcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

        resultActions
        .andExpect(status().isBadRequest())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        //.andExpect(jsonPath("$.data", is(1)))
        ;
    }

    /**
     * 관리자가 없는 1차 카테고리 번호를 (x -> 윗옷) 으로 수정하는 테스트 메소드
     *  (실패케이스2)
     * @throws Exception
     */
    @Test
    public void testModifyBigCategory_Fail2() throws Exception{
        testAddBigCategory("상의"); // 선행작업 : 1차 카테고리 등록 (상의)

        BigCategoryVo vo = new BigCategoryVo();
        vo.setNo(1000L);// 1000번의 상품번호는 없음
        vo.setName("윗옷");

        ResultActions resultActions =
                mockMvc
                .perform(put("/api/admin/bigcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

        resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")))
        //.andExpect(jsonPath("$.data", is(1)))
        ;
    }
```
