---

관리자 카테고리 목록조회 API (관리자 카테고리 관리
(Admin-Controller) API)
-------------------------------

### (/api/admin/category/list)

---

#### ■ request: get

#### ■ params:

#### ■ response:

-	성공: 관리자 카테고리 목록 조회 성공 (code:200, result:success,data: List<BigCategoryVo>(카테고리 리스트)

#### ■ 실제동작코드

```java
@ApiOperation(value = "관리자 카테고리 목록조회")

@GetMapping("/category/list")
public ResponseEntity<JSONResult> getCategorylist() {

    List<BigCategoryVo> categoryList = adminService.getCategoryList();

    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("관리자 카테고리 목록 조회 성공", categoryList)) ;

}

```

#### ■ TC코드

```java
/**
 * 관리자 카테고리 리스트를 반환하는 테스트 메소드
 * @throws Exception
 */
@Test
public void testGetCategorylist() throws Exception{

    ResultActions resultActions =
            mockMvc
            .perform(get("/api/admin/category/list").contentType(MediaType.APPLICATION_JSON));

    resultActions
    .andDo(print())
    .andExpect(status().isOk())
    .andExpect(jsonPath("$.result", is("success")))
    ;
}
```

---