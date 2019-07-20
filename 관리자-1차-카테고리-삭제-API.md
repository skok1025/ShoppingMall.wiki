
---

관리자 1차 카테고리 삭제 API (관리자 카테고리 관리
(Admin-Controller) API)
------------------------------

### (/api/admin/bigcategory)

---

#### ■ request: delete

#### ■ params:

-	BigCategoryVo : 관리자가 삭제할 1차카테고리 vo(번호포함)

#### ■ response:

-	성공: 관리자 1차 카테고리 삭제 성공 (code:200, result:success,data: 1)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 1차 카테고리 삭제")
    @ApiImplicitParams({
        @ApiImplicitParam(name = "vo", value = "관리자가 삭제할 1차카테고리 vo(번호)", required = true, dataType = "Long", defaultValue = "")
    })
    @DeleteMapping("/bigcategory")
    public JSONResult removeBigCategory(@RequestBody BigCategoryVo vo) {
        int result = adminService.removeBigCatergory(vo);
        return result==1 ? JSONResult.success("관리자 1차 카테고리 삭제 성공", result) : JSONResult.fail("관리자 1차 카테고리 삭제 실패");
    }

```

#### ■ TC코드

```java
   /**
     * 관리자가 1차 카테고리를 삭제하는 테스트 메소드
     * @throws Exception 예외
     */
    @Test
    public void testRemoveBigCategory() throws Exception{
        testAddBigCategory("상의"); // 선행작업 : 1차 카테고리 등록 (상의)

        BigCategoryVo vo = new BigCategoryVo();
        vo.setNo(adminDao.getCurrentInsertBigCategoryNo());

        ResultActions resultActions =
                mockMvc
                .perform(delete("/api/admin/bigcategory").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));

        resultActions
        .andDo(print())
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", is(1)))
        ;
    }

```
