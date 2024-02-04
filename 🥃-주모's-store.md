# Store
### 🥃 주모's store
### 💻 Code

<details>
<summary>StoreController</summary>

```java
// 상품 전체보기
    @GetMapping("/list")
    public String productList(String orderCond, String cate, Criteria criteria, Model model){
        criteria.setAmount(10);
        List<ProductListVo> productList = storeService.findByCond(orderCond, cate, criteria);
        model.addAttribute("products", productList);
        model.addAttribute("orderCond", orderCond);
        model.addAttribute("cate", cate);
        model.addAttribute("pageInfo",new PageVo(storeService.findTotalByCond(cate).intValue(), criteria));

        return "product/storeproduct";
    }



    //    상품 상세보기
    @GetMapping("/view")
    public String detail(@RequestParam("productNumber") Long productNumber, Model model){

        ProductDetailVo prodcutDetails = storeService.findByDNumber(productNumber);
        model.addAttribute("detailproduct",prodcutDetails);

        List<ProductDetailVo> byDImgList = storeService.findByDImg(productNumber);
        model.addAttribute("dimgs",byDImgList);


        return "product/storeproductdetail" ;
    }

```
</details>

<details>
<summary>StoreService </summary>

```java
//    상품 조회(정렬기준 받기)
    public List<ProductListVo> findByCond(String orderCond, String cate, Criteria criteria){
        return storeMapper.selectByOrderCond(orderCond, cate, criteria);
    }

//    상품 카운트 조회
    public Long findTotalByCond(String cate){
        return storeMapper.selectTotalByCond(cate);
    }


//    상품 번호 상세 조회
    public ProductDetailVo findByDNumber(Long productNumber){
        return storeMapper.selectByDNumber(productNumber)
                .orElseThrow( ()-> new IllegalStateException("상품 조회 결과 없음!"));
    }

//    상품 디테일 이미지 조회
    public List<ProductDetailVo> findByDImg(Long productNumber){
        return Optional.ofNullable(storeMapper.selectByDImg(productNumber))
                .orElseThrow( ()-> new IllegalStateException("상품 이미지 조회 결과 없음!"));
    }

```
</details>

<details>
<summary>StoreMapper </summary>

```SQL
<select id="selectByOrderCond" resultType="productListVo" parameterType="string">
        SELECT PRODUCT_NUMBER, PRODUCT_CATEGORY_NUMBER, PRODUCT_NAME, PRODUCT_PRICE, PRODUCT_ALCOHOLICITY, PRODUCT_DISCOUNT, PRODUCT_NET_WEIGHT, PRODUCT_RELEASE_DATE, PRODUCT_SALES, PRODUCT_IMG_MAIN_NUMBER, PRODUCT_IMG_MAIN_NAME, PRODUCT_IMG_MAIN_PATH, PRODUCT_IMG_MAIN_UUID
        FROM(
            SELECT ROWNUM RNUM, PRODUCT_NUMBER, PRODUCT_CATEGORY_NUMBER, PRODUCT_NAME, PRODUCT_PRICE, PRODUCT_ALCOHOLICITY, PRODUCT_DISCOUNT, PRODUCT_NET_WEIGHT, PRODUCT_RELEASE_DATE, PRODUCT_SALES, PRODUCT_IMG_MAIN_NUMBER, PRODUCT_IMG_MAIN_NAME, PRODUCT_IMG_MAIN_PATH, PRODUCT_IMG_MAIN_UUID
            FROM(
                SELECT P.PRODUCT_NUMBER, P.PRODUCT_CATEGORY_NUMBER, P.PRODUCT_NAME, P.PRODUCT_PRICE,
                P.PRODUCT_ALCOHOLICITY, P.PRODUCT_DISCOUNT, P.PRODUCT_NET_WEIGHT, P.PRODUCT_RELEASE_DATE,
                P.PRODUCT_SALES,
                I.PRODUCT_IMG_MAIN_NUMBER, PRODUCT_IMG_MAIN_NAME, PRODUCT_IMG_MAIN_PATH, PRODUCT_IMG_MAIN_UUID
                FROM JUMAK_PRODUCT P LEFT JOIN JUMAK_PRODUCT_IMG_MAIN I
                ON P.PRODUCT_NUMBER = I.PRODUCT_NUMBER
                <trim prefix="WHERE">
                    <choose>
                        <when test="'group1'.equals(cate)">
                            PRODUCT_CATEGORY_NUMBER IN(1,2)
                        </when>
                        <when test="'group2'.equals(cate)">
                            PRODUCT_CATEGORY_NUMBER IN(3,4)
                        </when>
                        <when test="'group3'.equals(cate)">
                            PRODUCT_CATEGORY_NUMBER IN(5,6)
                        </when>
                        <when test="'group4'.equals(cate)">
                            PRODUCT_CATEGORY_NUMBER IN(7,8)
                        </when>
                        <when test="'group5'.equals(cate)">
                            PRODUCT_CATEGORY_NUMBER = 9
                        </when>
                    </choose>
                </trim>

                <choose>
                    <when test="'date'.equals(orderCond)">
                        ORDER BY PRODUCT_RELEASE_DATE DESC
                    </when>
                    <when test="'sale'.equals(orderCond) or orderCond == null">
                        ORDER BY PRODUCT_SALES DESC
                    </when>
                    <when test="'rowPrice'.equals(orderCond)">
                        ORDER BY PRODUCT_PRICE
                    </when>
                    <when test="'highPrice'.equals(orderCond)">
                        ORDER BY PRODUCT_PRICE DESC
                    </when>
                </choose>
            )
        <![CDATA[
            WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
        ]]>
        )
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="selectTotalByCond" resultType="long" parameterType="string">
        SELECT COUNT(P.PRODUCT_NUMBER)
        FROM JUMAK_PRODUCT P
        <trim prefix="WHERE">
            <choose>
                <when test="'group1'.equals(cate)">
                    PRODUCT_CATEGORY_NUMBER IN(1,2)
                </when>
                <when test="'group2'.equals(cate)">
                    PRODUCT_CATEGORY_NUMBER IN(3,4)
                </when>
                <when test="'group3'.equals(cate)">
                    PRODUCT_CATEGORY_NUMBER IN(5,6)
                </when>
                <when test="'group4'.equals(cate)">
                    PRODUCT_CATEGORY_NUMBER IN(7,8)
                </when>
                <when test="'group5'.equals(cate)">
                    PRODUCT_CATEGORY_NUMBER = 9
                </when>
            </choose>
        </trim>
    </select>

<!--    상품 info 디테일 페이지-->
    <select id="selectByDNumber" resultType="productDetailVo">
        SELECT P.PRODUCT_NUMBER, P.PRODUCT_CATEGORY_NUMBER, P.PRODUCT_NAME, P.PRODUCT_RAW_MATERIAL, P.PRODUCT_NET_WEIGHT,
               P.PRODUCT_ALCOHOLICITY,P.PRODUCT_AREA, P.PRODUCT_DESCRIPTION, P.PRODUCT_PRICE, P.PRODUCT_DISCOUNT, P.PRODUCT_DISTILLERY,
               PC.PRODUCT_CATEGORY_NAME,
               IM.PRODUCT_IMG_MAIN_NUMBER, PRODUCT_IMG_MAIN_NAME, PRODUCT_IMG_MAIN_PATH, PRODUCT_IMG_MAIN_UUID
        FROM JUMAK_PRODUCT P LEFT JOIN JUMAK_PRODUCT_IMG_MAIN IM on P.PRODUCT_NUMBER = IM.PRODUCT_NUMBER
                             INNER JOIN JUMAK_PRODUCT_CATEGORY PC ON P.PRODUCT_CATEGORY_NUMBER = PC.PRODUCT_CATEGORY_NUMBER
        WHERE P.PRODUCT_NUMBER=#{productNumber}
    </select>

<!--    상품 info 디테일 이미지 -->
    <select id="selectByDImg" resultType="productDetailVo">
        SELECT P.PRODUCT_NUMBER, P.PRODUCT_CATEGORY_NUMBER, P.PRODUCT_NAME, P.PRODUCT_RAW_MATERIAL, P.PRODUCT_NET_WEIGHT,
               P.PRODUCT_ALCOHOLICITY,P.PRODUCT_AREA, P.PRODUCT_DESCRIPTION, P.PRODUCT_PRICE, P.PRODUCT_DISCOUNT, P.PRODUCT_DISTILLERY,
               I.PRODUCT_IMG_NUMBER, PRODUCT_IMG_NAME, PRODUCT_IMG_PATH, PRODUCT_IMG_UUID
        FROM JUMAK_PRODUCT P LEFT JOIN JUMAK_PRODUCT_IMG I on P.PRODUCT_NUMBER = I.PRODUCT_NUMBER
        WHERE P.PRODUCT_NUMBER=#{productNumber}

    </select>
```
</details>


<details>
  <summary> storeproduct.js </summary>

  ``` js
  let orderValue = $('.section-head__more').val();
let cateValue = $('input[name=shopCategory]:checked').val();

{
    let $checkedBtn = $('input[name=shopCategory]:checked');
    console.log($checkedBtn)

    $('label').removeClass('checked');
    $checkedBtn.closest('label').addClass('checked');
}



$('.section-head__more').on('change', function () {
    orderValue = $(this).val();

    window.location.href = `/store/list?orderCond=${orderValue}&cate=${cateValue}`;
})

$('input[name=shopCategory]').on('change', function () {
    let $label = $(this).closest('label')

    $('.category-box').removeClass('checked');
    $label.addClass('checked');

    cateValue = $(this).val();

    window.location.href = `/store/list?orderCond=${orderValue}&cate=${cateValue}`;
});
  ```
</details>

<details>
  <summary> storeproductdetail.js </summary>

  ``` js
 let productNumber = $('.product-num').val();
let page = 1;

// 옵션 숫자 계산
{
    let priceText = $('#result-price').text();
    let price = +priceText.replaceAll(',', '');
    let $numBox = $('.numBox');

    let $displayPrice01 = $('.option_price_display_0');
    let $displayPrice02 = $('.total_price--display');

    $('.plus').on('click', function () {
        let count = $numBox.val();

        $numBox.val(++count);
        let totalPrice = count * price;
        $displayPrice01.text(totalPrice.toLocaleString());
        $displayPrice02.text(totalPrice.toLocaleString());
    });

    $('.minus').on('click', function () {
        let count = $numBox.val();
        if(count < 2) { return; }
        $numBox.val(--count);
        let totalPrice = count * price;
        $displayPrice01.text(totalPrice.toLocaleString());
        $displayPrice02.text(totalPrice.toLocaleString());
    });
}


// 장바구니 바로 가기
$('.btn_add_cart').on('click', function (){
    $('#product-form').attr('action', '/order/cart');
    if($(this).data('num')){
        $('#product-form').submit();
    }else{
        alert('로그인 하세요');
        location.href = "/user/login";
    }
})

// 바로구매 바로 가기
// 유저넘버를 갖고 있으면, 전체 form 데이터를 submit으로 보내줌
// 아니면 로그인 페이지로 이동
$('.btn_add_order').on('click', function (){
    $('#product-form').attr('action', '/order/next');
    if($(this).data('num')){
        $('#product-form').submit();
    }else{
        alert('로그인 하세요');
        location.href = "/user/login";
    }
})
  ```
</details>

## 📷 View
![슬라이드0021](https://github.com/jeongeungyeong/jumak/assets/150095257/cb496304-8579-4bba-937d-3cd8cbcf5a1e)
![슬라이드0022](https://github.com/jeongeungyeong/jumak/assets/150095257/64086207-af90-449a-8834-b6f608349a06)
![슬라이드0023](https://github.com/jeongeungyeong/jumak/assets/150095257/453aca00-5ea4-4334-8e97-6049542849be)


