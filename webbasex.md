declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare namespace functx = "http://www.functx.com"; 
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";

(:~ UPDATED FUNCTIONS FROM 19-OCT-2015 :)
(:~ 	COMPLEMENT FUNCTIONS :)
declare
  %rest:path("/id-factor")
  %rest:POST
  (: This function will generate id for database :)
  function output:IDGenerator(){
    let $ID := random:uuid()
    return $ID
  };
  
  declare
  %rest:path("/server-date")
  %rest:POST
  (: This function will generate id for database :)
  function output:GetServerDate(){
    let $server_date := format-date(current-date(),"[D01]/[M01]/[Y0001]")
    return $server_date
  };
  declare function functx:distinct-deep 
  ( $nodes as node()* )  as node()* {

    for $seq in (1 to count($nodes))
    return $nodes[$seq][not(functx:is-node-in-sequence-deep-equal(
                          .,$nodes[position() < $seq]))]
   } ;
  declare function functx:is-node-in-sequence-deep-equal 
  ( $node as node()? ,
    $seq as node()* )  as xs:boolean {

   some $nodeInSeq in $seq satisfies deep-equal($nodeInSeq,$node)
 } ;
  (:~ 	END : COMPLEMENT FUNCTIONS :)

(:~ 	MOBILE FUNCTIONS :)
(:~ 		No. 1 - Get user info from GID - Panasonic Global ID :)
declare
  %rest:path("/mb-get-user-info")
  (: %rest:POST :)
  (: %rest:form-param("GID", "{$userID}", "") :)
  %rest:POST
  %rest:query-param("GID", "{$userID}", "")
    function output:mb_GetUserInfo($userID as xs:string) 
{
     try{
      if((db:exists("AP_Mobility_Dev", "user.xml"))						(:Check exist of AP_Mobility_Dev database and user document:) 
        and (db:exists("AP_Mobility_Dev", "shop.xml")) 				(:Check exist of AP_Mobility_Dev database and shop document:)
        and (db:exists("AP_Mobility_Dev", "branch.xml")) 			(:Check exist of AP_Mobility_Dev database and branch document:)
        and (db:exists("AP_Mobility_Dev", "city.xml")) 				(:Check exist of AP_Mobility_Dev database and city document:)
        and (db:exists("AP_Mobility_Dev", "province.xml")) 		(:Check exist of AP_Mobility_Dev database and province document:)
        and (db:exists("AP_Mobility_Dev", "bulletin.xml"))				(:Check exist of AP_Mobility_Dev database and area document:)
        and (db:exists("AP_Mobility_Dev", "bulletin_user.xml"))				(:Check exist of AP_Mobility_Dev database and area document:)
        and (db:exists("AP_Mobility_Dev", "country.xml")))				(:Check exist of AP_Mobility_Dev database and area document:)
      (: Execute query when condition result equal true :)
      then
         for $userInfo in db:open("AP_Mobility_Dev", "user.xml")//resources/user
         for $countryInfo in db:open("AP_Mobility_Dev", "country.xml")//resources/country
         for $areaInfo in db:open("AP_Mobility_Dev", "area.xml")//resources/area
         for $provinceInfo in db:open("AP_Mobility_Dev", "province.xml")//resources/province
         for $cityInfo in db:open("AP_Mobility_Dev", "city.xml")//resources/city
         for $branchInfo in db:open("AP_Mobility_Dev", "branch.xml")//resources/branch
         for $shopInfo in db:open("AP_Mobility_Dev", "shop.xml")//resources/shop
         let $server_date := format-date(current-date(),"[D01]/[M01]/[Y0001]")
         let $bulletin_list :=  (
           for $bulletin_user in db:open("AP_Mobility_Dev", "bulletin_user.xml")//resources/bulletin_user
           for $bulletin in db:open("AP_Mobility_Dev", "bulletin.xml")//resources/bulletin
           where $bulletin_user/user_id = $userID
             and $bulletin/bulletin_id = $bulletin_user/bulletin_id
           return
             <Bulletin>
                   <No>{$bulletin/bulletin_id/text()}</No>
                   <Content>{$bulletin/content/string()}</Content>
             </Bulletin>           
         )

         where $userInfo/user_id = $userID
           and $userInfo/country_id = $countryInfo/country_id
           and $countryInfo/country_id = $areaInfo/country_id
           and $areaInfo/area_id = $provinceInfo/area_id
           and $provinceInfo/province_id = $cityInfo/province_id
           and $cityInfo/city_id = $branchInfo/city_id
           and $branchInfo/branch_id = $shopInfo/branch_id
         return
          <result> 
            <ID>{$userInfo/user_id/text()}</ID>
            <Username>{$userInfo/user_name/string()}</Username>
            <idArea>{$areaInfo/area_id/text()}</idArea>
            <AreaName>{$areaInfo/area_name/string()}</AreaName>
            <idProvince>{$provinceInfo/province_id/text()}</idProvince>
            <ProvinceName>{$provinceInfo/province_name/string()}</ProvinceName>
            <idCity>{$cityInfo/city_id/text()}</idCity>
            <CityName>{$cityInfo/city_name/string()}</CityName>
            {$bulletin_list}
            <idShop>{$shopInfo/shop_id/text()}</idShop>
            <ShopName>{$shopInfo/shop_name/string()}</ShopName>
            <Timeout>{$countryInfo/timeout/string()}</Timeout>
            <idCountry>{$countryInfo/country_id/text()}</idCountry>
            <CountryName>{$countryInfo/country_name/string()}</CountryName>
            <Currency>{$countryInfo/currency/string()}</Currency>
            <Today>
              {$server_date}
            </Today>
          </result>
      else
          (:Execute query when condition result equal false:)
          'Database not exist!'
      } catch * {
        (:Show error message when exception:)
        'Error [' || $err:code || ']: ' || $err:description
      }
};
(:~ 		END : No. 1 - Get user info from GID - Panasonic Global ID :)

(:~ 		No. 2 - WS to get list category level 1 that promoter is assigned to GID :)
declare
  %rest:path("/mb-category-level-one")
  %rest:POST
  %rest:form-param("GID", "{$userID}", "")
  function output:GetCategoryLevelOne($userID as xs:string)
{
    try{
      if((db:exists("AP_Mobility_Dev", "category.xml")) 
        and (db:exists("AP_Mobility_Dev", "category_user.xml")))
      then
        for $categoryInfo in db:open("AP_Mobility_Dev", "category.xml")//resources/category 
        for $categoryUserInfo in db:open("AP_Mobility_Dev", "category_user.xml")//resources/category_user
        where $categoryUserInfo/user_id = $userID
          and $categoryUserInfo/category_id = $categoryInfo/category_id
          and $categoryInfo/level = 1
        return
          <ListCategoryInfo>
            <idCategory>{$categoryInfo/category_id/text()}</idCategory>
            <Level>{$categoryInfo/level/string()}</Level>
            <Name>{$categoryInfo/category_name/string()}</Name>           
          </ListCategoryInfo>
      else
        (:Execute query when condition result equal false:)
        'Database not exist!'
     } catch * {
        (:Show error message when exception:)
        'Error [' || $err:code || ']: ' || $err:description
      }    
};
(:~ 		END : No. 2 - WS to get list category level 1 that promoter is assigned to GID :)

(:~ 		No. 3 - WS to get list category level 2 that promoter is assigned to GID :)
declare
  %rest:path("/mb-category-level-two")
  %rest:POST
  %rest:form-param("GID", "{$userID}", "")
  %rest:form-param("category_level_one_id", "{$categoryIDLevelOne}", "")
  function output:GetCategoryLevelTwo($userID as xs:string, $categoryIDLevelOne as xs:string)
{
    try{
      if((db:exists("AP_Mobility_Dev", "category.xml")) 
        and (db:exists("AP_Mobility_Dev", "category_hierarchy.xml"))
        and (db:exists("AP_Mobility_Dev", "category_user.xml")))
      then
        let $listCategoryLevelTwoFollowCategoryLevelOne :=  (
          for $categoryInfo1 in db:open("AP_Mobility_Dev", "category.xml")//resources/category
          for $categoryHierarchyInfo in db:open("AP_Mobility_Dev", "category_hierarchy.xml")//resources/category_hierarchy
          where $categoryHierarchyInfo/category_id_level_one = $categoryIDLevelOne
            and  $categoryHierarchyInfo/category_id_level_two = $categoryInfo1/category_id
          return 
            $categoryInfo1
        )
        for $categoryInfo in $listCategoryLevelTwoFollowCategoryLevelOne
        for $categoryUserInfo in db:open("AP_Mobility_Dev", "category_user.xml")//resources/category_user
        where $categoryUserInfo/user_id = $userID
          and $categoryInfo/category_id = $categoryUserInfo/category_id
        return
          <ListCategoryInfo>
            <idCategory>{$categoryInfo/category_id/text()}</idCategory>
            <Level>{$categoryInfo/level/string()}</Level>
            <Name>{$categoryInfo/category_name/string()}</Name>           
          </ListCategoryInfo>
      else
        (:Execute query when condition result equal false:)
        'Database not exist!'
     } catch * {
        (:Show error message when exception:)
        'Error [' || $err:code || ']: ' || $err:description
      }    
};
(:~ 		END : No. 3 - WS to get list category level 2 that promoter is assigned to GID :)

(:~ 		No. 5 - WS to get list of model by level category ID.
                The list of models returned depends on country that user is belong to :)
declare
  %rest:path("/mb-model-by-category-and-country")
  %rest:POST
  %rest:form-param("category_level_one_id", "{$levelOneID}", "")
  %rest:form-param("category_level_two_id", "{$levelTwoID}", "")
  %rest:form-param("country_id", "{$idCountry}", "")
  function output:GetModelByCategoryAndCountry($levelOneID as xs:string, $levelTwoID as xs:string, $idCountry as xs:string)
{
    try{
      if((db:exists("AP_Mobility_Dev", "model.xml")) 
        and (db:exists("AP_Mobility_Dev", "country.xml"))
        and (db:exists("AP_Mobility_Dev", "country_model.xml")))
      then
        let $ListModelByCategoryLevelOne :=(
          for $modelInfo in db:open("AP_Mobility_Dev", "model.xml")//resources/model
          for $countryModelInfo in db:open("AP_Mobility_Dev", "country_model.xml")//resources/country_model
          for $categoryHierarchyInfo in db:open("AP_Mobility_Dev", "category_hierarchy.xml")//resources/category_hierarchy
          where $categoryHierarchyInfo/category_id_level_one = $levelOneID
          and $categoryHierarchyInfo/category_hierarchy_id = $modelInfo/category_hierarchy_id
          and $countryModelInfo/country_id = $idCountry
          and $modelInfo/model_id = $countryModelInfo/model_id
          return
            <ListModel>
              <model_id>{$modelInfo/model_id/text()}</model_id>
              <model_name>{$modelInfo/model_name/string()}</model_name>
              <description>{$modelInfo/description/string()}</description>
              <category_hierarchy_id>{$categoryHierarchyInfo/category_hierarchy_id/text()}</category_hierarchy_id>
              <category_id_level_one>{$categoryHierarchyInfo/category_id_level_one/text()}</category_id_level_one>
              <category_id_level_two>{$categoryHierarchyInfo/category_id_level_two/text()}</category_id_level_two>
            </ListModel>
        )
        return
          if($levelTwoID = "0")
          then
            let $modelReturnList := $ListModelByCategoryLevelOne
            return
              for $modelReturn in $modelReturnList
              return
                <ListModel>
                  <ID>{$modelReturn/model_id/text()}</ID>
                  <Name>{$modelReturn/model_name/string()}</Name>
                  <description>{$modelReturn/description/string()}</description>
                  <idCategoryHierarchy>{$modelReturn/category_hierarchy_id/text()}</idCategoryHierarchy>
                </ListModel>    
          else
            for $modelReturn in $ListModelByCategoryLevelOne
            where $modelReturn/category_id_level_two = $levelTwoID
            return 
              <ListModel>
                <ID>{$modelReturn/model_id/text()}</ID>
                <Name>{$modelReturn/model_name/string()}</Name>
                <description>{$modelReturn/description/string()}</description>
                <idCategoryHierarchy>{$modelReturn/category_hierarchy_id/text()}</idCategoryHierarchy>
              </ListModel>
      else
        (:Execute query when condition result equal false:)
        'Database not exist!'
     } catch * {
        (:Show error message when exception:)
        'Error [' || $err:code || ']: ' || $err:description
      }    
};
(:~ 		END : No. 5 - WS to get list of model by level category ID.
              The list of models returned depends on country that user is belong to :)

(:~ 		No. 6 - WS to get list category level 2 that promoter is assigned to GID :)
declare
  %rest:path("/mb-search-model")
  %rest:POST
  %rest:form-param("GID", "{$userID}", "")
  %rest:form-param("category_level_one_id", "{$levelOneID}", "")
  %rest:form-param("category_level_two_id", "{$levelTwoID}", "")
  (: %rest:form-param("category_level_three_id", "{$levelThreeID}", "") :)
  %rest:form-param("model_name", "{$modelName}", "")
  %rest:form-param("country_id", "{$idCountry}", "")
  function output:SearchModel($userID as xs:string, $levelOneID as xs:string, $levelTwoID as xs:string,(: $levelThreeID as xs:string, :) 
                              $modelName as xs:string, $idCountry as xs:string)
{
    try{
      if((db:exists("AP_Mobility_Dev", "model.xml")) 
        and (db:exists("AP_Mobility_Dev", "category_hierarchy.xml"))
        and (db:exists("AP_Mobility_Dev", "category_user.xml"))
        and (db:exists("AP_Mobility_Dev", "country.xml"))
        and (db:exists("AP_Mobility_Dev", "country_model.xml")))
      then
        let $categoryByUser := (
          for $categoryUserInfo in db:open("AP_Mobility_Dev", "category_user.xml")//resources/category_user
          where $categoryUserInfo/user_id = $userID
          return $categoryUserInfo
        )
        
        let $categoryHierarchyByCategory := functx:distinct-deep(
          for $category in $categoryByUser
          for $categoryHierarchyInfo in db:open("AP_Mobility_Dev", "category_hierarchy.xml")//resources/category_hierarchy
          where $category/category_id = $categoryHierarchyInfo/category_id_level_one
             or $category/category_id = $categoryHierarchyInfo/category_id_level_two
          return $categoryHierarchyInfo
        )
        
        let $modelByCountry := (
          for $modelInfo in db:open("AP_Mobility_Dev", "model.xml")//resources/model
          for $countryModelInfo in db:open("AP_Mobility_Dev", "country_model.xml")//resources/country_model
          where $modelInfo/model_id = $countryModelInfo/model_id
            and $countryModelInfo/country_id = $idCountry
          return 
            $modelInfo
        )
        
        let $modelByName := (
          if($modelName = "")
          then
            for $modelReturn in $modelByCountry
            return $modelReturn
          else
            for $modelReturn in $modelByCountry
            where fn:contains($modelReturn/model_name, $modelName)
            return $modelReturn
        )
        
        let $modelByHierachy := (
          for $modelReturn in $modelByName
          for $categoryHierarchyInfo in $categoryHierarchyByCategory
          where $modelReturn/category_hierarchy_id = $categoryHierarchyInfo/category_hierarchy_id
          return
            <ListModel>
              <model_id>{$modelReturn/model_id/text()}</model_id>
              <model_name>{$modelReturn/model_name/string()}</model_name>
              <description>{$modelReturn/description/string()}</description>
              <category_hierarchy_id>{$modelReturn/category_hierarchy_id/text()}</category_hierarchy_id>
              <category_id_level_one>{$categoryHierarchyInfo/category_id_level_one/text()}</category_id_level_one>
              <category_id_level_two>{$categoryHierarchyInfo/category_id_level_two/text()}</category_id_level_two>
            </ListModel>
        )
        return
          if($levelOneID = "0")
          then
            for $modelReturn in $modelByHierachy
            return 
              <ListModel>
                <ID>{$modelReturn/model_id/text()}</ID>
                <Name>{$modelReturn/model_name/string()}</Name>
                <description>{$modelReturn/description/string()}</description>
                <idCategoryHierarchy>{$modelReturn/category_hierarchy_id/text()}</idCategoryHierarchy>
              </ListModel>
          else
            if($levelTwoID = "0")
            then
              for $modelReturn in $modelByHierachy
              where $modelReturn/category_id_level_one = $levelOneID
              return 
                <ListModel>
                  <ID>{$modelReturn/model_id/text()}</ID>
                  <Name>{$modelReturn/model_name/string()}</Name>
                  <description>{$modelReturn/description/string()}</description>
                  <idCategoryHierarchy>{$modelReturn/category_hierarchy_id/text()}</idCategoryHierarchy>
                </ListModel>
            else
              for $modelReturn in $modelByHierachy
              where $modelReturn/category_id_level_one = $levelOneID
                and $modelReturn/category_id_level_two = $levelTwoID
              return 
                <ListModel>
                  <ID>{$modelReturn/model_id/text()}</ID>
                  <Name>{$modelReturn/model_name/string()}</Name>
                  <description>{$modelReturn/description/string()}</description>
                  <idCategoryHierarchy>{$modelReturn/category_hierarchy_id/text()}</idCategoryHierarchy>
                </ListModel>
      else
        (:Execute query when condition result equal false:)
        'Database not exist!'
     } catch * {
        (:Show error message when exception:)
        'Error [' || $err:code || ']: ' || $err:description
      }    
};
(:~ 		END : No. 6 - WS to get list category level 2 that promoter is assigned to GID :)

(:~ 		No. 7 - WS to save transaction PG's sell out :)
declare
  %rest:path("/mb-save-transaction-by-params")
  %rest:POST
  %rest:form-param("transaction_id","{$transactionID}","")
  %rest:form-param("user_id","{$userID}","")
  %rest:form-param("shop_id","{$shopID}","")
  %rest:form-param("sales_date","{$salesDate}","")
  %rest:form-param("transaction_type_id","{$transactionTypeID}","")
  %rest:form-param("category_level_one_id","{$categoryLevelOneID}","")
  %rest:form-param("category_level_two_id","{$categoryLevelTwoID}","")
  updating function output:SaveTransactionByModel($transactionID as xs:string, 
    $userID as xs:string,$shopID as xs:string,$salesDate as xs:string,
    $transactionTypeID as xs:string,$categoryLevelOneID as xs:string,
    $categoryLevelTwoID as xs:string)
 {
   let $registeredDate := format-date(current-date(),"[D01]/[M01]/[Y0001]")
   return
    insert node (
      <transaction>
        <transaction_id>{$transactionID}</transaction_id>
        <shop_id>{$shopID}</shop_id>
        <sales_date>{$salesDate}</sales_date>
        <registered_date>{$registeredDate}</registered_date>
        <user_id>{$userID}</user_id>
        <transaction_type_id>{$transactionTypeID}</transaction_type_id>
        <category_level_one_id>{$categoryLevelOneID}</category_level_one_id>
        <category_level_two_id>{$categoryLevelTwoID}</category_level_two_id>
      </transaction>) as last into db:open('AP_Mobility_Dev', 'transaction.xml')//resources
  };

declare
  %rest:path("/mb-save-transaction-data-by-params")
  %rest:POST
  %rest:form-param("transaction_id","{$transactionID}","")
  %rest:form-param("brand_id","{$brandID}","")
  %rest:form-param("model_id","{$modelID}","")
  %rest:form-param("qty","{$Quantity}","")
  %rest:form-param("price","{$Price}","")
  %rest:form-param("currency","{$Currency}","")
  %rest:form-param("serial_no","{$SerialNo}","")
  %rest:form-param("remark_one","{$Remark1}","")
  %rest:form-param("decision_maker_age","{$DecisionMakerAge}","")
  %rest:form-param("decision_maker_gender","{$DecisionMakerGender}","")
  %rest:form-param("purchase_reason","{$PurchaseReason}","")
  %rest:form-param("interest_features","{$InterestFeatures}","")
  %rest:form-param("fbase64","{$fbase64}","")
  updating function output:SaveTransactionDataByModel($transactionID as xs:string,
    $brandID as xs:string,$modelID as xs:string, $Quantity as xs:string, 
    $Price as xs:string,$Currency as xs:string,
    $SerialNo as xs:string,$Remark1 as xs:string,$DecisionMakerAge as xs:string,
    $DecisionMakerGender as xs:string,$PurchaseReason as xs:string,$InterestFeatures as xs:string,
    $fbase64 as xs:string)
 {
    let  $transactionDataID :=  random:uuid()
    return
    insert node (
      <transaction_data>
        <transaction_data_id>{$transactionDataID}</transaction_data_id>
        <transaction_id>{$transactionID}</transaction_id>
        <brand_id>{$brandID}</brand_id>
        <model_id>{$modelID}</model_id>
        <qty>{$Quantity}</qty>
        <price>{$Price}</price>
        <currency>{$Currency}</currency>
        <serial_no>{$SerialNo}</serial_no>
        <remark_one>{$Remark1}</remark_one>
        <decision_maker_age>{$DecisionMakerAge}</decision_maker_age>
        <decision_maker_gender>{$DecisionMakerGender}</decision_maker_gender>
        <purchase_reason>{$PurchaseReason}</purchase_reason>
        <interest_features>{$InterestFeatures}</interest_features>
        <fbase64>{$fbase64}</fbase64>
      </transaction_data>) as last into db:open('AP_Mobility_Dev', 'transaction_data.xml')//resources
  };
  
declare
  %rest:path("/get-saved-transaction-data-id")
  %rest:POST
  %rest:form-param("transaction_id","{$transactionID}","")
  function output:GetSavedTransactionDataID($transactionID as xs:string)
 {
   for $transactionData in db:open('AP_Mobility_Dev', 'transaction_data.xml')//resources/transaction_data
   where $transactionData/transaction_id = $transactionID
   return $transactionData/transaction_data_id/string()
 };
(:~ 		END : No. 7 - WS to save transaction PG's sell out :)

(:~ 		No. 8 - WS to save list transaction Shop's sellout&competitor sellout :)
declare
  %rest:path("/mb-save-new-transaction-by-node")
  %rest:POST
  %rest:form-param("transaction_id","{$transactionID}","")
  %rest:form-param("transaction_node","{$transactionNode}","")
 updating function output:SaveTransactionByNode($transactionNode as xs:string, $transactionID as xs:string)
 {
    let $stringToNodeParsed := fn:parse-xml($transactionNode)
    let $registeredDate := format-date(current-date(),"[D01]/[M01]/[Y0001]")
    let $insertNode := 
                      <transaction>
                        <transaction_id>{$transactionID}</transaction_id>
                        <shop_id>{$stringToNodeParsed/idShop/text()}</shop_id>
                        <sales_date>{$stringToNodeParsed/SaleDate/text()}</sales_date>
                        <registered_date>{$registeredDate}</registered_date>
                        <user_id>{$stringToNodeParsed/idUser/text()}</user_id>
                        <transaction_type_id>{$stringToNodeParsed/idTransactionType/text()}</transaction_type_id>
                        <category_level_one_id>{$stringToNodeParsed/idCategory1/text()}</category_level_one_id>
                        <category_level_two_id>{$stringToNodeParsed/idCategory2/text()}</category_level_two_id>
                      </transaction>    
    return insert node $insertNode as last into db:open('AP_Mobility_Dev', 'transaction.xml')//resources
  };
  
  declare
  %rest:path("/mb-save-new-transaction-data-by-node")
  %rest:POST
  %rest:form-param("transaction_id","{$transactionID}","")
  %rest:form-param("transaction_data_node","{$transactionDataNode}","")
 updating function output:SaveTransactionDataByNode($transactionDataNode as xs:string, $transactionID as xs:string)
 {
      let $transactionDataID := random:uuid()
      let $JsonToXML := json:parse($transactionDataNode)
      let $insertData := (
        for $transactionData in $JsonToXML/json/listtrandata/_
        return
          <transaction_data>
            <transaction_data_id>{$transactionDataID}</transaction_data_id>
            <transaction_id>{$transactionID}</transaction_id>
            <brand_id>{$transactionData/idBrand/text()}</brand_id>
            <model_id>{$transactionData/idModel/text()}</model_id>
            <qty>{$transactionData/Quantity/text()}</qty>
            <price>{$transactionData/Price/text()}</price>
            <currency>{$transactionData/Currency/text()}</currency>
            <serial_no>{$transactionData/SerialNo/text()}</serial_no>
            <remark_one>{$transactionData/Remark1/string()}</remark_one>
            <decision_maker_age>{$transactionData/DecisionMakerAge/string()}</decision_maker_age>
            <decision_maker_gender>{$transactionData/DecisionMakerGender/string()}</decision_maker_gender>
            <purchase_reason>{$transactionData/PurchaseReason/string()}</purchase_reason>
            <interest_features>{$transactionData/InterestFeatures/string()}</interest_features>
            <fbase64>{$transactionData/fbase64/string()}</fbase64>
          </transaction_data> 
      ) 
      return insert node $insertData as last into db:open('AP_Mobility_Dev', 'transaction_data.xml')//resources
  };
(:~ 		END : 8 - WS to save list transaction Shop's sellout&competitor sellout :)

(:~ 		No. 9 - WS to get list transaction summary 1 week :)
(:~ 		END : 9 - WS to get list transaction summary 1 week :)

(:~ 		No. 10 - WS to get list transaction by type :)
(:~ 		END : 10 - WS to get list transaction by type :)

(:~ 		No. 14 - WS to get all language key :)
declare
  %rest:path("/mb-get-list-language-keys")
  %rest:POST
  function output:GetListLanguageKeys(){
    try{
      if(db:exists("AP_Mobility_Dev", "language.xml"))
      then
        for $languageInfo in db:open("AP_Mobility_Dev", "language.xml")//resources/language
        return
          <result>
            <ID>{$languageInfo//@id/string()}</ID>
            <Name>{$languageInfo//@name/string()}</Name>
          </result>  
      else
          (:Execute query when condition result equal false:)
          'Database not exist!'
    } catch * {
      (:Show error message when exception:)
      'Error [' || $err:code || ']: ' || $err:description
    }      
  };
(:~ 		END : 14 - WS to get all language key :)

(:~ 		No. 15 - WS to get label by language key :)
declare
  %rest:path("/mb-get-label-by-key-language")
  %rest:POST
  %rest:form-param("language_key","{$languageKey}","")
  function output:GetLabelByKeyLanguage($languageKey as xs:string){
    try{
      if((db:exists("AP_Mobility_Dev", "language.xml"))
        and ($languageKey != '')) 
      then
        for $languageInfo in db:open("AP_Mobility_Dev", "language.xml")//resources/language
        let $name := $languageInfo/@name
        where lower-case($name) = lower-case($languageKey)
        return
          $languageInfo 
      else if ($languageKey = '')
      then 
          for $languageInfo in db:open("AP_Mobility_Dev")//resources/language
          where $languageInfo//@id = 'en'
          return
            $languageInfo
      else
          (:Execute query when condition result equal false:)
          'Database not exist!'
    } catch * {
      (:Show error message when exception:)
      'Error [' || $err:code || ']: ' || $err:description
    }      
  };
(:~ 		END : 15 - WS to get label by language key :)

(:~ 		No. 16 - WS to get list of purchase reasons  :)
declare
  %rest:path("/mb-get-list-purchase-reasons")
  %rest:POST
 function output:GetListPurchaseReasons()
 {
    for $purchaseReasonInfo in db:open('AP_Mobility_Dev', 'purchase_reason.xml')//resources/purchase_reason
    return 
    <ListPurchase>
      <ID>{$purchaseReasonInfo/purchase_reason_id/text()}</ID>
      <Name>{$purchaseReasonInfo/name/string()}</Name>
    </ListPurchase>
  };
(:~ 		END : 16 - WS to get list of purchase reasons  :)

(:~ 		No. 17 - WS to get list of interested features:
                 - The list returned depends on categories that promoter is assigned to :)
declare
  %rest:path("/mb-get-list-interst-features")
  %rest:POST
  %rest:form-param("model_id", "{$modelID}", "")
 function output:GetListInterestFeatures($modelID as xs:string)
 {
    for $modelInfo in db:open('AP_Mobility_Dev', 'model.xml')//resources/model
    for $categoryHierarchyInfo in db:open('AP_Mobility_Dev', 'category_hierarchy.xml')//resources/category_hierarchy
    for $interstedFeatureInfo in db:open('AP_Mobility_Dev', 'interested_feature.xml')//resources/interested_feature
    where $modelInfo/model_id = $modelID
      and $modelInfo/category_hierarchy_id = $categoryHierarchyInfo/category_hierarchy_id
      and ($interstedFeatureInfo/category_id = $categoryHierarchyInfo/category_id_level_one
           or  $interstedFeatureInfo/category_id = $categoryHierarchyInfo/category_id_level_two)
    return 
      <ListInterest>
        <ID>{$interstedFeatureInfo/interested_feature_id/text()}</ID>
        <Name>{$interstedFeatureInfo/name/string()}</Name>
      </ListInterest>
  };                 
(:~ 		END : 17 - WS to get list of interested features:
                 - The list returned depends on categories that promoter is assigned to :)
(:~ 	END : MOBILE FUNCTIONS :)
(:~ END : UPDATED FUNCTIONS FROM 19-OCT-2015 :)
<html/>