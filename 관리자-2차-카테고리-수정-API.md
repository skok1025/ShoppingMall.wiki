
---

11 관리자 2차 카테고리 수정 API
-------------------------------

### (/api/admin/smallcategory)

---

#### ■ request: put

#### ■ params:

-	SmallCategoryVo : 관리자가 수정할 2차 카테고리 vo

#### ■ response:

-	성공: 관리자 2차 카테고리 수정 성공 (code:200, result:success,data: 수정한 2차 카테고리 vo)

-	실패

	-	case1. 카테고리명 10자 이상 (code: 400, result:fail, message: name 에러)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 2차 카테고리 수정")
@ApiImplicitParams({
    @ApiImplicitParam(name = "vo", value = "관리자가 수정할 2차카테고리 vo", required = true, dataType = "SmallCategoryVo", defaultValue = "")
})
@PutMapping("/smallcategory")
public ResponseEntity<JSONResult> modifySmallCategory(@RequestBody @Valid SmallCategoryVo vo,BindingResult bindresult) {
    if(bindresult.hasErrors()) {
        List<FieldError> list = bindresult.getFieldErrors();
        String errMsg = "";
        for(FieldError err: list) {
            errMsg += err.getDefaultMessage()+"/";
        }
        errMsg += "오류발생";
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
    }
    int result = adminService.modifySmallCatergory(vo);
    return result==1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 2차 카테고리 수정 성공", vo))
            : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("관리자 2차 카테고리수정 실패"));
}


```

#### ■ TC코드

```java

/**
 * 관리자가 2차 카테고리 (반팔 -> 칠부팔) 으로 수정하는 테스트 메소드 (성공케이스)
 * @throws Exception 예외
 */
@Test
public void testModifySmallCategory_Success() throws Exception{
    testAddSmallCategory("상의",Arrays.asList("반팔")); // 선행작업 : 2차 카테고리 등록 (반팔)

    SmallCategoryVo vo = new SmallCategoryVo();
    vo.setNo(adminDao.getCurrentInsertSmallCategoryNo());
    vo.setName("칠부팔");

    ResultActions resultActions =
            mockMvc
            .perform(put("/api/admin/smallcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

    resultActions
    .andExpect(status().isOk())
    .andDo(print())
    .andExpect(jsonPath("$.result", is("success")))
    //.andExpect(jsonPath("$.data", is(1)))
    ;
}

/**
 * 관리자가 2차 카테고리 (반팔 -> 아름다운꼼데가르송칠부팔) 으로 수정하는 테스트 메소드 (실패케이스 - 카테고리명 10자 이상 )
 * @throws Exception 예외
 */
@Test
public void testModifySmallCategory_Fail() throws Exception{
    testAddSmallCategory("상의",Arrays.asList("반팔")); // 선행작업 : 2차 카테고리 등록 (반팔)

    SmallCategoryVo vo = new SmallCategoryVo();
    vo.setNo(adminDao.getCurrentInsertSmallCategoryNo());
    vo.setName("아름다운꼼데가르송칠부팔");

    ResultActions resultActions =
            mockMvc
            .perform(put("/api/admin/smallcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

    resultActions
    .andExpect(status().isBadRequest())
    .andDo(print())
    .andExpect(jsonPath("$.result", is("fail")))
    //.andExpect(jsonPath("$.data", is(1)))
    ;
}

```
