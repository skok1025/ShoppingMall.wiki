
---

관리자 2차 카테고리 등록 API (관리자 카테고리 관리
(Admin-Controller) API)
-------------------------------

### (/api/admin/smallcategory)

---

#### ■ request: post

#### ■ params:

-	SmallCategoryVo : 관리자가 등록할 2차카테고리 vo

#### ■ response:

-	성공: 관리자 2차 카테고리 등록 성공 (code:201, result:success,data: 관리자가 등록한 2차카테고리 vo)

-	실패

	-	case1. 카테고리명 10자 이상 (code: 400, result:fail, message: name 에러)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 2차 카테고리 등록")
    @ApiImplicitParams({
            @ApiImplicitParam(name = "vo", value = "관리자가 등록할 2차카테고리 vo", required = true, dataType = "SmallCategoryVo", defaultValue = "")
    })
    @PostMapping("/smallcategory")
    public ResponseEntity<JSONResult> addSmallCategory(@RequestBody @Valid SmallCategoryVo vo, BindingResult bindresult) {
        if(bindresult.hasErrors()) {
            List<FieldError> list = bindresult.getFieldErrors();
            String errMsg = "";
            for(FieldError err: list) {
                errMsg += err.getField()+"/";
            }
            errMsg += "오류발생";
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
        }

        int result = adminService.addSmallCatergory(vo);
        return result==1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("관리자 2차 카테고리 등록 성공", vo))
                : ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(JSONResult.fail("관리자 2차 카테고리등록 실패"));
    }


```

#### ■ TC코드

```java
/**
 * 관리자가 2차 카테고리 (반팔)를 등록하는 테스트메소드 (성공케이스)
 * @throws Exception 예외
 */
@Test
public void testAddSmallCategory_Success() throws Exception{
    testAddBigCategory("상의");

    SmallCategoryVo vo = new SmallCategoryVo();
    vo.setName("반팔");
    vo.setBigcategoryNo(adminDao.getCurrentInsertBigCategoryNo());

    ResultActions resultActions =
            mockMvc
            .perform(post("/api/admin/smallcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

    resultActions
    .andExpect(status().isCreated())
    .andDo(print())
    .andExpect(jsonPath("$.result", is("success")))
    //.andExpect(jsonPath("$.data", is(1)))
    ;
}
/**
 * 관리자가 2차 카테고리 (아름다운반팔꼼데가르송)를 등록하는 테스트메소드 (실패케이스- 카테고리명 10자 이상)
 * @throws Exception 예외
 */
@Test
public void testAddSmallCategory_Fail() throws Exception{
    testAddBigCategory("상의");

    SmallCategoryVo vo = new SmallCategoryVo();
    vo.setName("아름다운반팔꼼데가르송");
    vo.setBigcategoryNo(adminDao.getCurrentInsertBigCategoryNo());

    ResultActions resultActions =
            mockMvc
            .perform(post("/api/admin/smallcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

    resultActions
    .andExpect(status().isBadRequest())
    .andDo(print())
    .andExpect(jsonPath("$.result", is("fail")))
    //.andExpect(jsonPath("$.data", is(1)))
    ;
}

```