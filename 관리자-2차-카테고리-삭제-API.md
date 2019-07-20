---

관리자 2차 카테고리 삭제 API (관리자 카테고리 관리
(Admin-Controller) API)
-------------------------------

### (/api/admin/smallcategory)

---

#### ■ request: delete

#### ■ params:

-	SmallCategoryVo : 관리자가 삭제할 2차카테고리 vo(번호)

#### ■ response:

-	성공: 관리자 2차 카테고리 삭제 성공 (code:200, result:success,data: 삭제된 2차 카테고리 vo)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 2차 카테고리 삭제")
@ApiImplicitParams({
  @ApiImplicitParam(name = "vo", value = "관리자가 삭제할 2차카테고리 vo(번호)", required = true, dataType = "Long", defaultValue = "")
})
@DeleteMapping("/smallcategory")
public JSONResult removeSmallCategory(@RequestBody SmallCategoryVo vo) {
  int result = adminService.removeSmallCatergory(vo);
  return result==1 ? JSONResult.success("c", vo) : JSONResult.fail("관리자 2차 카테고리 삭제 실패");
}

```

#### ■ TC코드

```java
/**
 * 관리자가 2차 카테고리를  삭제하는 테스트 메소드
 * @throws Exception 예외
 */
@Test
public void testRemoveSmallCategory() throws Exception{
    testAddSmallCategory("상의",Arrays.asList("반팔","카라티")); // 선행작업 : 2차 카테고리 등록

    SmallCategoryVo vo = new SmallCategoryVo();
    vo.setNo(adminDao.getCurrentInsertSmallCategoryNo());

    ResultActions resultActions =
            mockMvc
            .perform(delete("/api/admin/smallcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

    resultActions
    .andDo(print())
    .andExpect(status().isOk())
    .andExpect(jsonPath("$.result", is("success")))
    .andExpect(jsonPath("$.data", is(1)))
    ;
}

```
