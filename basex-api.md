userpv:

(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare namespace juicers="http://basex.org/modules/session";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";
declare
  %rest:path("/AP_Mobility_Dev/wbgetaccountinfor/{$u}/{$pw}")
  %rest:GET
 function page:getaccountinfor($u as xs:string,$pw as xs:string) 
{
for $u in db:open("AP_Mobility_Dev")//userpv 	let $shop_id:=$u/@shop_id
for $s in db:open("AP_Mobility_Dev")//shop   	let $branch_id:=$s/@branch_id
for $b in db:open("AP_Mobility_Dev")//branch 	let $city_id:=$b/@city_id
for $c in db:open("AP_Mobility_Dev")//city   	let $province_id:=$c/@province_id
for $p in db:open("AP_Mobility_Dev")//province let $area_id:=$p/@area_id
for $a in db:open("AP_Mobility_Dev")//area		 let $id:=$a/@id
where $u/user_name='Admin'
and $s/@id=$shop_id	and $b/@id=$branch_id 	and $c/@id=$city_id	and $p/@id=$province_id	and $a/@id=$area_id
return <one>{$u} {$s} {$b} {$c} {$p} {$a}</one>
};

declare
  %rest:path("/AP_Mobility_Dev/wbaccountinfor")
  %rest:POST
  %rest:form-param("u","{$u}","")
  %rest:form-param("pw","{$pw}","")
 function page:accountinfor($u as xs:string,$pw as xs:string) 
{
 for $x in db:open("AP_Mobility_Dev")//userpvlist/userpv
 where $x/user_name=$u  and $x/pass_word=$pw
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateuserpv")
  %rest:POST
  %rest:form-param("id","{$id}","")
  %rest:form-param("shop_id","{$shop_id}","")
  %rest:form-param("user_name","{$user_name}","")
  %rest:form-param("pass_word","{$pass_word}","")
  %rest:form-param("user_type","{$user_type}","")
  %rest:form-param("full_name","{$full_name}","")
  %rest:form-param("phone_no","{$phone_no}","")
  %rest:form-param("description","{$description}","no description")
  function page:postinsert($id as xs:string,$user_name as xs:string,$pass_word as xs:string,
  $user_type as xs:string, $full_name as xs:string, $phone_no as xs:string,$description as xs:string, $shop_id as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//userpvlist
 return insert nodes(<userpv id='{$id}' shop_id='{$shop_id}'>
 <user_name>{$user_name}</user_name>
 <pass_word>{$pass_word}</pass_word>
 <user_type>{$user_type}</user_type>
 <full_name>{$full_name}</full_name>
 <phone_no>{$phone_no}</phone_no>
 <description>{$description}</description>
 </userpv>) into $x 
};

 declare
  %rest:path("/AP_Mobility_Dev/wbget-User-By-country_id")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","xx")
  function page:wbviewUserByCountryId($country_id as xs:string) 
{
 for $u in collection("AP_Mobility_Dev/user.xml")//resources/user 
 where $u/country_id=$country_id
 return $u
};

 declare
  %rest:path("/AP_Mobility_Dev/wbget-User-By-Id")
  %rest:POST
  %rest:form-param("user_name","{$user_name}","xx")
  function page:wbviewUserById($user_name as xs:string) 
{
 for $u in collection("AP_Mobility_Dev/user.xml")//resources/user 
 where $u/user_name=$user_name
 return $u
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewJoinUserPermissionShop")
  %rest:GET
  function page:wbviewJoinUserPermissionShop() 
{
   for $u in collection("AP_Mobility_Dev/user.xml")//resources/user
   return   
    <user>
      <user_id>{$u/user_id/text()}</user_id>
      <user_name>{$u/user_name/string()}</user_name>
      <description>{$u/description/string()}</description>
      <full_name>{$u/full_name/string()}</full_name>
      <phone_no>{$u/phone_no/string()}</phone_no>
      <gender>{$u/gender/string()}</gender>
      <activation>{$u/activation/string()}</activation>
      <start_working_date>{$u/start_working_date/string()}</start_working_date>
      <date_of_birth>{$u/date_of_birth/string()}</date_of_birth>
      <email>{$u/email/string()}</email>
      <promoter_ranking>{$u/promoter_ranking/string()}</promoter_ranking>
      <outlet_name>{$u/outlet_name/string()}</outlet_name>
      <outlet_ranking>{$u/outlet_ranking/string()}</outlet_ranking>
      <shop_id>{$u/shop_id/string()}</shop_id>
      <country_id>{$u/country_id/string()}</country_id>
      <permission_id>{$u/permission_id/string()}</permission_id>
      <permission_name>{
           for $p in collection("AP_Mobility_Dev/permission.xml")//resources/permission
           where $u/permission_id = $p/permission_id
           return $p/permission_name/string()
      }</permission_name>
      <password>{$u/password/string()}</password>
    </user>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbinsert-category-user")
  %rest:POST
  %rest:form-param("category_user_id","{$category_user_id}","")
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("user_id","{$user_id}","")
  function page:wbinsertCategoryUser($category_user_id as xs:string,$category_id as xs:string,$user_id as xs:string)
{
 for $x in collection("AP_Mobility_Dev/category_user.xml")//resources
 return insert nodes(
   <category_user>
     <category_user_id>{$category_user_id}</category_user_id>
     <category_id>{$category_id}</category_id>
     <user_id>{$user_id}</user_id>
   </category_user>
   ) into $x
};
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateUser")
  %rest:POST
  %rest:form-param("userName","{$userName}","")
  function page:postinsert($userName as xs:string)
{
   let $JsonToXML := json:parse($userName)
      let $Node := (
        for $element in $JsonToXML/json/users/_
        return
          <user>
            <user_id>{$element/userID/text()}</user_id>
            <user_name>{$element/userName/text()}</user_name>
            <description>{$element/description/text()}</description>
            <full_name>{$element/fullName/text()}</full_name>
             <phone_no>{$element/phoneNo/text()}</phone_no>
             <gender>{$element/gender/text()}</gender>
             <activation>{$element/activation/text()}</activation>
              <start_working_date>{$element/startWorkingDate/text()}</start_working_date>
              <date_of_birth>{$element/dateOfBirth/text()}</date_of_birth>
              <email>{$element/email/text()}</email>
              <promoter_ranking>{$element/promoterRanking/text()}</promoter_ranking>
              <outlet_name>{$element/outletName/text()}</outlet_name>
              <outlet_ranking>{$element/outletRanking/text()}</outlet_ranking>
             <shop_id>{$element/shopId/text()}</shop_id>
             <country_id>{
               for $shopInfo in collection("AP_Mobility_Dev/shop.xml")//resources/shop
               for $branchInfo in collection("AP_Mobility_Dev/branch.xml")//resources/branch
               for $cityInfo in collection("AP_Mobility_Dev/city.xml")//resources/city
               for $provinceInfo in collection("AP_Mobility_Dev/province.xml")//resources/province
               for $areaInfo in collection("AP_Mobility_Dev/area.xml")//resources/area
               for $countryInfo in collection("AP_Mobility_Dev/country.xml")//resources/country
               where $shopInfo/shop_id = $element/shopId
                 and $branchInfo/branch_id = $shopInfo/branch_id
                 and $cityInfo/city_id = $branchInfo/city_id
                 and $provinceInfo/province_id = $cityInfo/province_id
                 and $areaInfo/area_id = $provinceInfo/area_id
                 and $countryInfo/country_id = $areaInfo/country_id 
               return $countryInfo/country_id/text()
             }</country_id>
             <permission_id>{$element/permissionId/text()}</permission_id>
             <password>{$element/password/text()}</password>
          </user>
      )
      for $x in  collection("AP_Mobility_Dev/user.xml")//resources
      return insert node $Node as last into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetCategoryNameByUsername")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  function page:wbgetCategoryNameByUsername($user_id as xs:string) 
{
let $category_user_Infor:=(
  for $x in collection("AP_Mobility_Dev/category_user.xml")//resources/category_user
  where $x/user_id=$user_id
return 
<result>
  <category_user_id>{$x/category_user_id/text()}</category_user_id>
  <category_id>{$x/category_id/text()}</category_id>
  <user_id>{$x/user_id/text()}</user_id>
</result>
)
for $category in $category_user_Infor
return 
<result>
  <category_user_id>{$category/category_user_id/text()}</category_user_id>
  <category_id>{$category/category_id/text()}</category_id>
  <user_id>{$category/user_id/text()}</user_id>
  <category_name>
  {
    for $c in collection("AP_Mobility_Dev/category.xml")//resources/category
    where $c/category_id=$category/category_id
    return 
    $c/category_name/text()
  }
  </category_name>
  <level>
  {
    for $c in collection("AP_Mobility_Dev/category.xml")//resources/category
    where $c/category_id=$category/category_id
    return 
    $c/level/text()
  }
  </level>
  </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetCategoryIdByUser")
  %rest:POST
  %rest:form-param("user_name","{$user_name}","")
  function page:wbgetCategoryIdByUsername($user_name as xs:string) 
{
 for $x in collection("AP_Mobility_Dev/category_user.xml")//resources/category_user
 where $x/user_id=$user_name
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetPermissionIdNameIntoDropdowlist")
  %rest:GET
  function page:getPermissionIdNameIntoDropdowlist() 
{
  for $p in collection("AP_Mobility_Dev/permission.xml")//resources/permission
   return 
   <result>
     <permission_id>{$p/permission_id/text()}</permission_id>
     <permission_name>{$p/permission_name/text()}</permission_name>
   </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetShopIdNameIntoDropdowlist")
  %rest:GET
  function page:getShopIdNameIntoDropdowlist() 
{
  for $p in collection("AP_Mobility_Dev/shop.xml")//resources/shop
   return 
   <result>{$p/shop_id}{$p/shop_name}</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllUser")
  %rest:GET
 function page:viewAllUser() 
{
 for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
 order by $x/full_name ascending
   return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbresGetAlluserName")
  %rest:GET
 function page:resGetAlluserName() 
{
 for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
   return $x/user_name
};
declare
  %rest:path("/AP_Mobility_Dev/wbviewuserpv")
  %rest:GET
 function page:viewuserpv() 
{
 for $x in db:open("AP_Mobility_Dev")//userpvlist
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewUserById")
  %rest:POST
  %rest:form-param("user_name","{$user_name}","")
  function page:viewUserById($user_name as xs:string) 
{
 for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
 where $x/user_name=$user_name
 return
 <result>
   <user_id>{$x/user_id/text()}</user_id>
   <user_name>{$x/user_name/text()}</user_name>
   <password>{$x/password/text()}</password>
   <full_name>{$x/full_name/text()}</full_name>
   <description>{$x/description/text()}</description>
   <permission_id>{$x/permission_id/text()}</permission_id>
   <phone_no>{$x/phone_no/text()}</phone_no>
   <shop_id>{$x/shop_id/text()}</shop_id>
   <gender>{$x/gender/text()}</gender>
   <start_working_date>{$x/start_working_date/text()}</start_working_date>
   <date_of_birth>{$x/date_of_birth/text()}</date_of_birth>
   <email>{$x/email/text()}</email>
   <promoter_ranking>{$x/promoter_ranking/text()}</promoter_ranking>
   <activation>{$x/activation/text()}</activation>
   <outlet_name>{$x/outlet_name/text()}</outlet_name>
   <outlet_ranking>{$x/outlet_ranking/text()}</outlet_ranking>
   <country_id>{$x/country_id/text()}</country_id>
</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-User-By-shop_id")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  function page:wbgetUserByshopid($shop_id as xs:string) 
{
 for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
 where $x/shop_id =$shop_id
 return $x/user_name
};

declare
  %rest:path("/AP_Mobility_Dev/wbresGetAlluserNameNotLikeId")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  function page:resGetAlluserNameNotLikeId($user_id as xs:string) 
{
 for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
 where $x/user_id!=$user_id
 return $x/user_name
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateUser")
  %rest:POST
 %rest:form-param("user_id","{$user_id}","")
  %rest:form-param("user_name","{$user_name}","")
  %rest:form-param("password","{$password}","")
  %rest:form-param("full_name","{$full_name}","")
  %rest:form-param("phone_no","{$phone_no}","")
  %rest:form-param("shop_id","{$shop_id}","")
  %rest:form-param("permission_id","{$permission_id}","")
  function page:updateUser($user_id as xs:string,$user_name as xs:string,$password as xs:string,$full_name as xs:string,$phone_no as xs:string,$shop_id as xs:string,$permission_id as xs:string)
{
for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
where $x/user_id=$user_id
  return (
     replace value of node $x/user_name with $user_name,
     replace value of node $x/password with $password,
     replace value of node $x/full_name with $full_name,
     replace value of node $x/phone_no with $phone_no,
     replace value of node $x/shop_id with $shop_id,
     replace value of node $x/permission_id with $permission_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_insertCategory_User")
  %rest:POST
  %rest:form-param("category_user_id","{$category_user_id}","")
  %rest:form-param("user_id","{$user_id}","")
  %rest:form-param("category_id","{$category_id}","")
  function page:wb_insertCategory_User($category_user_id as xs:string,$user_id as xs:string,$category_id as xs:string)
{
for $x in collection("AP_Mobility_Dev/category_user.xml")//resources
return insert nodes(
  <category_user>
      <category_user_id>{$category_user_id}</category_user_id>
      <user_id>{$user_id}</user_id>
      <category_id>{$category_id}</category_id>
  </category_user>
)
 into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteUser")
  %rest:POST
  %rest:form-param("user_name","{$user_name}","")
  function page:postdelete($user_name as xs:string)
{
for $x in collection("AP_Mobility_Dev/user.xml")//resources/user
where $x/user_name=$user_name
  return delete nodes $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteCategory_user")
  %rest:POST
  %rest:form-param("user_name","{$user_name}","")
  function page:wb_deleteCategory_userstdelete($user_name as xs:string)
{
for $x in collection("AP_Mobility_Dev/category_user.xml")//resources/category_user
where $x/user_id=$user_name
  return delete nodes $x
};
<html/>
usertype:
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateuser_type")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("name","{$name}","no mss")
  %rest:form-param("description","{$description}","no passwd")
  function output:postinsert($id as xs:string,$name as xs:string,$description as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//user_typelist
 return insert nodes(<user_type id='{$id}'><name>{$name}</name><description>{$description}</description></user_type>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewuser_type")
  %rest:GET
 function output:viewuser_type() 
{
  
 for $x in db:open("AP_Mobility_Dev")//user_typelist
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateuser_type")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("name","{$name}","no mss")
  %rest:form-param("description","{$description}","no passwd")
  function output:postupdate($id as xs:string,$name as xs:string,$description as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//user_typelist/user_type[@id=$id]
  return (
     replace value of node $x/name with $name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteuser_type")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  function output:postdelete($id as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//user_typelist/user_type[@id=$id]
  return delete nodes $x
};
<html/>
user_web:
(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare namespace juicers="http://basex.org/modules/session";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";

(: declare variable $dbName := "AP_Mobility_Dev"; :)
declare variable $dbName := (
    for $configInfo in doc("../config.xml")//resources/config
    return $configInfo/database_name/string()
    );


 declare
  %rest:path("/AP_Mobility_Dev/wb-get-Permission-User-Web-By-Id")
  %rest:POST
  %rest:form-param("user_id","{$GID}","")
  function page:wbviewUserById($GID as xs:string) 
{
    for $userWebInfo in  db:open($dbName,"user_web.xml")//resources/user_web 
    where $userWebInfo/user_id=$GID
    return ( 
      for $permissionInfo in  db:open($dbName,"permission.xml")//resources/permission
      where $userWebInfo/permission_id = $permissionInfo/permission_id
      return $permissionInfo/permission_id
    )
};

declare
  %rest:path("/AP_Mobility_Dev/wb-get-User-Web-List")
  %rest:GET
  function page:wbgetUserWebList() 
{
   for $userWebInfo in  db:open($dbName,"user_web.xml")//resources/user_web
   return   
      <user_web>
        <user_id>{$userWebInfo/user_id/text()}</user_id>
        <user_name>{$userWebInfo/user_name/text()}</user_name>
        <description>{$userWebInfo/description/text()}</description>
        <full_name>{$userWebInfo/full_name/text()}</full_name>
        <phone_no>{$userWebInfo/phone_no/text()}</phone_no>
        <gender>{$userWebInfo/gender/text()}</gender>
        <activation>{$userWebInfo/activation/text()}</activation>
        <start_working_date>{$userWebInfo/start_working_date/text()}</start_working_date>
        <date_of_birth>{$userWebInfo/date_of_birth/text()}</date_of_birth>
        <email>{$userWebInfo/email/text()}</email>
        <permission_id>{$userWebInfo/permission_id/text()}</permission_id>
        <permission_name>{
             for $permissionInfo in collection("AP_Mobility_Dev/permission.xml")//resources/permission
             where $permissionInfo/permission_id = $userWebInfo/permission_id
             return $permissionInfo/permission_name/string()
        }</permission_name>
        <password>{$userWebInfo/password/text()}</password>
        <country_id>{$userWebInfo/country_id/text()}</country_id>
      </user_web>
};

declare
  %rest:path("/AP_Mobility_Dev/wb-get-User-By-ID")
  %rest:POST
  %rest:form-param("user_id","{$idUser}","")
  function page:viewUserById($idUser as xs:string) 
{
 for $userWebInfo in collection("AP_Mobility_Dev/user_web.xml")//resources/user_web
 where $userWebInfo/user_id=$idUser
 return
   <result>
     <user_id>{$userWebInfo/user_id/text()}</user_id>
     <user_name>{$userWebInfo/user_name/text()}</user_name>
     <description>{$userWebInfo/description/text()}</description>
     <full_name>{$userWebInfo/full_name/text()}</full_name>
     <phone_no>{$userWebInfo/phone_no/text()}</phone_no>
     <gender>{$userWebInfo/gender/text()}</gender>
     <activation>{$userWebInfo/activation/text()}</activation>
     <start_working_date>{$userWebInfo/start_working_date/text()}</start_working_date>
     <date_of_birth>{$userWebInfo/date_of_birth/text()}</date_of_birth>
     <email>{$userWebInfo/email/text()}</email>
     <permission_id>{$userWebInfo/permission_id/text()}</permission_id>
     <password>{$userWebInfo/password/text()}</password>
     <country_id>{$userWebInfo/country_id/text()}</country_id>
     <country_name>{
             for $countryInfo in collection("AP_Mobility_Dev/country.xml")//resources/country
             where $countryInfo/country_id = $userWebInfo/country_id
             return $countryInfo/country_name/string()
     }</country_name>
    </result>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-Update-User-Web")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  %rest:form-param("user_name","{$user_name}","")
  %rest:form-param("password","{$password}","")
  %rest:form-param("full_name","{$full_name}","")
  %rest:form-param("phone_no","{$phone_no}","")
  %rest:form-param("permission_id","{$permission_id}","")
  %rest:form-param("gender","{$gender}","")
  %rest:form-param("start_working_date","{$startworkingdate}","")
  %rest:form-param("date_of_birth","{$dob}","")
  %rest:form-param("email","{$email}","")
  %rest:form-param("activation","{$activation}","")
  %rest:form-param("description","{$description}","")
  function page:updateUser($user_id as xs:string, $user_name as xs:string, $password as xs:string,
                           $full_name as xs:string, $phone_no as xs:string,
                           $permission_id as xs:string, $gender as xs:string,
                           $startworkingdate as xs:string, $dob as xs:string, $email as xs:string,
                           $activation as xs:string, $description as xs:string)
{
  for $userWebInfo in collection("AP_Mobility_Dev/user_web.xml")//resources/user_web
  where $userWebInfo/user_id=$user_id
  return (
     replace value of node $userWebInfo/user_name with $user_name,
     replace value of node $userWebInfo/password with $password,
     replace value of node $userWebInfo/full_name with $full_name,
     replace value of node $userWebInfo/phone_no with $phone_no,
     replace value of node $userWebInfo/description with $description,
     replace value of node $userWebInfo/permission_id with $permission_id,
     replace value of node $userWebInfo/gender with $gender,
     replace value of node $userWebInfo/start_working_date with $startworkingdate,
     replace value of node $userWebInfo/date_of_birth with $dob,
     replace value of node $userWebInfo/email with $email,
     replace value of node $userWebInfo/activation with $activation
   )
};

declare
  %rest:path("/AP_Mobility_Dev/wb-Get-Web-User-Diff-User-Id")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  function page:getWebUserDiffUserId($user_id as xs:string) 
{
  for $userWebInfo in collection("AP_Mobility_Dev/user_web.xml")//resources/user_web
  where $userWebInfo/user_id!=$user_id
  return $userWebInfo/user_name
};

declare
  %rest:path("/AP_Mobility_Dev/wb-Get-Web-User-Name")
  %rest:GET
  function page:resGetAlluserName() 
{
  for $userWebInfo in collection("AP_Mobility_Dev/user_web.xml")//resources/user_web
  return $userWebInfo/user_name
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-Create-User-Web")
  %rest:POST
  %rest:form-param("userName","{$userName}","")
  function page:postinsert($userName as xs:string)
{
   let $JsonToXML := json:parse($userName)
      let $Node := (
        for $element in $JsonToXML/json/users/_
        return
          <user_web>
            <user_id>{$element/userID/text()}</user_id>
            <user_name>{$element/userName/text()}</user_name>
            <description>{$element/description/text()}</description>
            <full_name>{$element/fullName/text()}</full_name>
            <phone_no>{$element/phoneNo/text()}</phone_no>
            <gender>{$element/gender/text()}</gender>
            <activation>{$element/activation/text()}</activation>
            <start_working_date>{$element/startWorkingDate/text()}</start_working_date>
            <date_of_birth>{$element/dateOfBirth/text()}</date_of_birth>
            <email>{$element/email/text()}</email>
            <country_id>{$element/country_id/text()}</country_id>
            <permission_id>{$element/permissionId/text()}</permission_id>
            <password>{$element/password/text()}</password>
          </user_web>
      )
      for $userWebInfo in  collection("AP_Mobility_Dev/user_web.xml")//resources
      return insert node $Node as last into $userWebInfo
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-delete-User-Web")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  function page:postdelete($user_id as xs:string)
{
  for $userWebInfo in collection("AP_Mobility_Dev/user_web.xml")//resources/user_web
  where $userWebInfo/user_id=$user_id
  return delete nodes $userWebInfo
};
<html/>
transactiondata:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreatetransaction_data")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("transaction_id","{$transaction_id}","no transaction_id")
  %rest:form-param("model_id","{$model_id}","no model_id")
  %rest:form-param("brand_id","{$brand_id}","no brand_id")
  %rest:form-param("serialno","{$serialno}","no serialno")
  %rest:form-param("qty","{$qty}","no qty")
  %rest:form-param("price","{$price}","no price")
  %rest:form-param("remark1","{$remark1}","no remark1")
  %rest:form-param("remark2","{$remark2}","no remark2")
  %rest:form-param("image","{$image}","no image")
  %rest:form-param("imageurl","{$imageurl}","no imageurl")
  function page:postinsert($id as xs:string,$transaction_id as xs:string,$model_id as xs:string,$brand_id as xs:string,
  $serialno as xs:string,$qty as xs:string,$price as xs:string,$remark1 as xs:string,
  $remark2 as xs:string,$image as xs:string,$imageurl as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//transaction_datalist
 return insert nodes(<transaction_data  id='{$id}' transaction_id='{$transaction_id}' model_id='{$model_id}' brand_id='{$brand_id}'>
 <serialno>{$serialno}</serialno>
 <qty>{$qty}</qty>
 <price>{$price}</price>
 <remark1>{$remark1}</remark1>
 <remark2>{$remark2}</remark2>
 <image>{$image}</image>
 <imageurl>{$imageurl}</imageurl></transaction_data >
) into $x 
};


declare
  %rest:path("/AP_Mobility_Dev/wbget-Transaction_Data-By-interest_features")
  %rest:POST
  %rest:form-param("interest_features","{$interest_features}","")
  function output:getTransactionDataByInterestfeatures($interest_features as xs:string) 
{
 for $u in db:open($dbName,"transaction_data.xml")//resources/transaction_data 
 where $u/interest_features=$interest_features
 return $u
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Transaction_Data-By-brand_id")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  function output:wbgetShopByDealerId($brand_id as xs:string) 
{
 for $u in db:open($dbName,"transaction_data.xml")//resources/transaction_data 
 where $u/brand_id=$brand_id
 return $u
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewtransaction_data")
  %rest:GET
  function page:viewtransaction_data() 
{
 for $x in db:open("AP_Mobility_Dev")//transaction_datalist
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdatetransaction_data")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("transaction_id","{$transaction_id}","no transaction_id")
  %rest:form-param("model_id","{$model_id}","no model_id")
  %rest:form-param("brand_id","{$brand_id}","no brand_id")
  %rest:form-param("serialno","{$serialno}","no serialno")
  %rest:form-param("qty","{$qty}","no qty")
  %rest:form-param("price","{$price}","no price")
  %rest:form-param("remark1","{$remark1}","no remark1")
  %rest:form-param("remark2","{$remark2}","no remark2")
  %rest:form-param("image","{$image}","no image")
  %rest:form-param("imageurl","{$imageurl}","no imageurl")
  function page:postupdate($id as xs:string,$transaction_id as xs:string,$model_id as xs:string,$brand_id as xs:string,
  $serialno as xs:string,$qty as xs:string,$price as xs:string,$remark1 as xs:string,
  $remark2 as xs:string,$image as xs:string,$imageurl as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//transaction_datalist/transaction_data[@id=$id]
  return (
     replace value of node $x/@transaction_id with $transaction_id,
     replace value of node $x/@model_id with $model_id,
     replace value of node $x/@brand_id with $brand_id,
     replace value of node $x/serialno with $serialno,
     replace value of node $x/qty with $qty,
     replace value of node $x/price with $price,
     replace value of node $x/remark1 with $remark1,
     replace value of node $x/remark2 with $remark2,
     replace value of node $x/image with $image,
     replace value of node $x/imageurl with $imageurl
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeletetransaction_data")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  function page:postdelete($id as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//transaction_datalist/transaction_data[@id=$id]
  return delete nodes $x
};
<html/>
transaction_type:
<resources type="document" file_name="transaction_type">
  <transaction_type>
    <transaction_type_id>1</transaction_type_id>
    <transaction_type_name>TransactionType1</transaction_type_name>
    <description>The first transaction type.</description>
  </transaction_type>
  <transaction_type>
    <transaction_type_id>2</transaction_type_id>
    <transaction_type_name>TransactionType2</transaction_type_name>
    <description>The second transaction type.</description>
  </transaction_type>
</resources>
transaction:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreatetransaction")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("shop_id","{$shop_id}","no shop_id")
  %rest:form-param("promoter_id","{$promoter_id}","no promoter_id")
  %rest:form-param("transaction_type_id","{$transaction_type_id}","no transaction_type_id")
  %rest:form-param("category1","{$category1}","no category1")
  %rest:form-param("category2","{$category2}","no category2")
  %rest:form-param("category3","{$category3}","no category3")
  %rest:form-param("sale_date","{$sale_date}","no sale_date")
  %rest:form-param("register_date","{$register_date}","no register_date")
  function page:postinsert($id as xs:string,$shop_id as xs:string,$promoter_id as xs:string,$transaction_type_id as xs:string,
  $category1 as xs:string,$category2 as xs:string,$category3 as xs:string,
  $sale_date as xs:string,$register_date as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//transactionlist
 return insert nodes(<transaction id='{$id}' shop_id='{$shop_id}' promoter_id='{$promoter_id}' transaction_type_id='{$transaction_type_id}' 
 category1='{$category1}' category2='{$category2}' category3='{$category3}'>
 <sale_date>{$sale_date}</sale_date>
 <register_date>{$register_date}</register_date></transaction>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewtransaction")
  %rest:GET
  function page:viewtransaction() 
{
 for $x in db:open("AP_Mobility_Dev")//transactionlist
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdatetransaction")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("shop_id","{$shop_id}","no shop_id")
  %rest:form-param("promoter_id","{$promoter_id}","no promoter_id")
  %rest:form-param("transaction_type_id","{$transaction_type_id}","no transaction_type_id")
  %rest:form-param("category1","{$category1}","no category1")
  %rest:form-param("category2","{$category2}","no category2")
  %rest:form-param("category3","{$category3}","no category3")
  %rest:form-param("sale_date","{$sale_date}","no sale_date")
  %rest:form-param("register_date","{$register_date}","no register_date")
  function page:postupdate($id as xs:string,$shop_id as xs:string,$promoter_id as xs:string,$transaction_type_id as xs:string,
  $category1 as xs:string,$category2 as xs:string,$category3 as xs:string,
  $sale_date as xs:string,$register_date as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//transactionlist/transaction[@id=$id]
  return (
     replace value of node $x/@shop_id with $shop_id,
     replace value of node $x/@promoter_id with $promoter_id,
     replace value of node $x/@transaction_type_id with $transaction_type_id,
     replace value of node $x/@category1 with $category1,
     replace value of node $x/@category2 with $category2,
     replace value of node $x/@category3 with $category3,
     replace value of node $x/sale_date with $sale_date,
     replace value of node $x/register_date with $register_date
   )
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Transaction-By-shop_id")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  function page:wbgetTransactionByshopid($shop_id as xs:string) 
{
 for $x in db:open($dbName,"transaction.xml")//resources/transaction
 where $x/shop_id =$shop_id
 return $x/transaction_id
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeletetransaction")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  function page:postdelete($id as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//transactionlist/transaction[@id=$id]
  return delete nodes $x
};
<html/>
shop:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateShop")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  %rest:form-param("shop_name","{$shop_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("branch_id","{$branch_id}","")
  %rest:form-param("dealer_id","{$dealer_id}","")
  function page:postinsert($shop_id as xs:string,$shop_name as xs:string,
  $description as xs:string,$branch_id as xs:string,$dealer_id as xs:string)
{
 for $x in db:open($dbName,"shop.xml")//resources
 return insert nodes(<shop>
 <shop_id>{$shop_id}</shop_id>
 <shop_name>{$shop_name}</shop_name>
 <description>{$description}</description>
 <branch_id>{$branch_id}</branch_id>
 <dealer_id>{$dealer_id}</dealer_id>
 </shop>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-Shop-By-Dealer")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  function page:viewShopByDealer($dealer_id as xs:string) 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop
 where $x/dealer_id=$dealer_id 
 order by $x/shop_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-Shop-By-Branch")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function page:viewShopByBranch($branch_id as xs:string) 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop
 where $x/branch_id=$branch_id 
 order by $x/shop_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewShopById")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  function page:viewShopById($shop_id as xs:string) 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop
 where $x/shop_id=$shop_id
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllShop")
  %rest:GET
 function page:viewAllShop() 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop
 order by $x/shop_name descending 
   return 
   <result>
   <shop_id>{$x/shop_id/text()}</shop_id>
   <shop_name>{$x/shop_name/text()}</shop_name>
   <description>{$x/description/text()}</description>
   <branch_id>{$x/branch_id/text()}</branch_id>
   <dealer_id>{$x/dealer_id/text()}</dealer_id>
   </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetAllShopName")
  %rest:GET
 function page:GetAllShopName() 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop 
 order by $x/shop_name descending 
 return $x/shop_name
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetAllShopNameNotLikeId")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  function page:GetAllShopNameNotLikeId($shop_id as xs:string) 
{
 for $x in db:open($dbName,"shop.xml")//resources/shop
 where $x/shop_id!=$shop_id 
 order by $x/shop_name descending 
 return $x/shop_name
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Shop-By-branch_id")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function output:wbgetShopByBranchId($branch_id as xs:string) 
{
 for $u in db:open($dbName,"shop.xml")//resources/shop 
 where $u/branch_id=$branch_id 
 order by $u/shop_name descending 
 return $u
};


declare
  %rest:path("/AP_Mobility_Dev/wbget-Shop-By-dealer_id")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  function output:wbgetShopByDealerId($dealer_id as xs:string) 
{
 for $u in db:open($dbName,"shop.xml")//resources/shop 
 where $u/dealer_id=$dealer_id 
 order by $u/shop_name descending 
 return $u
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewJoinShopBranchDealer")
  %rest:GET
  function page:viewJoinShopBranchDealer() 
{	
  for $shopInfor in db:open($dbName,"shop.xml")//resources/shop
       return 
       <result>
         <shop_id>{$shopInfor/shop_id/text()}</shop_id>
         <shop_name>{$shopInfor/shop_name/text()}</shop_name>
         <description>{$shopInfor/description/text()}</description>
         <branch_id>{$shopInfor/branch_id/text()}</branch_id>
         <branch_name>
         {
          for $br in  db:open($dbName,"branch.xml")//resources/branch
          where $br/branch_id=$shopInfor/branch_id
          return $br/branch_name/text()
         }
         </branch_name>
         <dealer_id>{$shopInfor/dealer_id/text()}</dealer_id>
         <dealer_name>
         {
          for $br in  db:open($dbName,"dealer.xml")//resources/dealer
          where $br/dealer_id=$shopInfor/dealer_id
          return $br/dealer_name/text()
         }
         </dealer_name>
        </result>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateShop")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  %rest:form-param("shop_name","{$shop_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("branch_id","{$branch_id}","branch_id")
  %rest:form-param("dealer_id","{$dealer_id}","dealer_id")
  function page:updateShop($shop_id as xs:string,$shop_name as xs:string,
  $description as xs:string,$branch_id as xs:string,$dealer_id as xs:string)
{
for $x in db:open($dbName,"shop.xml")//resources/shop
where $x/shop_id=$shop_id
  return (
     replace value of node $x/shop_name with $shop_name,
     replace value of node $x/description with $description,
     replace value of node $x/branch_id with $branch_id,
     replace value of node $x/dealer_id with $dealer_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteShop")
  %rest:POST
  %rest:form-param("shop_id","{$shop_id}","")
  function page:postdelete($shop_id as xs:string)
{
for $x in db:open($dbName,"shop.xml")//resources/shop
where $x/shop_id=$shop_id
  return delete nodes $x
};
<html/>
saleTarget:

(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

(: get Main list Sale Target:)
declare
  %rest:path("/AP_Mobility_Dev/wb-view-All-Sale-Target")
  %rest:GET
 function page:wbviewAllSalesTarget() 
{
 for $x in db:open($dbName,"sale_target.xml")//resources/sale_target
  return
  <result>
  <sale_target_id>{$x/sale_target_id/text()}</sale_target_id>
  <category_id>{$x/category_id/text()}</category_id>
  <category_name>
  {
     for $c in db:open($dbName,"category.xml")//resources/category
     where $c/category_id=$x/category_id
     return 
     $c/category_name/text()
  }
  </category_name>
  <user_id>{$x/user_id/text()}</user_id>
  <user_name>
  {
     for $u in db:open($dbName,"user.xml")//resources/user
     where $u/user_id=$x/user_id
     return 
     $u/full_name/text()
  }
  </user_name>
  <target>{$x/target/text()}</target>
  <month>{$x/month/text()}</month>
  </result>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-insert-SaleTarget")
  %rest:POST
  %rest:form-param("target_id","{$target_id}","")
  %rest:form-param("month","{$month}","")
  %rest:form-param("user_id","{$user_id}","")
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("target","{$target}","")
  function page:wbInsertSaleTarget($target_id as xs:string,$month as xs:string,$category_id as xs:string,$user_id as xs:string, $target as xs:string)
{
 for $x in db:open($dbName,"sale_target.xml")//resources
 return insert nodes(<sale_target>
 <sale_target_id>{$target_id}</sale_target_id>
 <category_id>{$category_id}</category_id>
 <user_id>{$user_id}</user_id>
 <target>{$target}</target>
 <month>{$month}</month>
 </sale_target>) into $x 
};



(: Get dropdownlist promoter, get by area.:)
declare
  %rest:path("/AP_Mobility_Dev/wb-get-Category-By-Promoter")
  %rest:POST
  %rest:form-param("promoter_id","{$promoter_id}","")
 function page:wbgetCategoryByPromoter($promoter_id as xs:string) 
 {
 for $x in db:open($dbName,"category_user.xml")//resources/category_user
 where $x/user_id=$promoter_id
  return 
  <result>
    <category_id>{$x/category_id/text()}</category_id>
    <category_name>{
      for $c in db:open($dbName,"category.xml")//resources/category
      where $c/category_id=$x/category_id
      return
      $c/category_name/text()
    }</category_name>
  </result>
 };
 
(: Get dropdownlist promoter, get by area.:)
declare
  %rest:path("/AP_Mobility_Dev/wb-get-List-Promoter-By-Area")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
 function page:wbgetListPromoterByArea($area_id as xs:string) 
 {
let $ProvinceId:=(
   for $p in db:open($dbName,"province.xml")//resources/province
   where $p/area_id=$area_id
   return $p/province_id 
 )
let $cityId:=(
   for $c in db:open($dbName,"city.xml")//resources/city
   where $c/province_id=$ProvinceId
   return $c/city_id 
 )
 let $branchId:=(
   for $b in db:open($dbName,"branch.xml")//resources/branch
   where $b/city_id=$cityId
   return $b/branch_id 
 )
 let $shopId:=(
 for $s in collection("AP_Mobility_Dev/shop.xml")//resources/shop
   where $s/branch_id=$branchId
   return $s/shop_id 
 )
 let $userId:=(for $u in db:open($dbName,"user.xml")//resources/user
   where $u/shop_id=$shopId
   return $u/user_id 
 )
 let $promoterInfor:=(
 for $cu in db:open($dbName,"category_user.xml")//resources/category_user
   where $cu/user_id=$userId
   return 
  <result>
  <promoter_id>{$cu/user_id/text()}</promoter_id>
  <promoter_name>{
    for $pro in db:open($dbName,"user.xml")//resources/user
   where $pro/user_id=$cu/user_id
   return $pro/full_name/text()
  }</promoter_name>
  </result>
)
return 
for $result in $promoterInfor
order by $result/promoter_name ascending
return 
<result>
<promoter_id>{$result/promoter_id/text()}</promoter_id>
  <promoter_name>
  {$result/promoter_name/text()}
  </promoter_name>
</result>
};

(: get 
declare
  %rest:path("/AP_Mobility_Dev/wb-view-All-Promoter-By-Category")
  %rest:POST
  %rest:form-param("user_id","{$user_id}","")
  function page:wbViewAllPromoterByCategory($user_id as xs:string) 
{
 for $x in db:open($dbName,"category_user.xml")//resources/category_user
 where $x/user_id=$user_id
 return $x
};:)

(: get all saletarget by id, for editing:)
declare
  %rest:path("/AP_Mobility_Dev/wb-Get-Saletarget-By-Id")
  %rest:POST
  %rest:form-param("target_id","{$target_id}","")
 function output:viewareaById($target_id as xs:string) 
{
 for $x in db:open($dbName,"sale_target.xml")//resources/sale_target
 where $x/sale_target_id=$target_id
 return $x
};


(: delete action:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-delete-SaleTarget")
  %rest:POST
  %rest:form-param("target_id","{$target_id}","")
  function page:wbdeleteSaleTarget($target_id as xs:string)
{
for $x in db:open($dbName,"sale_target.xml")//resources/sale_target
where $x/sale_target_id=$target_id
  return delete nodes $x
};


(: update action:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-Update-Saletarget")
  %rest:POST
  %rest:form-param("target_id","{$target_id}","")
  %rest:form-param("month","{$month}","")
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("user_id","{$user_id}","")
  %rest:form-param("target","{$target}","")
  function output:wbUpdateSaletarget($target_id as xs:string,$month as xs:string,$category_id as xs:string,$user_id as xs:string, $target as xs:string)
{
for $x in db:open($dbName,"sale_target.xml")//resources/sale_target
 where $x/sale_target_id=$target_id
  return (
     replace value of node $x/month with $month,
     replace value of node $x/category_id with $category_id,
     replace value of node $x/user_id with $user_id,
     replace value of node $x/target with $target
   )
};

<html/>
reports:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
%rest:path("/AP_Mobility_Dev/wbviewDrawReport")
%rest:GET
function page:viewDrawReport() 
{
  let $transactionInfor:=(
   for $td in db:open($dbName,"transaction_data.xml")//resources/transaction_data
       return 
       <result>
        <transaction_id>{$td/transaction_id/text()}</transaction_id>
        <price>{$td/price/text()}</price> 
        <qty>{$td/qty/text()}</qty>
        <model_id>{$td/model_id/text()}</model_id>
        <brand_id>{$td/brand_id/text()}</brand_id>
        <sales_date>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/sales_date/text()
        }
        </sales_date>
        <shop_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/shop_id/text()
        }
        </shop_id>
        <transaction_type_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/transaction_type_id/text()
        }
        </transaction_type_id>
         <promoter_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/user_id/text()
        }
        </promoter_id>
        <category1_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/category_level_one_id/text()
        }
        </category1_id>
        <category2_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/category_level_two_id/text()
        }
        </category2_id>
       </result> 
   )
   return 
   let $transactionInforWithBranchDealer:=(
   for $transactionInforWith in $transactionInfor
   return 
   <result>
        <transaction_id>{$transactionInforWith/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWith/price/text()}</price> 
        <qty>{$transactionInforWith/qty/text()}</qty>
        <model_id>{$transactionInforWith/model_id/text()}</model_id>
        <brand_id>{$transactionInforWith/brand_id/text()}</brand_id>
        <model_name>
        {
          for $m in db:open($dbName,"model.xml")//resources/model
          where $m/model_id=$transactionInforWith/model_id
          return
          $m/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWith/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWith/shop_id/text()}</shop_id>
        <transaction_type_id>{$transactionInforWith/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$transactionInforWith/promoter_id/text()}</promoter_id>
        <category1_id>{$transactionInforWith/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWith/category2_id/text()}</category2_id>
        <shop_name>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/shop_name/text()
        }
        </shop_name>
        <dealer_id>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/dealer_id/text()
        }
        </dealer_id>
         <branch_id>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/branch_id/text()
        }
        </branch_id>
   </result>
   )
   return 
    let $transactionInforWithCityChannel2:=(
   for $transactionInforWithCityChannel in $transactionInforWithBranchDealer
   return    
   <result>
        <transaction_id>{$transactionInforWithCityChannel/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWithCityChannel/price/text()}</price> 
        <qty>{$transactionInforWithCityChannel/qty/text()}</qty>
        <model_id>{$transactionInforWithCityChannel/model_id/text()}</model_id>
        <brand_id>{$transactionInforWithCityChannel/brand_id/text()}</brand_id>
        <model_name>
        {
          $transactionInforWithCityChannel/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWithCityChannel/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWithCityChannel/shop_id/text()}</shop_id>
        <transaction_type_id>{$transactionInforWithCityChannel/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$transactionInforWithCityChannel/promoter_id/text()}</promoter_id>
         <category1_id>{$transactionInforWithCityChannel/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWithCityChannel/category2_id/text()}</category2_id>
        <shop_name>
        {
          $transactionInforWithCityChannel/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$transactionInforWithCityChannel/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          for $dl in db:open($dbName,"dealer.xml")//resources/dealer
          where $dl/dealer_id=$transactionInforWithCityChannel/dealer_id
          return
          $dl/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          for $dl in db:open($dbName,"dealer.xml")//resources/dealer
          where $dl/dealer_id=$transactionInforWithCityChannel/dealer_id
          return
          $dl/channel_id/text()
        }
        </channel_id>
         <branch_id>
        {
          $transactionInforWithCityChannel/branch_id/text()
        }
        </branch_id>
        <branch_name>{
          for $br in db:open($dbName,"branch.xml")//resources/branch
          where $br/branch_id=$transactionInforWithCityChannel/branch_id
          return
          $br/branch_name/text()
        }
        </branch_name>
        <city_id>{
        for $br in db:open($dbName,"branch.xml")//resources/branch
          where $br/branch_id=$transactionInforWithCityChannel/branch_id
          return
          $br/city_id/text()
        }
        </city_id>
   </result>
 )
 return let $transactionInforWithProvinceChannel:=(
    for $transactionInforWithCityChannelInfor in $transactionInforWithCityChannel2
   return 
   <result>
   <transaction_id>{$transactionInforWithCityChannelInfor/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWithCityChannelInfor/price/text()}</price> 
        <qty>{$transactionInforWithCityChannelInfor/qty/text()}</qty>
        <model_id>{$transactionInforWithCityChannelInfor/model_id/text()}</model_id>
        <brand_id>{$transactionInforWithCityChannelInfor/brand_id/text()}</brand_id>
        <model_name>
        {
          $transactionInforWithCityChannelInfor/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWithCityChannelInfor/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWithCityChannelInfor/shop_id/text()}</shop_id>
        <promoter_id>{$transactionInforWithCityChannelInfor/promoter_id/text()}</promoter_id>
        <category1_id>{$transactionInforWithCityChannelInfor/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWithCityChannelInfor/category2_id/text()}</category2_id>
        <shop_name>
        {
          $transactionInforWithCityChannelInfor/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$transactionInforWithCityChannelInfor/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          $transactionInforWithCityChannelInfor/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          $transactionInforWithCityChannelInfor/channel_id/text()
        }
        </channel_id>
        <channel_name>
        {
          for $ch in db:open($dbName,"channel.xml")//resources/channel
          where $ch/channel_id=$transactionInforWithCityChannelInfor/channel_id
          return
          $ch/channel_name/text()
        }
        </channel_name>
         <branch_id>
        {
          $transactionInforWithCityChannelInfor/branch_id/text()
        }
        </branch_id>
        <branch_name>{
           $transactionInforWithCityChannelInfor/branch_name/text()
        }
        </branch_name>
        <city_id>{
          $transactionInforWithCityChannelInfor/city_id/text()
        }
        </city_id>
        <transaction_type_id>{$transactionInforWithCityChannelInfor/transaction_type_id/text()}</transaction_type_id>
         <city_name>
        {
          for $ch in db:open($dbName,"city.xml")//resources/city
          where $ch/city_id=$transactionInforWithCityChannelInfor/city_id
          return
          $ch/city_name/text()
        }
        </city_name>
         <province_id>
        {
          for $ch in db:open($dbName,"city.xml")//resources/city
          where $ch/city_id=$transactionInforWithCityChannelInfor/city_id
          return
          $ch/province_id/text()
        }
        </province_id>
   </result>
 )
 return 
 let $inforWithAreaId:=(
   for $Infor in $transactionInforWithProvinceChannel
   return 
   <result>
    <transaction_id>{$Infor/transaction_id/text()}</transaction_id>
        <price>{$Infor/price/text()}</price> 
        <qty>{$Infor/qty/text()}</qty>
        <model_id>{$Infor/model_id/text()}</model_id>
        <brand_id>{$Infor/brand_id/text()}</brand_id>
        <model_name>
        {
          $Infor/model_name/text()
        }
        </model_name>
        <sales_date>{$Infor/sales_date/text()}</sales_date>
        <shop_id>{$Infor/shop_id/text()}</shop_id>
        <transaction_type_id>{$Infor/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$Infor/promoter_id/text()}</promoter_id>
        <category1_id>{$Infor/category1_id/text()}</category1_id>
        <category2_id>{$Infor/category2_id/text()}</category2_id>
        <shop_name>
        {
          $Infor/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$Infor/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          $Infor/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          $Infor/channel_id/text()
        }
        </channel_id>
        <channel_name>
        {
          $Infor/channel_name/text()
        }
        </channel_name>
         <branch_id>
        {
          $Infor/branch_id/text()
        }
        </branch_id>
        <branch_name>{
           $Infor/branch_name/text()
        }
        </branch_name>
        <city_id>{
          $Infor/city_id/text()
        }
        </city_id>
         <city_name>
        {
          $Infor/city_name/text()
        }
        </city_name>
         <province_id>
        {
          $Infor/province_id/text()
        }
        </province_id>
        <province_name>
        {
          for $pr in db:open($dbName,"province.xml")//resources/province
          where $pr/province_id=$Infor/province_id
          return
          $pr/province_name/text()
        }
        </province_name>
        <area_id>
        {
          for $pr in db:open($dbName,"province.xml")//resources/province
          where $pr/province_id=$Infor/province_id
          return
          $pr/area_id/text()
        }
        </area_id>
   </result>
 )
 return 
 let $ResultWithCountryInfor:=(
 for $Result in $inforWithAreaId
 return
 <result>
       <sales_date>{$Result/sales_date/text()}</sales_date>
       <country_id>
        {
          for $ar in db:open($dbName,"area.xml")//resources/area
          where $ar/area_id=$Result/area_id
          return
          $ar/country_id/text()
        }
        </country_id>
       <area_name>
        {
          for $ar in db:open($dbName,"area.xml")//resources/area
          where $ar/area_id=$Result/area_id
          return
          $ar/area_name/text()
        }
        </area_name>
        
         <category1_name>
        {
          for $ca in db:open($dbName,"category.xml")//resources/category
          where $ca/category_id=$Result/category1_id
          return
          $ca/category_name/text()
        }
        </category1_name>
        
        <category2_name>
        {
          for $ca in db:open($dbName,"category.xml")//resources/category
          where $ca/category_id=$Result/category2_id
          return
          $ca/category_name/text()
        }
        </category2_name>
        
         <branch_name>{
           $Result/branch_name/text()
        }
        </branch_name>
          <channel_name>
        {
          $Result/channel_name/text()
        }
        </channel_name>
        <dealer_name>{
          $Result/dealer_name/text()
        }
        </dealer_name>
          <shop_name>
        {
          $Result/shop_name/text()
        }
        </shop_name>
        <model_name>
        {
          $Result/model_name/text()
        }
        </model_name>
        <qty>{$Result/qty/text()}</qty>
        <price>{$Result/price/text()}</price> 
        <transaction_id>{$Result/transaction_id/text()}</transaction_id>
        <model_id>{$Result/model_id/text()}</model_id>
        <brand_id>{$Result/brand_id/text()}</brand_id>
        <shop_id>{$Result/shop_id/text()}</shop_id>
        <transaction_type_id>{$Result/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$Result/promoter_id/text()}</promoter_id>
        <category1_id>{$Result/category1_id/text()}</category1_id>
        <category2_id>{$Result/category2_id/text()}</category2_id>
        <dealer_id>
          {$Result/dealer_id/text()}
        </dealer_id>
       
        <channel_id>{
          $Result/channel_id/text()
        }
        </channel_id>
         <branch_id>
        {
          $Result/branch_id/text()
        }
        </branch_id>
        <city_id>{
          $Result/city_id/text()
        }
        </city_id>
         <city_name>
        {
          $Result/city_name/text()
        }
        </city_name>
         <province_id>
        {
          $Result/province_id/text()
        }
        </province_id>
        <province_name>
        {
          $Result/province_name/text()
        }
        </province_name>
        <area_id>
        {
          $Result/area_id/text()
        }
        </area_id>
        
 </result>
)
return 
for $ResultWithCountry in $ResultWithCountryInfor
where $ResultWithCountry/qty/text() !='0' and $ResultWithCountry/qty/text() !=''
order by $ResultWithCountry/sales_date/text() descending
return
<result>
       <sales_date>{$ResultWithCountry/sales_date/text()}</sales_date>
       <country_id>{$ResultWithCountry/country_id/text()}</country_id>
       <country_name>{
          for $co in db:open($dbName,"country.xml")//resources/country
          where $co/country_id=$ResultWithCountry/country_id
          return
          $co/country_name/text()
        }
        </country_name>
        <area_name>{$ResultWithCountry/area_name/text()}</area_name>
        <branch_name>{$ResultWithCountry/branch_name/text()}</branch_name>
        <channel_name>{$ResultWithCountry/channel_name/text()}</channel_name>
        <dealer_name>{$ResultWithCountry/dealer_name/text()}</dealer_name>
        <shop_name>{$ResultWithCountry/shop_name/text()}</shop_name>
        <model_name>{$ResultWithCountry/model_name/text()}</model_name>
        <qty>{$ResultWithCountry/qty/text()}</qty>
        <price>{$ResultWithCountry/price/text()}</price> 
        <transaction_id>{$ResultWithCountry/transaction_id/text()}</transaction_id>
        <model_id>{$ResultWithCountry/model_id/text()}</model_id>
        <brand_id>{$ResultWithCountry/brand_id/text()}</brand_id>
        <shop_id>{$ResultWithCountry/shop_id/text()}</shop_id>
        <transaction_type_id>{$ResultWithCountry/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$ResultWithCountry/promoter_id/text()}</promoter_id>
        <category1_id>{$ResultWithCountry/category1_id/text()}</category1_id>
        <category2_id>{$ResultWithCountry/category2_id/text()}</category2_id>
        <category1_name>{$ResultWithCountry/category1_name/text()}</category1_name>
        <category2_name>{$ResultWithCountry/category2_name/text()}</category2_name>
        <dealer_id>{$ResultWithCountry/dealer_id/text()}</dealer_id>
        <channel_id>{$ResultWithCountry/channel_id/text()}</channel_id>
         <branch_id>{$ResultWithCountry/branch_id/text()}</branch_id>
        <city_id>{$ResultWithCountry/city_id/text()}</city_id>
         <city_name>{$ResultWithCountry/city_name/text()}</city_name>
         <province_id>{$ResultWithCountry/province_id/text()}</province_id>
        <province_name>{$ResultWithCountry/province_name/text()}</province_name>
        <area_id>{$ResultWithCountry/area_id/text()}</area_id>
 </result>
 
};
declare
  %rest:path("/AP_Mobility_Dev/wb_viewAllTransactionType")
  %rest:GET
 function output:viewAllTransactionType() 
{
 for $x in db:open($dbName,"transaction_type.xml")//resources/transaction_type
 order by $x/transaction_type_name ascending
 return 
 <result>
 <transaction_type_id>{$x/transaction_type_id/text()}</transaction_type_id>
 <transaction_type_name>{$x/transaction_type_name/text()}</transaction_type_name>
 <description>{$x/description/text()}</description>
  </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getAllCategoryWithModel")
  %rest:GET
 function output:getAllCategoryWithModel() 
{
 let $cateWithHierarchyInfor:=(
for $c in db:open($dbName,"category.xml")//resources/category
where $c/level='1'
return 
<result>
<category_id>{$c/category_id/text()}</category_id>
<category_name>{$c/category_name/text()}</category_name>
<category_hierarchy_id>
{
  for $ch in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
  where $ch/category_id_level_one=$c/category_id
  return $ch/category_hierarchy_id/text()
}
</category_hierarchy_id>
</result>
)
return 
for $cateWithHierarchy in $cateWithHierarchyInfor
return 
<result>
<category_id>{$cateWithHierarchy/category_id/text()}</category_id>
<category_name>{$cateWithHierarchy/category_name/text()}</category_name>
<category_hierarchy_id>{$cateWithHierarchy/category_hierarchy_id/text()}</category_hierarchy_id>
<model_id>
{
  for $m in db:open($dbName,"model.xml")//resources/model
  where $m/model_id=$cateWithHierarchy/model_id
  return $m/model_id/text()
}
</model_id>
</result>
};

<html/>
purchaseReason:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreate-Purchase-Reason")
  %rest:POST
  %rest:form-param("purchaseReason_name","{$purchaseReason_name}","")
  function output:postinsert($purchaseReason_name as xs:string)
{
let $JsonToXML := json:parse($purchaseReason_name)
      let $Node := (
        for $element in $JsonToXML/json/purchaseReasons/_
        return
          <purchase_reason>
            <purchase_reason_id>{random:uuid()}</purchase_reason_id>
             <name>{$element/name/text()}</name>
             <description>{$element/description/text()}</description>
          </purchase_reason>
      )
      for $x in  db:open($dbName,"purchase_reason.xml")//resources
      return insert node $Node as last into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Transaction_Data-By-purchase_reason")
  %rest:POST
  %rest:form-param("purchase_reason","{$purchase_reason}","")
  function output:getTransactionDataByPurchaseReason($purchase_reason as xs:string) 
{
 for $u in collection("AP_Mobility_Dev/transaction_data.xml")//resources/transaction_data 
 where $u/purchase_reason=$purchase_reason
 return $u
};
declare
  %rest:path("/AP_Mobility_Dev/wbview-All-Purchase_Reason")
  %rest:GET
 function output:viewpurchase_reason() 
{
 for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
 order by $x/name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-purchase_reason-Into-Dropdowlist")
  %rest:GET
 function output:getpurchase_reasonDropDownList() 
{
 for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
 order by $x/name descending 
 return <result>{$x/purchase_reason_id}{$x/name}</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-Purchase_Reason-By-Id")
  %rest:POST
  %rest:form-param("purchaseReason_id","{$purchaseReason_id}","")
 function output:viewareaById($purchaseReason_id as xs:string) 
{
 for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
 where $x/purchase_reason_id=$purchaseReason_id
 return $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbview-Purchase-Reason-Not-By-Id")
  %rest:POST
  %rest:form-param("purchaseReason_id","{$purchaseReason_id}","")
 function output:viewPurchaseReasonNotById($purchaseReason_id as xs:string)
{
 for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
 where $x/purchase_reason_id!=$purchaseReason_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdate-Purchase-Reason")
  %rest:POST
  %rest:form-param("purchaseReason_id","{$purchaseReason_id}","")
  %rest:form-param("purchaseReason_name","{$purchaseReason_name}","")
  %rest:form-param("description","{$description}","no passwd")
  function output:postupdate($purchaseReason_id as xs:string,$purchaseReason_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
 where $x/purchase_reason_id=$purchaseReason_id
  return (
     replace value of node $x/name with $purchaseReason_name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdelete-Purchase_Reason")
  %rest:POST
  %rest:form-param("purchaseReason_id","{$purchaseReason_id}","")
  function output:postdelete($purchaseReason_id as xs:string)
{
for $x in db:open($dbName,"purchase_reason.xml")//resources/purchase_reason
  where $x/purchase_reason_id=$purchaseReason_id
  return delete nodes $x
};
<html/>
province:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateProvince")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  %rest:form-param("province_name","{$province_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("area_id","{$area_id}","area_id")
  function page:postinsert($province_id as xs:string,$area_id as xs:string,$province_name as xs:string,$description as xs:string)
{
 for $x in db:open($dbName,"province.xml")//resources
 return insert nodes(<province>
 <province_id>{$province_id}</province_id>
 <province_name>{$province_name}</province_name>
 <description>{$description}</description>
 <area_id>{$area_id}</area_id>
 </province>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewProvince")
  %rest:GET
  function page:viewprovince() 
{
 for $x in db:open($dbName,"province.xml")//resources/province
 order by $x/province_name descending 
 return $x
};

 declare
  %rest:path("/AP_Mobility_Dev/wbget-Province-By-area_id")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
  function page:wbviewUserByCountryId($area_id as xs:string) 
{
 for $u in db:open($dbName,"province.xml")//resources/province 
 where $u/area_id=$area_id 
 order by $u/province_name descending 
 return $u
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewProvinceById")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  function page:viewProvinceById($province_id as xs:string)
{
 for $x in db:open($dbName,"province.xml")//resources/province
 where $x/province_id=$province_id 
 order by $x/province_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewProvinceNotById")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  function page:viewProvinceNotById($province_id as xs:string) 
{
 for $x in db:open($dbName,"province.xml")//resources/province
 where $x/province_id!=$province_id
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllProvince")
  %rest:GET
  function page:viewprovinceall() 
{
let $listprovince :=
(
  for $ci in db:open($dbName,"province.xml")//resources/province
  return $ci
)
return
let $listprovinceWitharea :=(
for $provinceInfo in $listprovince
return
  <result>
      <province_id>{$provinceInfo/province_id/text()}</province_id>
      <province_name>{$provinceInfo/province_name/text()}</province_name>
      <description>{$provinceInfo/description/text()}</description>
      <area_id>{$provinceInfo/area_id/text()}</area_id>
      <area_name>
      {
         for $areaInfo in db:open($dbName,"area.xml")//resources/area
         where $areaInfo/area_id = $provinceInfo/area_id
         return $areaInfo/area_name/string()
      }
      </area_name>
      <country_id>
      {
         for $areaInfo in db:open($dbName,"area.xml")//resources/area
         where $areaInfo/area_id = $provinceInfo/area_id
         return $areaInfo/country_id/string()
      }
      </country_id>
  </result>
)
 for $provinceWithareaInfo in $listprovinceWitharea 
 order by $provinceWithareaInfo/province_name descending 
return
  <result>
      <province_id>{$provinceWithareaInfo/province_id/text()}</province_id>
      <province_name>{$provinceWithareaInfo/province_name/text()}</province_name>
      <description>{$provinceWithareaInfo/description/text()}</description>
      <area_id>{$provinceWithareaInfo/area_id/text()}</area_id>
      <area_name>{$provinceWithareaInfo/area_name/text()}</area_name>
      <country_id>{$provinceWithareaInfo/country_id/text()}</country_id>
      <country_name>
      {
         for $countryInfo in db:open($dbName,"country.xml")//resources/country
         where $countryInfo/country_id = $provinceWithareaInfo/country_id
         return $countryInfo/country_name/string()
      }
      </country_name>
  </result> 
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbUpdateProvince")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  %rest:form-param("province_name","{$province_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("area_id","{$area_id}","area_id")
  function page:postupdate($province_id as xs:string,$province_name as xs:string,$description as xs:string,$area_id as xs:string)
{
for $x in db:open($dbName,"province.xml")//resources/province
where $x/province_id=$province_id
  return (
     replace value of node $x/province_name with $province_name,
     replace value of node $x/description with $description,
     replace value of node $x/area_id with $area_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteProvince")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  function page:postdelete($province_id as xs:string)
{
for $x in db:open($dbName,"province.xml")//resources/province
where $x/province_id=$province_id
  return delete nodes $x
};
<html/>
permission:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllPermission")
  %rest:GET
 function page:viewAllPermission() 
{
  for $x in db:open($dbName,"permission.xml")//resources/permission
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbinsertFunctionPermission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  %rest:form-param("function_id","{$function_id}","function_id")
  function page:function_permission($permission_id as xs:string,$function_id as xs:string)
{
 for $x in collection("AP_Mobility_Dev/function_permission.xml")//resources
 return insert nodes(<function_permission>
  <function_id>{$function_id}</function_id>
   <permission_id>{$permission_id}</permission_id>
  </function_permission>) into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreatePermission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  %rest:form-param("permission_name","{$permission_name}","permission_name")
  %rest:form-param("description","{$description}",",$description")
  function page:createPermission($permission_id as xs:string,$permission_name as xs:string,$description as xs:string)
{
 for $x in db:open($dbName,"permission.xml")//resources
 return insert nodes(<permission>
  <permission_id>{$permission_id}</permission_id>
  <permission_name>{$permission_name}</permission_name>
  <description>{$description}</description>
  </permission>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewPermissionById")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  function page:viewPermissionById($permission_id as xs:string) 
{
 for $x in db:open($dbName,"permission.xml")//resources/permission
 where $x/permission_id=$permission_id 
 order by $x/permission_name 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewPermissionNotById")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  function page:viewPermissionNotById($permission_id as xs:string) 
{
 for $x in db:open($dbName,"permission.xml")//resources/permission
 where $x/permission_id!=$permission_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbUpdatePermission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  %rest:form-param("permission_name","{$permission_name}","")
  %rest:form-param("description","{$description}","")
  function page:postupdate($permission_id as xs:string,$permission_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"permission.xml")//resources/permission
where $x/permission_id=$permission_id
  return (
     replace value of node $x/permission_name with $permission_name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeletePermission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","permission_id")
  function page:postdelete($permission_id as xs:string)
{
  for $x in db:open($dbName,"permission.xml")//resources/permission
  where $x/permission_id=$permission_id
  return delete nodes $x
};
<html/>
model:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_createModel")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  %rest:form-param("model_name","{$model_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("category_hierarchy_id","{$category_hierarchy_id}","category_hierarchy_id")
  function page:postinsert($model_id as xs:string,$model_name as xs:string,$description as xs:string,$category_hierarchy_id as xs:string)
{
 for $x in db:open($dbName,"model.xml")//resources
 return insert nodes(<model>
 <model_id>{$model_id}</model_id>
 <model_name>{$model_name}</model_name>
 <description>{$description}</description>
 <category_hierarchy_id>{$category_hierarchy_id}</category_hierarchy_id>
 </model>) into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_Insert-Country-Model")
  %rest:POST
  %rest:form-param("country_model_id","{$country_model_id}","")
  %rest:form-param("country_id","{$country_id}","")
  %rest:form-param("model_id","{$model_id}","")
  function page:InsertCountryModel($country_model_id as xs:string,$country_id as xs:string,$model_id as xs:string)
{
 for $x in db:open($dbName,"country_model.xml")//resources
 return insert nodes(
   <country_model>
     <country_model_id>{$country_model_id}</country_model_id>
     <country_id>{$country_id}</country_id>
     <model_id>{$model_id}</model_id>
   </country_model>
   ) into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_createCategoryHierarchy")
  %rest:POST
  %rest:form-param("category_hierarchy_id","{$category_hierarchy_id}","category_hierarchy_id")
  %rest:form-param("category_id_level_one","{$category_id_level_one}","category_id_level_one")
  %rest:form-param("category_id_level_two","{$category_id_level_two}","category_id_level_two")
  %rest:form-param("category_id_level_three","{$category_id_level_three}","category_id_level_three")
  function page:createCategoryHierarchy($category_hierarchy_id as xs:string,$category_id_level_one as xs:string,$category_id_level_two as xs:string,$category_id_level_three as xs:string)
{
 for $x in db:open($dbName,"category_hierarchy.xml")//resources
 return insert nodes(<category_hierarchy>
 <category_hierarchy_id>{$category_hierarchy_id}</category_hierarchy_id>
 <category_id_level_one>{$category_id_level_one}</category_id_level_one>
 <category_id_level_two>{$category_id_level_two}</category_id_level_two>
 <category_id_level_three>{$category_id_level_three}</category_id_level_three>
 </category_hierarchy>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/getHierarchyByCategory1and2")
  %rest:POST
  %rest:form-param("category_id_level_one","{$category_id_level_one}","")
  %rest:form-param("category_id_level_two","{$category_id_level_two}","")
  function page:InsertCountryModel($category_id_level_one as xs:string,$category_id_level_two as xs:string)
{
for $x in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
where $x/category_id_level_one=$category_id_level_one and $x/category_id_level_two=$category_id_level_two
return 
<result>
<category_hierarchy_id>{$x/category_hierarchy_id/text()}</category_hierarchy_id>
</result>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_createCategoryHierarchyByArray")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  %rest:form-param("model_name","{$model_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("category_hierarchy_id","{$category_hierarchy_id}","category_hierarchy_id")
  %rest:form-param("category_id_level_one","{$category_id_level_one}","category_id_level_one")
  %rest:form-param("category_id_level_two","{$category_id_level_two}","category_id_level_two")
  %rest:form-param("category_id_level_three","{$category_id_level_three}","category_id_level_three")
  function page:wbcreateCategoryHierarchyByArray($model_id as xs:string,$model_name as xs:string,$description as xs:string,$category_hierarchy_id as xs:string,$category_id_level_one as xs:string,$category_id_level_two as xs:string,$category_id_level_three as xs:string)
{
     for $i in 1 to array:size($category_hierarchy_id),
         $x in db:open($dbName,"category_hierarchy.xml")//resources
     return insert nodes<category_hierarchy>
     <category_hierarchy_id>{$category_hierarchy_id($i)}</category_hierarchy_id>
     <category_id_level_one>{$category_id_level_one($i)}</category_id_level_one>
     <category_id_level_two>{$category_id_level_two($i)}</category_id_level_two>
     <category_id_level_three>{$category_id_level_three($i)}</category_id_level_three>
     </category_hierarchy> into $x
};
    
declare
  %rest:path("/AP_Mobility_Dev/wb_viewJoinModelCategory")
  %rest:GET
  function page:viewJoinModelCategory() 
{
    let $modelInfor:=(
    for $m in db:open($dbName,"model.xml")//resources/model
    return
    <result>
      <model_id>{$m/model_id/text()}</model_id>
      <model_name>{$m/model_name/text()}</model_name>
      <description>{$m/description/text()}</description>
      <category_hierarchy_id>{$m/category_hierarchy_id/text()}</category_hierarchy_id>
      <country_id>
      {
        for $cm in db:open($dbName,"country_model.xml")//resources/country_model
        where $cm/model_id=$m/model_id
        return $cm/country_id
      }
      </country_id>
      <category_id1>
      {
        for $cateHie in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
        where $cateHie/category_hierarchy_id=$m/category_hierarchy_id
        return $cateHie/category_id_level_one/text()
      }
      </category_id1>
      <category_id2>
      {
        for $cateHie in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
        where $cateHie/category_hierarchy_id=$m/category_hierarchy_id
        return $cateHie/category_id_level_two/text()
      }
      </category_id2>
    </result>
    )
    return
    let $ModelWithCountryWithCategoryInfor :=(
      for $ModelWithCountryWithCategoryInfor in $modelInfor
      return 
      <result>
        <model_id>{$ModelWithCountryWithCategoryInfor/model_id/text()}</model_id>
        <model_name>{$ModelWithCountryWithCategoryInfor/model_name/text()}</model_name>
        <description>{$ModelWithCountryWithCategoryInfor/description/text()}</description>
        <category_hierarchy_id>{$ModelWithCountryWithCategoryInfor/category_hierarchy_id/text()}</category_hierarchy_id>
        <country_id>{$ModelWithCountryWithCategoryInfor/country_id/text()}</country_id>
        <country_name>
          {
            for $coun in db:open($dbName,"country.xml")//resources/country
            where $coun/country_id=$ModelWithCountryWithCategoryInfor/country_id
            return $coun/category_name/text()
          }
        </country_name>
        <category_id1>{$ModelWithCountryWithCategoryInfor/category_id1/text()}</category_id1>
        <category_name1>
        {
          for $cate in db:open($dbName,"category.xml")//resources/category
          where $cate/category_id=$ModelWithCountryWithCategoryInfor/category_id1
          return $cate/category_name/text()
        }
        </category_name1>
        <category_id2>{$ModelWithCountryWithCategoryInfor/category_id2/text()}</category_id2>
        <category_name2>
        {
          for $cate in db:open($dbName,"category.xml")//resources/category
          where $cate/category_id=$ModelWithCountryWithCategoryInfor/category_id2
          return $cate/category_name/text()
        }
        </category_name2>
      </result>
    )
    return
    for $x in $ModelWithCountryWithCategoryInfor
    order by $x/model_name ascending
    return
    <result>
    <model_id>{$x/model_id/text()}</model_id>
    <model_name>{$x/model_name/text()}</model_name>
    <description>{$x/description/text()}</description>
    <category_hierarchy_id>{$x/category_hierarchy_id/text()}</category_hierarchy_id>
    <country_id>{$x/country_id/text()}</country_id>
    <country_name>{$x/country_name/text()}</country_name>
    <category_id1>{$x/category_id1/text()}</category_id1>
    <category_name1>{$x/category_name1/text()}</category_name1>
    <category_id2>{$x/category_id2/text()}</category_id2>
    <category_name2>{$x/category_name2/text()}</category_name2>
    </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getCategoryLevel1IntoDropdowlist")
  %rest:GET
  function page:getCategoryLevel1IntoDropdowlist() 
{
  for $x in db:open($dbName,"category.xml")//resources/category
  where $x/level='1'
  order by $x/category_name descending 
  return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewAllModel")
  %rest:GET
  function page:viewAllModel() 
{
  for $m in db:open($dbName,"model.xml")//resources/model
  order by $m/model_name ascending
  return
  <result>
  <model_id>{$m/model_id/text()}</model_id>
  <model_name>{$m/model_name/text()}</model_name>
  <description>{$m/description/text()}</description>
  <category_hierarchy_id>{$m/category_hierarchy_id/text()}</category_hierarchy_id>
  </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getAllCategory2InHierarchy")
  %rest:GET
  function page:wbgetAllCategory2InHierarchy() 
{
  let $categoryId:=(
for $ch in distinct-values(db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy/category_id_level_two)
return
<result>
  <category2_id>{$ch}</category2_id>
  </result>
)
return 
let $resultInfor:=(
for $cateInfor in $categoryId
return
<result>
    <category2_id>{$cateInfor/category2_id/text()}</category2_id>
    <category2_name>
    {
       for $c in db:open($dbName,"category.xml")//resources/category
      where $c/category_id=$cateInfor/category2_id
      return $c/category_name/text()  
    }
    </category2_name>
</result>
)
return
for $result in $resultInfor
order by $result/category2_name ascending
return 
<result>
    <category2_id>{$result/category2_id/text()}</category2_id>
    <category2_name>{$result/category2_name/text()}</category2_name>
</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getAllCategory1InHierarchy")
  %rest:GET
  function page:wbgetAllCategory1InHierarchy() 
{
 let $categoryId:=(
for $ch in distinct-values(db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy/category_id_level_one)
return
<result>
  <category1_id>{$ch}</category1_id>
  </result>
)
return 
let $resultInfor:=(
for $cateInfor in $categoryId
return
<result>
    <category1_id>{$cateInfor/category1_id/text()}</category1_id>
    <category1_name>
    {
       for $c in db:open($dbName,"category.xml")//resources/category
      where $c/category_id=$cateInfor/category1_id
      return $c/category_name/text()  
    }
    </category1_name>
</result>
)
return
for $result in $resultInfor
order by $result/category1_name ascending
return 
<result>
    <category1_id>{$result/category1_id/text()}</category1_id>
    <category1_name>{$result/category1_name/text()}
    </category1_name>
</result>

};

declare
  %rest:path("/AP_Mobility_Dev/wb_getCategory2ByCategory1")
  %rest:POST
  %rest:form-param("category_id_level_one","{$category_id_level_one}","")
  function page:InsertCountryModel($category_id_level_one as xs:string)
{
   let $categoryId:=(
  for $ch in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
  where $ch/category_id_level_one=$category_id_level_one
  return
  <result>
    <category1_id>{$ch/category_id_level_one/text()}</category1_id>
    <category2_id>{$ch/category_id_level_two/text()}</category2_id>
    </result>
  )
  return 
  let $category2Id:=(
  for $cateInfor in distinct-values($categoryId/category2_id)
  return
  <result>
      <category2_id>{$cateInfor}</category2_id>
  </result>
  )
  return let $result:=(
    for $CategoryByIdInfor in $category2Id
    return 
  <result>  
     <category2_id>{$CategoryByIdInfor/category2_id/text()}</category2_id>
     <category2_name>
     {
        for $c in db:open($dbName,"category.xml")//resources/category
        where $c/category_id=$CategoryByIdInfor/category2_id
        return $c/category_name/text()
     }
     </category2_name>
  </result>
)
return 
for $x in $result
order by $x/category2_name descending 
return
<result>
     <category2_id>{$x/category2_id/text()}</category2_id>
     <category2_name>{$x/category_name/text()}</category2_name>
</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getCategoryLevel2IntoDropdowlist")
  %rest:GET
  function page:getCategoryLevel2IntoDropdowlist() 
{
  for $x in db:open($dbName,"category.xml")//resources/category
  where $x/level='2' 
  order by $x/category_name descending 
  return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getCategoryLevel3IntoDropdowlist")
  %rest:GET
  function page:getCategoryLevel3IntoDropdowlist() 
{
  for $x in db:open($dbName,"category.xml")//resources/category
  where $x/level='3' 
  order by $x/category_name descending 
  return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewModelById")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  function page:viewModelById($model_id as xs:string) 
{
  for $m in db:open($dbName,"model.xml")//resources/model
  let $category_hierarchy_id:=$m/category_hierarchy_id
  for $ch in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
  let $category1:=$ch/category_id_level_one
  let $category2:=$ch/category_id_level_two
  let $category3:=$ch/category_id_level_three
    where $m/model_id=$model_id and $ch/category_hierarchy_id=$category_hierarchy_id
  return 
 <result>{$m/model_id}{$m/model_name}{$m/description}{$m/category_hierarchy_id}
  {$category1}
  {$category2}
  {$category3}
  </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewModelNotById")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  function page:viewModelNotById($model_id as xs:string) 
{
 for $x in db:open($dbName,"model.xml")//resources/model
 where $x/model_id!=$model_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_UpdateHierarchyAndModel")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  %rest:form-param("model_name","{$model_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("category_hierarchy_id","{$category_hierarchy_id}","")
  %rest:form-param("category_id_level_one","{$category_id_level_one}","category_id_level_one")
  %rest:form-param("category_id_level_two","{$category_id_level_two}","category_id_level_two")
  %rest:form-param("category_id_level_three","{$category_id_level_three}","category_id_level_three")
  function page:wbUpdateHierarchyAndModel($model_id as xs:string,$model_name as xs:string,$description as xs:string,$category_hierarchy_id as xs:string,$category_id_level_one as xs:string,$category_id_level_two as xs:string,$category_id_level_three as xs:string)
{
for $x in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy,
    $m in db:open($dbName,"model.xml")//resources/model
where $x/category_hierarchy_id=$category_hierarchy_id and $m/model_id=$model_id
  return (
     replace value of node $x/category_id_level_one with $category_id_level_one,
     replace value of node $x/category_id_level_two with $category_id_level_two,
     replace value of node $x/category_id_level_three with $category_id_level_three,
     replace value of node $m/model_name with $model_name,
     replace value of node $m/description with $description
     )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteModel")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","model")
  function page:postdelete($model_id as xs:string)
{
for $x in db:open($dbName,"model.xml")//resources/model
where $x/model_id=$model_id
  return delete nodes $x
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getCoutryNameByModel")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
  function page:wbgetCoutryNameByModel($model_id as xs:string) 
{
 let $country_model_Infor:=(
  for $x in db:open($dbName,"country_model.xml")//resources/country_model
  where $x/model_id=$model_id
 return 
 <result>
  <country_model_id>{$x/country_model_id/text()}</country_model_id>
  <country_id>{$x/country_id/text()}</country_id>
  <model_id>{$x/model_id/text()}</model_id>
 </result>
)
return let $result:=(
 for $country in $country_model_Infor
 return 
<result>
  <country_model_id>{$country/country_model_id/text()}</country_model_id>
  <country_id>{$country/category_id/text()}</country_id>
  <model_id>{$country/model_id/text()}</model_id>
  <country_name>
  {
    for $c in db:open($dbName,"country.xml")//resources/country
    where $c/country_id=$country/country_id
    return 
    $c/country_name/text()
  }
  </country_name>
</result>
)
return 
for $x in $result
return 
<result>
  <country_model_id>{$x/country_model_id/text()}</country_model_id>
  <country_id>{$x/category_id/text()}</country_id>
  <model_id>{$x/model_id/text()}</model_id>
  <country_name>{$x/country_name/text()}</country_name>
</result>
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteHierarchy")
  %rest:POST
  %rest:form-param("category_hierarchy_id","{$category_hierarchy_id}","")
  function page:postDeleteCategoryHierarchy($category_hierarchy_id as xs:string)
{
  for $x in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
  where $x/category_hierarchy_id=$category_hierarchy_id
  return delete nodes $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_delete-Model-Country")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","model")
  function page:deleteModelCountry($model_id as xs:string)
{
 for $x in db:open($dbName,"country_model.xml")//resources/country_model
 where $x/model_id=$model_id
 return delete nodes $x
};

<html/>
language:

(:module area_namespace page = 'http://basex.org/modules/web-page';:)
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

(: input file language action:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-create-language")
  %rest:POST
  %rest:form-param("language","{$language}","")
  function output:postinsert($language as xs:string)
{
let $viNode := fn:parse-xml($language)
for $languageInfo in  db:open($dbName,"language.xml")//resources
return insert node $viNode as last into $languageInfo
};

(:show all language in mainscreen:)
declare
  %rest:path("/AP_Mobility_Dev/wb-view-all-language")
  %rest:GET
 function output:viewAllLanguage() 
{
   for $x in  db:open($dbName,"language.xml")//resources/language
   return $x
};

(:get filename, to check before input filename action:)
declare
  %rest:path("/AP_Mobility_Dev/wb-get-filename-language")
  %rest:GET
 function output:getFileName() 
{
  for $x in  db:open($dbName,"language.xml")//resources/language
  return
  <result>
  <id>{$x/@id/string()}</id>
  <filename>{$x/@name/string()}</filename>
  </result>
};


(: input file language action:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-delete-language")
  %rest:POST
  %rest:form-param("id","{$id}","")
  function output:wbDeleteLanguage($id as xs:string)
{
for $languageInfo in  db:open($dbName,"language.xml")//resources/language
where $languageInfo/@id=$id
return delete node $languageInfo
};
<html/>
interestedfeatures:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
%updating
   %rest:path("/AP_Mobility_Dev/wbcreate-Interestedfeature")
  %rest:POST
  %rest:form-param("interestedfeature_name","{$interestedfeature_name}","")
  function page:postinsert($interestedfeature_name as xs:string)
{
 let $JsonToXML := json:parse($interestedfeature_name)
      let $Node := (
        for $element in $JsonToXML/json/interestedfeatures/_
        return
          <interested_feature>
            <interested_feature_id>{random:uuid()}</interested_feature_id>
             <name>{$element/name/text()}</name>
             <description>{$element/description/text()}</description>
             <category_id>{$element/categoryId/text()}</category_id>
          </interested_feature>
      )
      for $x in  db:open($dbName,"interested_feature.xml")//resources
      return insert node $Node as last into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewinterested_feature")
  %rest:GET
  function page:viewinterested_feature() 
{
 for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature
 order by $x/name descending 
 return $x
};

 declare
  %rest:path("/AP_Mobility_Dev/wbget-interested_feature-By-category_id")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  function page:wbviewUserByCountryId($category_id as xs:string) 
{
 for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature 
 where $x/category_id=$category_id
 order by $x/name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-Interestedfeature-By-Id")
  %rest:POST
  %rest:form-param("interestedfeature_id","{$interestedfeature_id}","")
  function page:viewInterested_FeatureById($interestedfeature_id as xs:string)
{
 for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature
 where $x/interested_feature_id=$interestedfeature_id 
 order by $x/name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-Interestedfeature-Not-By-Id")
  %rest:POST
  %rest:form-param("interestedfeature_id","{$interestedfeature_id}","")
  function page:viewInterestedFeatureNotById($interestedfeature_id as xs:string)
{
 for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature
 where $x/interested_feature_id!=$interestedfeature_id
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbview-All-Interestedfeature")
  %rest:GET
  function page:viewAllInterestedFeature() 
{
 for  $fe in db:open($dbName,"interested_feature.xml")//resources/interested_feature
     let $arid:=$fe/category_id
     order by $fe/category_name
   return 
     <result>
       {$fe/interested_feature_id}{$fe/name}{$fe/description}
       {  for $ca in collection("AP_Mobility_Dev/category.xml")//resources/category
          where $ca/category_id=$arid
          return <category_name>{$ca/category_name/text()}</category_name>
       }
      </result> 
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdate-Interestedfeature")
  %rest:POST
  %rest:form-param("interestedfeature_id","{$interestedfeature_id}","")
  %rest:form-param("interestedfeature_name","{$interestedfeature_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("category_id","{$category_id}","category_id")
  function page:postupdate($interestedfeature_id as xs:string,$interestedfeature_name as xs:string,$description as xs:string,$category_id as xs:string)
{
for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature
where $x/interested_feature_id=$interestedfeature_id
  return (
     replace value of node $x/name with $interestedfeature_name,
     replace value of node $x/description with $description,
     replace value of node $x/category_id with $category_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdelete_Interestedfeature")
  %rest:POST
  %rest:form-param("interestedfeature_id","{$interestedfeature_id}","")
  function page:postdelete($interestedfeature_id as xs:string)
{
for $x in db:open($dbName,"interested_feature.xml")//resources/interested_feature
where $x/interested_feature_id=$interestedfeature_id
  return delete nodes $x
};
<html/>
feature:

declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreatefunctions")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("name","{$name}","no mss")
  %rest:form-param("description","{$description}","no passwd")
  function page:postinsert($id as xs:string,$name as xs:string,$description as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//functionlist
 return insert nodes(<functions id='{$id}'><name>{$name}</name><description>{$description}</description></functions>) into $x 
};
declare
  %rest:path("/AP_Mobility_Dev/wbviewAllFunctions")
  %rest:GET
  function page:viewAllFunctions() 
{
  for $x in db:open($dbName,"function.xml")//resources/function
  order by xs:float($x/order_by) ascending
  return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetFunctionsByPermissionId")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","")
  function page:getFunctionsByPermissionId($permission_id as xs:string) 
{
  for $x in db:open($dbName,"function_permission.xml")//resources/function_permission,
    $f in db:open($dbName,"function.xml")//resources/function
  let $function_id:=$x/function_id
  order by xs:float($f/order_by)
  where $x/permission_id=$permission_id and $f/function_id=$function_id
  return <result>
    <function_id>{$x/function_id/text()}</function_id>
    <function_name>{$f/function_name/text()}</function_name>
    <function_level>{$f/function_level/text()}</function_level>
    <order_by>{$f/order_by/text()}</order_by>
    <function_name_display>{$f/function_name_display/text()}</function_name_display>
  </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllParentFunctions")
  %rest:GET
  function page:viewAllParentFunctions() 
{
  for $x in db:open($dbName,"function.xml")//resources/function
  where $x/function_level='0'
  order by xs:float($x/order_by) ascending
  return $x
};
declare
  %rest:path("/AP_Mobility_Dev/wbviewAllChildFunctions")
  %rest:GET
  function page:viewAllChildFunctions() 
{
  for $x in db:open($dbName,"function.xml")//resources/function
  where $x/function_level!='0'
  order by xs:float($x/order_by) ascending
  return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdatefunctions")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("name","{$name}","no mss")
  %rest:form-param("description","{$description}","no passwd")
  function page:postupdate($id as xs:string,$name as xs:string,$description as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//functionlist/functions[@id=$id]
  return (
     replace value of node $x/name with $name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeletefunctions")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  function page:postdelete($id as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//functionlist/functions[@id=$id]
  return delete nodes $x
};
<html/>
function_permission:

declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %rest:path("/AP_Mobility_Dev/wbgetFunctionsFollowPermission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","no mss")
  function page:getFunctionsFollowPermission($permission_id as xs:string)
{
 for $x in db:open($dbName,"function_permission.xml")//resources/function_permission
 where $x/permission_id=$permission_id 
 return $x
};
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteFunction_Permission")
  %rest:POST
  %rest:form-param("permission_id","{$permission_id}","no mss")
  function page:postdelete($permission_id as xs:string)
{
for $x in db:open($dbName,"function_permission.xml")//resources/function_permission
  where $x/permission_id=$permission_id 
  return delete nodes $x
};
<html/>
dealer:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateDealer")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  %rest:form-param("channel_id","{$channel_id}","channel_id")
  %rest:form-param("dealer_name","{$dealer_name}","")
  %rest:form-param("description","{$description}","no passwd")
  function page:postinsert($dealer_id as xs:string,$channel_id as xs:string,$dealer_name as xs:string,$description as xs:string)
{
 for $x in db:open($dbName,"dealer.xml")//resources
 return insert nodes(<dealer>
 <dealer_id>{$dealer_id}</dealer_id>
 <dealer_name>{$dealer_name}</dealer_name>
 <description>{$description}</description>
 <channel_id>{$channel_id}</channel_id>
 </dealer>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetDealerIdNameIntoDropdowlist")
  %rest:GET
  function page:getDealerIdNameIntoDropdowlist() 
{
  for $d in db:open($dbName,"dealer.xml")//resources/dealer 
  order by $d/dealer_name descending 
  return <result>{$d/dealer_id}{$d/dealer_name}</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllDealer")
  %rest:GET
  function page:viewdealerall() 
{
  let $x:=(
  for $dealerInfor in db:open($dbName,"dealer.xml")//resources/dealer
       return 
       <result>
         <dealer_id>{$dealerInfor/dealer_id/text()}</dealer_id>
         <dealer_name>{$dealerInfor/dealer_name/text()}</dealer_name>
         <description>{$dealerInfor/description/text()}</description>
         <channel_id>{$dealerInfor/channel_id/text()}</channel_id>
         <channel_name>
         {
           for $c in db:open($dbName,"channel.xml")//resources/channel
           where $dealerInfor/channel_id=$c/channel_id
           return $c/channel_name/text()
         }
         </channel_name>
       </result>
     )
     return 
     for $result in $x
     order by $result/dealer_name descending 
     return
     <result>
        <dealer_id>{$result/dealer_id/text()}</dealer_id>
         <dealer_name>{$result/dealer_name/text()}</dealer_name>
         <description>{$result/description/text()}</description>
         <channel_id>{$result/channel_id/text()}</channel_id>
         <channel_name>{$result/channel_name/text()}</channel_name>
     </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Dealer-By-channel_id")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
  function output:wbgetDealerByChannelId($channel_id as xs:string) 
{
 for $x in db:open($dbName,"dealer.xml")//resources/dealer 
 where $x/channel_id=$channel_id 
 order by $x/dealer_name descending 
  return
 <result>
 <dealer_id>{$x/dealer_id/text()}</dealer_id>
 <dealer_name>{$x/dealer_name/text()}</dealer_name>
 <description>{$x/description/text()}</description>
 <channel_id>{$x/channel_id/text()}</channel_id>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Dealer-By-branch_id")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function output:wbgetDealerByBranchId($branch_id as xs:string) 
{
 for $x in db:open($dbName,"dealer.xml")//resources/dealer 
 where $x/branch_id=$branch_id 
 order by $x/dealer_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewDealerById")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  function page:viewProvinceById($dealer_id as xs:string) 
{
 for $x in db:open($dbName,"dealer.xml")//resources/dealer
 where $x/dealer_id=$dealer_id 
 order by $x/dealer_name descending 
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateDealer")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  %rest:form-param("dealer_name","{$dealer_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("channel_id","{$channel_id}","channel_id")
  function page:postupdate($dealer_id as xs:string,$dealer_name as xs:string,$description as xs:string,$channel_id as xs:string)
{
for $x in db:open($dbName,"dealer.xml")//resources/dealer
where $x/dealer_id=$dealer_id
  return (
     replace value of node $x/dealer_name with $dealer_name,
     replace value of node $x/description with $description,
     replace value of node $x/channel_id with $channel_id
   )
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewDealerNotById")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  function page:viewProvinceNotById($dealer_id as xs:string) 
{
 for $x in db:open($dbName,"dealer.xml")//resources/dealer
 where $x/dealer_id!=$dealer_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteDealer")
  %rest:POST
  %rest:form-param("dealer_id","{$dealer_id}","")
  function page:postdelete($dealer_id as xs:string)
{
for $x in db:open($dbName,"dealer.xml")//resources/dealer
where $x/dealer_id=$dealer_id
  return delete nodes $x
};
<html/>
dashboard:

declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllDashBoard")
  %rest:GET
  function page:viewAllDashBoard() 
{
 let $transactionInfor:=(
   for $td in collection("AP_Mobility_Dev/transaction_data.xml")//resources/transaction_data
       return 
       <result>
        <transaction_id>{$td/transaction_id/text()}</transaction_id>
        <price>{$td/price/text()}</price> 
        <qty>{$td/qty/text()}</qty>
        <model_id>{$td/model_id/text()}</model_id>
        <brand_id>{$td/brand_id/text()}</brand_id>
        <sales_date>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/sales_date/text()
        }
        </sales_date>
        <shop_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/shop_id/text()
        }
        </shop_id>
        <transaction_type_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/transaction_type_id/text()
        }
        </transaction_type_id>
         <promoter_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/user_id/text()
        }
        </promoter_id>
        <category1_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/category_level_one_id/text()
        }
        </category1_id>
        <category2_id>
        {
          for $tr in db:open($dbName,"transaction.xml")//resources/transaction
          where $tr/transaction_id=$td/transaction_id
          return
          $tr/category_level_two_id/text()
        }
        </category2_id>
       </result> 
   )
   return 
   let $transactionInforWithBranchDealer:=(
   for $transactionInforWith in $transactionInfor
   return 
   <result>
        <transaction_id>{$transactionInforWith/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWith/price/text()}</price> 
        <qty>{$transactionInforWith/qty/text()}</qty>
        <model_id>{$transactionInforWith/model_id/text()}</model_id>
        <brand_id>{$transactionInforWith/brand_id/text()}</brand_id>
        <model_name>
        {
          for $m in db:open($dbName,"model.xml")//resources/model
          where $m/model_id=$transactionInforWith/model_id
          return
          $m/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWith/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWith/shop_id/text()}</shop_id>
        <transaction_type_id>{$transactionInforWith/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$transactionInforWith/promoter_id/text()}</promoter_id>
        <category1_id>{$transactionInforWith/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWith/category2_id/text()}</category2_id>
        <shop_name>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/shop_name/text()
        }
        </shop_name>
        <dealer_id>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/dealer_id/text()
        }
        </dealer_id>
         <branch_id>
        {
          for $sh in db:open($dbName,"shop.xml")//resources/shop
          where $sh/shop_id=$transactionInforWith/shop_id
          return
          $sh/branch_id/text()
        }
        </branch_id>
   </result>
   )
   return 
    let $transactionInforWithCityChannel2:=(
   for $transactionInforWithCityChannel in $transactionInforWithBranchDealer
   return    
   <result>
        <transaction_id>{$transactionInforWithCityChannel/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWithCityChannel/price/text()}</price> 
        <qty>{$transactionInforWithCityChannel/qty/text()}</qty>
        <model_id>{$transactionInforWithCityChannel/model_id/text()}</model_id>
        <brand_id>{$transactionInforWithCityChannel/brand_id/text()}</brand_id>
        <model_name>
        {
          $transactionInforWithCityChannel/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWithCityChannel/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWithCityChannel/shop_id/text()}</shop_id>
        <transaction_type_id>{$transactionInforWithCityChannel/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$transactionInforWithCityChannel/promoter_id/text()}</promoter_id>
         <category1_id>{$transactionInforWithCityChannel/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWithCityChannel/category2_id/text()}</category2_id>
        <shop_name>
        {
          $transactionInforWithCityChannel/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$transactionInforWithCityChannel/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          for $dl in db:open($dbName,"dealer.xml")//resources/dealer
          where $dl/dealer_id=$transactionInforWithCityChannel/dealer_id
          return
          $dl/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          for $dl in db:open($dbName,"dealer.xml")//resources/dealer
          where $dl/dealer_id=$transactionInforWithCityChannel/dealer_id
          return
          $dl/channel_id/text()
        }
        </channel_id>
         <branch_id>
        {
          $transactionInforWithCityChannel/branch_id/text()
        }
        </branch_id>
        <branch_name>{
          for $br in db:open($dbName,"branch.xml")//resources/branch
          where $br/branch_id=$transactionInforWithCityChannel/branch_id
          return
          $br/branch_name/text()
        }
        </branch_name>
        <city_id>{
        for $br in db:open($dbName,"branch.xml")//resources/branch
          where $br/branch_id=$transactionInforWithCityChannel/branch_id
          return
          $br/city_id/text()
        }
        </city_id>
   </result>
 )
 return let $transactionInforWithProvinceChannel:=(
    for $transactionInforWithCityChannelInfor in $transactionInforWithCityChannel2
   return 
   <result>
   <transaction_id>{$transactionInforWithCityChannelInfor/transaction_id/text()}</transaction_id>
        <price>{$transactionInforWithCityChannelInfor/price/text()}</price> 
        <qty>{$transactionInforWithCityChannelInfor/qty/text()}</qty>
        <model_id>{$transactionInforWithCityChannelInfor/model_id/text()}</model_id>
        <brand_id>{$transactionInforWithCityChannelInfor/brand_id/text()}</brand_id>
        <model_name>
        {
          $transactionInforWithCityChannelInfor/model_name/text()
        }
        </model_name>
        <sales_date>{$transactionInforWithCityChannelInfor/sales_date/text()}</sales_date>
        <shop_id>{$transactionInforWithCityChannelInfor/shop_id/text()}</shop_id>
        <promoter_id>{$transactionInforWithCityChannelInfor/promoter_id/text()}</promoter_id>
        <category1_id>{$transactionInforWithCityChannelInfor/category1_id/text()}</category1_id>
        <category2_id>{$transactionInforWithCityChannelInfor/category2_id/text()}</category2_id>
        <shop_name>
        {
          $transactionInforWithCityChannelInfor/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$transactionInforWithCityChannelInfor/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          $transactionInforWithCityChannelInfor/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          $transactionInforWithCityChannelInfor/channel_id/text()
        }
        </channel_id>
        <channel_name>
        {
          for $ch in db:open($dbName,"channel.xml")//resources/channel
          where $ch/channel_id=$transactionInforWithCityChannelInfor/channel_id
          return
          $ch/channel_name/text()
        }
        </channel_name>
         <branch_id>
        {
          $transactionInforWithCityChannelInfor/branch_id/text()
        }
        </branch_id>
        <branch_name>{
           $transactionInforWithCityChannelInfor/branch_name/text()
        }
        </branch_name>
        <city_id>{
          $transactionInforWithCityChannelInfor/city_id/text()
        }
        </city_id>
        <transaction_type_id>{$transactionInforWithCityChannelInfor/transaction_type_id/text()}</transaction_type_id>
         <city_name>
        {
          for $ch in db:open($dbName,"city.xml")//resources/city
          where $ch/city_id=$transactionInforWithCityChannelInfor/city_id
          return
          $ch/city_name/text()
        }
        </city_name>
         <province_id>
        {
          for $ch in db:open($dbName,"city.xml")//resources/city
          where $ch/city_id=$transactionInforWithCityChannelInfor/city_id
          return
          $ch/province_id/text()
        }
        </province_id>
   </result>
 )
 return 
 let $inforWithAreaId:=(
   for $Infor in $transactionInforWithProvinceChannel
   return 
   <result>
    <transaction_id>{$Infor/transaction_id/text()}</transaction_id>
        <price>{$Infor/price/text()}</price> 
        <qty>{$Infor/qty/text()}</qty>
        <model_id>{$Infor/model_id/text()}</model_id>
        <brand_id>{$Infor/brand_id/text()}</brand_id>
        <model_name>
        {
          $Infor/model_name/text()
        }
        </model_name>
        <sales_date>{$Infor/sales_date/text()}</sales_date>
        <shop_id>{$Infor/shop_id/text()}</shop_id>
        <transaction_type_id>{$Infor/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$Infor/promoter_id/text()}</promoter_id>
        <category1_id>{$Infor/category1_id/text()}</category1_id>
        <category2_id>{$Infor/category2_id/text()}</category2_id>
        <shop_name>
        {
          $Infor/shop_name/text()
        }
        </shop_name>
        <dealer_id>
          {$Infor/dealer_id/text()}
        </dealer_id>
        <dealer_name>{
          $Infor/dealer_name/text()
        }
        </dealer_name>
        <channel_id>{
          $Infor/channel_id/text()
        }
        </channel_id>
        <channel_name>
        {
          $Infor/channel_name/text()
        }
        </channel_name>
         <branch_id>
        {
          $Infor/branch_id/text()
        }
        </branch_id>
        <branch_name>{
           $Infor/branch_name/text()
        }
        </branch_name>
        <city_id>{
          $Infor/city_id/text()
        }
        </city_id>
         <city_name>
        {
          $Infor/city_name/text()
        }
        </city_name>
         <province_id>
        {
          $Infor/province_id/text()
        }
        </province_id>
        <province_name>
        {
          for $pr in db:open($dbName,"province.xml")//resources/province
          where $pr/province_id=$Infor/province_id
          return
          $pr/province_name/text()
        }
        </province_name>
        <area_id>
        {
          for $pr in db:open($dbName,"province.xml")//resources/province
          where $pr/province_id=$Infor/province_id
          return
          $pr/area_id/text()
        }
        </area_id>
   </result>
 )
 return 
 let $ResultWithCountryInfor:=(
 for $Result in $inforWithAreaId
 return
 <result>
       <sales_date>{$Result/sales_date/text()}</sales_date>
       <country_id>
        {
          for $ar in db:open($dbName,"area.xml")//resources/area
          where $ar/area_id=$Result/area_id
          return
          $ar/country_id/text()
        }
        </country_id>
       <area_name>
        {
          for $ar in db:open($dbName,"area.xml")//resources/area
          where $ar/area_id=$Result/area_id
          return
          $ar/area_name/text()
        }
        </area_name>
         <branch_name>{
           $Result/branch_name/text()
        }
        </branch_name>
          <channel_name>
        {
          $Result/channel_name/text()
        }
        </channel_name>
        <dealer_name>{
          $Result/dealer_name/text()
        }
        </dealer_name>
          <shop_name>
        {
          $Result/shop_name/text()
        }
        </shop_name>
        <model_name>
        {
          $Result/model_name/text()
        }
        </model_name>
          <qty>{$Result/qty/text()}</qty>
        <price>{$Result/price/text()}</price> 
        <transaction_id>{$Result/transaction_id/text()}</transaction_id>
        <model_id>{$Result/model_id/text()}</model_id>
        <brand_id>{$Result/brand_id/text()}</brand_id>
        <brand_name>{
           for $br in db:open($dbName,"brand.xml")//resources/brand
          where $br/brand_id=$Result/brand_id
          return
          $br/brand_name/text()
        }</brand_name>
        <shop_id>{$Result/shop_id/text()}</shop_id>
        <transaction_type_id>{$Result/transaction_type_id/text()}</transaction_type_id>
        <promoter_id>{$Result/promoter_id/text()}</promoter_id>
        <category1_id>{$Result/category1_id/text()}</category1_id>
        <category1_name>
        {
          for $ca in db:open($dbName,"category.xml")//resources/category
          where $ca/category_id=$Result/category1_id
          return
          $ca/category_name/text()
        }
        </category1_name>
        <category2_id>{$Result/category2_id/text()}</category2_id>
        <category2_name>
        {
          for $ca in db:open($dbName,"category.xml")//resources/category
          where $ca/category_id=$Result/category2_id
          return
          $ca/category_name/text()
        }
        </category2_name>
        <dealer_id>
          {$Result/dealer_id/text()}
        </dealer_id>
       
        <channel_id>{
          $Result/channel_id/text()
        }
        </channel_id>
         <branch_id>
        {
          $Result/branch_id/text()
        }
        </branch_id>
        <city_id>{
          $Result/city_id/text()
        }
        </city_id>
         <city_name>
        {
          $Result/city_name/text()
        }
        </city_name>
         <province_id>
        {
          $Result/province_id/text()
        }
        </province_id>
        <province_name>
        {
          $Result/province_name/text()
        }
        </province_name>
        <area_id>
        {
          $Result/area_id/text()
        }
        </area_id>
        
 </result>
)
return 
for $ResultWithCountry in $ResultWithCountryInfor
where $ResultWithCountry/qty/text() !='0' and $ResultWithCountry/qty/text() !=''
order by $ResultWithCountry/sales_date/text() descending
return
<result>
       
       <country_id>{$ResultWithCountry/country_id/text()}</country_id>
       <country_name>{
          for $co in db:open($dbName,"country.xml")//resources/country
          where $co/country_id=$ResultWithCountry/country_id
          return
          $co/country_name/text()
        }
        </country_name>
        <area_id>{$ResultWithCountry/area_id/text()}</area_id>
        <area_name>{$ResultWithCountry/area_name/text()}</area_name>
        <transaction_id>{$ResultWithCountry/transaction_id/text()}</transaction_id>
        <sales_date>{$ResultWithCountry/sales_date/text()}</sales_date>
        <qty>{$ResultWithCountry/qty/text()}</qty>
        <brand_id>{$ResultWithCountry/brand_id/text()}</brand_id>
        <brand_name>{$ResultWithCountry/brand_name/text()}</brand_name>
        <category1_id>{$ResultWithCountry/category1_id/text()}</category1_id>
        <category1_name>{$ResultWithCountry/category1_name/text()}</category1_name>
        <category2_id>{$ResultWithCountry/category2_id/text()}</category2_id>
        <category2_name>{$ResultWithCountry/category2_name/text()}</category2_name>
 </result>
};


<html/>
country:

(:module area_namespace page = 'http://basex.org/modules/web-page';:)
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateCountry")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
  %rest:form-param("country_name","{$country_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("currency","{$currency}","")
  %rest:form-param("time_out","{$time_out}","")
  function output:postinsert($country_id as xs:string,$country_name as xs:string,$description as xs:string,$currency as xs:string,$time_out as xs:string)
{
for $x in db:open($dbName,"country.xml")//resources
return insert nodes(
  <country>
  <country_id>{$country_id}</country_id>
  <country_name>{$country_name}</country_name>
  <description>{$description}</description>
  <currency>{$currency}</currency>
  <time_out>{$time_out}</time_out>
  </country>
  ) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllCountry")
  %rest:GET
 function output:viewCountry() 
{
 for $x in db:open($dbName,"country.xml")//resources/country
 order by $x/country_name ascending
 return 
 <result>
 <country_id>{$x/country_id/text()}</country_id>
 <country_name>{$x/country_name/text()}</country_name>
 <description>{$x/description/text()}</description>
 <currency>{$x/currency/text()}</currency>
 <time_out>{$x/timeout/text()}</time_out>
 </result>
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewCountryById")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
 function output:wbGetCountryById($country_id as xs:string) 
{
 for $x in db:open($dbName,"country.xml")//resources/country
 where $x/country_id=$country_id 
 order by $x/country_name ascending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetCounryByModel")
  %rest:POST
  %rest:form-param("model_id","{$model_id}","")
 function output:getCounryByModel($model_id as xs:string) 
{
 for $x in db:open($dbName,"country_model.xml")//resources/country_model
 where $x/model_id=$model_id 
 return $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewCountryNotById")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
 function output:viewareaNotById($country_id as xs:string) 
{
 for $x in db:open($dbName,"country.xml")//resources/country
 where $x/country_id!=$country_id
 return $x
};

(: update action:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateCountry")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
  %rest:form-param("country_name","{$country_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("currency","{$currency}","")
  function output:postupdate($country_id as xs:string,$country_name as xs:string,$description as xs:string,$currency as xs:string)
{
for $x in db:open($dbName,"country.xml")//resources/country
 where $x/country_id=$country_id
  return (
     replace value of node $x/country_name with $country_name,
     replace value of node $x/description with $description,
     replace value of node $x/currency with $currency
   )
};


(: update session, for mobilesessionsetting module:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb-Update-MobileSessionSetting")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
  %rest:form-param("time_out","{$time_out}","")
  function output:postupdate($country_id as xs:string,$time_out as xs:string)
{
for $x in db:open($dbName,"country.xml")//resources/country
 where $x/country_id=$country_id
  return (
     replace value of node $x/timeout with $time_out
   )
};


declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteCountry")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
  function output:postdelete($country_id as xs:string)
{
for $x in db:open($dbName,"country.xml")//resources/country
  where $x/country_id=$country_id
  return delete nodes $x
};

<html/>
city:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateCity")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  %rest:form-param("city_name","{$city_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("province_id","{$province_id}","province_id")
  function page:postinsert($city_id as xs:string,$city_name as xs:string,$description as xs:string,$province_id as xs:string)
{
 for $x in db:open($dbName,"city.xml")//resources
 return insert nodes(<city>
 <city_id>{$city_id}</city_id>
 <city_name>{$city_name}</city_name>
 <description>{$description}</description>
 <province_id>{$province_id}</province_id>
 </city>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllCity")
  %rest:GET
  function page:viewAllCity() 
{
let $cityInfor:=(
  for $ci in db:open($dbName,"city.xml")//resources/city
  return 
  <result>
    <city_id>{$ci/city_id/text()}</city_id>
    <city_name>{$ci/city_name/text()}</city_name>
    <description>{$ci/description/text()}</description>
    <province_id>{$ci/province_id/text()}</province_id>
  </result>
)
return
let $citywithProvinceInfor:=(
  for $citywithProvince in $cityInfor
  return 
  <result>
    <city_id>{$citywithProvince/city_id/text()}</city_id>
    <city_name>{$citywithProvince/city_name/text()}</city_name>
    <description>{$citywithProvince/description/text()}</description>
    <province_id>{$citywithProvince/province_id/text()}</province_id>
    <area_id>
    {
        for $provinceInfor in db:open($dbName,"province.xml")//resources/province
         where $provinceInfor/province_id = $citywithProvince/province_id
         return $provinceInfor/area_id/string()  
    }
    </area_id>
    <province_name>
      {
         for $provinceInfor in db:open($dbName,"province.xml")//resources/province
         where $provinceInfor/province_id = $citywithProvince/province_id
         return $provinceInfor/province_name/string()
      }
      </province_name>
  </result>
)
return 
let $citywithProvinceInfor2:=(
  for $citytoAreaInfor2 in $citywithProvinceInfor
  return 
  <result>
    <city_id>{$citytoAreaInfor2/city_id/text()}</city_id>
    <city_name>{$citytoAreaInfor2/city_name/text()}</city_name>
    <description>{$citytoAreaInfor2/description/text()}</description>
    <province_id>{$citytoAreaInfor2/province_id/text()}</province_id>
    <province_name>{$citytoAreaInfor2/province_name/text()}</province_name>
    <area_id>{$citytoAreaInfor2/area_id/text()}</area_id>
    <area_name>{$citytoAreaInfor2/area_name/text()}</area_name>
    <country_id>
      {
         for $areaInfor in db:open($dbName,"area.xml")//resources/area
         where $areaInfor/area_id = $citytoAreaInfor2/area_id
         return $areaInfor/country_id/string()
      }
      </country_id>
  </result>
)
return 
let $citywithAreaInfor:=(
  for $citytoAreaInfor in $citywithProvinceInfor2
  return
  <result>
    <city_id>{$citytoAreaInfor/city_id/text()}</city_id>
    <city_name>{$citytoAreaInfor/city_name/text()}</city_name>
    <description>{$citytoAreaInfor/description/text()}</description>
    <province_id>{$citytoAreaInfor/province_id/text()}</province_id>
    <province_name>{$citytoAreaInfor/province_name/text()}</province_name>
    <area_id>{$citytoAreaInfor/area_id/text()}</area_id>
    <country_id>{$citytoAreaInfor/country_id/text()}</country_id>
    <area_name>
      {
         for $areaInfor in db:open($dbName,"area.xml")//resources/area
         where $areaInfor/area_id = $citytoAreaInfor/area_id
         return $areaInfor/area_name/string()
      }
      </area_name>
  </result>
)
return 
let $citywithcountryInfor:=(
  for $citytocountryInfor in $citywithAreaInfor
  return
   <result>
    <city_id>{$citytocountryInfor/city_id/text()}</city_id>
    <city_name>{$citytocountryInfor/city_name/text()}</city_name>
    <description>{$citytocountryInfor/description/text()}</description>
    <province_id>{$citytocountryInfor/province_id/text()}</province_id>
    <province_name>{$citytocountryInfor/province_name/text()}</province_name>
    <area_id>{$citytocountryInfor/area_id/text()}</area_id>
    <area_name>{$citytocountryInfor/area_name/string()}</area_name>
    <country_id>{$citytocountryInfor/country_id/string()}</country_id>
    <country_name>
      {
         for $countryInfor in db:open($dbName,"country.xml")//resources/country
         where $countryInfor/country_id = $citytocountryInfor/country_id
         return $countryInfor/country_name/string()
      }
      </country_name>
  </result>
)
return 
for $x in $citywithcountryInfor 
order by $x/city_name descending 
return 
<resutl>
  <city_id>{$x/city_id/text()}</city_id>
    <city_name>{$x/city_name/text()}</city_name>
    <description>{$x/description/text()}</description>
    <province_id>{$x/province_id/text()}</province_id>
    <province_name>{$x/province_name/text()}    </province_name>
    <area_id>{$x/area_id/text()}</area_id>
    <area_name>{$x/area_name/text()}</area_name>
    <country_id>{$x/country_id/text()}</country_id>
    <country_name>{$x/country_name/text()}</country_name>
</resutl>
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-City-By-province_id")
  %rest:POST
  %rest:form-param("province_id","{$province_id}","")
  function output:wbgetCityByProvinceId($province_id as xs:string) 
{
 for $u in db:open($dbName,"city.xml")//resources/city 
 where $u/province_id=$province_id
 order by $u/city_name descending 
 return $u
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewCityById")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  function page:viewCityById($city_id as xs:string) 
{
 for $x in db:open($dbName,"city.xml")//resources/city
 where $x/city_id=$city_id 
 order by $x/city_name descending 
 return $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewCityNotById")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  function page:viewCityNotById($city_id as xs:string) 
{
 for $x in db:open($dbName,"city.xml")//resources/city
 where $x/city_id !=$city_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbUpdateCity")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  %rest:form-param("city_name","{$city_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("province_id","{$province_id}","province_id")
  function page:postupdate($city_id as xs:string,$city_name as xs:string,$description as xs:string,$province_id as xs:string)
{
for $x in db:open($dbName,"city.xml")//resources/city
where $x/city_id=$city_id
  return (
     replace value of node $x/city_name with $city_name,
     replace value of node $x/description with $description,
     replace value of node $x/province_id with $province_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteCity")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  function page:postdelete($city_id as xs:string)
{
for $x in db:open($dbName,"city.xml")//resources/city
where $x/city_id=$city_id
  return delete nodes $x
};
<html/>
channel:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateChannel")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
  %rest:form-param("channel_name","{$channel_name}","")
  %rest:form-param("description","{$description}","no passwd")
  function output:postinsert($channel_id as xs:string,$channel_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"channel.xml")//resources
return insert nodes(<channel><channel_id>{$channel_id}</channel_id><channel_name>{$channel_name}</channel_name><description>{$description}</description></channel>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllChannel")
  %rest:GET
 function output:wbGetAllChannel() 
{
 for $x in db:open($dbName,"channel.xml")//resources/channel
 order by $x/channel_name descending 
 return 
 <result>
 <channel_id>{$x/channel_id/text()}</channel_id>
 <channel_name>{$x/channel_name/text()}</channel_name>
 <description>{$x/description/text()}</description>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Channel-Into-Dropdowlist")
  %rest:GET
 function output:getChannelDropDownList() 
{
 for $x in db:open($dbName,"channel.xml")//resources/channel
 order by $x/channel_name descending 
 return <result>{$x/channel_id}{$x/channel_name}</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewChannelById")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
 function output:viewareaById($channel_id as xs:string) 
{
 for $x in db:open($dbName,"channel.xml")//resources/channel
 where $x/channel_id=$channel_id
 order by $x/channel_name descending 
 return $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewChannelNotById")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
 function output:viewareaNotById($channel_id as xs:string) 
{
 for $x in db:open($dbName,"channel.xml")//resources/channel
 where $x/channel_id!=$channel_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateChannel")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
  %rest:form-param("channel_name","{$channel_name}","")
  %rest:form-param("description","{$description}","no passwd")
  function output:postupdate($channel_id as xs:string,$channel_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"channel.xml")//resources/channel
 where $x/channel_id=$channel_id
  return (
     replace value of node $x/channel_name with $channel_name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteChannel")
  %rest:POST
  %rest:form-param("channel_id","{$channel_id}","")
  function output:postdelete($channel_id as xs:string)
{
for $x in db:open($dbName,"channel.xml")//resources/channel
  where $x/channel_id=$channel_id
  return delete nodes $x
};
<html/>
categoryhierarchy:

(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreatecategory_hierarchy")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("category1","{$category1}","no category1")
  %rest:form-param("category2","{$category2}","no category2")
  %rest:form-param("category3","{$category3}","no category3")
  function output:postinsert($id as xs:string,$category1 as xs:string,$category2 as xs:string,$category3 as xs:string)
{
 for $x in db:open("AP_Mobility_Dev")//category_hierarchylist
 return insert nodes(<category_hierarchy id='{$id}' category1='{$category1}' category2='{$category2}' category3='{$category3}'></category_hierarchy>) into $x 
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewcategory_hierarchy")
  %rest:GET
 function output:viewcategory_hierarchy() 
{
  
 for $x in db:open("AP_Mobility_Dev")//category_hierarchylist
 return $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbget-Category_Hierarchy-By-category_id")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  function output:wbgetShopByDealerId($category_id as xs:string) 
{
 for $u in db:open($dbName,"category_hierarchy.xml")//resources/category_hierarchy
 where $u/category_id_level_one=$category_id or $u/category_id_level_two=$category_id
 return $u
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdatecategory_hierarchy")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  %rest:form-param("category1","{$category1}","no category1")
  %rest:form-param("category2","{$category2}","no category2")
  %rest:form-param("category3","{$category3}","no category3")
  function output:postupdate($id as xs:string,$category1 as xs:string,$category2 as xs:string,$category3 as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//category_hierarchylist/category_hierarchy[@id=$id]
  return (
     replace value of node $x/@category1 with $category1,
     replace value of node $x/@category2 with $category2,
     replace value of node $x/@category3 with $category3
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeletecategory_hierarchy")
  %rest:POST
  %rest:form-param("id","{$id}","no mss")
  function output:postdelete($id as xs:string)
{
for $x in db:open("AP_Mobility_Dev")//category_hierarchylist/category_hierarchy[@id=$id]
  return delete nodes $x
};
<html/>
category:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateCategory")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("category_name","{$category_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("level","{$level}","level")
  function page:postinsert($category_id as xs:string,$category_name as xs:string,$description as xs:string,$level as xs:string)
{
 for $x in db:open($dbName,"category.xml")//resources
 return insert nodes(<category>
 <category_id>{$category_id}</category_id>
 <category_name>{$category_name}</category_name>
 <description>{$description}</description>
 <level>{$level}</level>
 </category>) into $x
};


declare
  %rest:path("/AP_Mobility_Dev/wbviewAllCategory")
  %rest:GET
 function output:viewcategory() 
{
 for $x in db:open($dbName,"category.xml")//resources/category
 order by $x/category_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllCategory1")
  %rest:GET
 function output:viewAllCategory1() 
{
 for $x in db:open($dbName,"category.xml")//resources/category
 where $x/level='1' 
 order by $x/category_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllCategory2")
  %rest:GET
 function output:viewAllCategory2() 
{
 for $x in db:open($dbName,"category.xml")//resources/category
 where $x/level='2' 
 order by $x/category_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewCategoryById")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  function page:viewBranchById($category_id as xs:string) 
{
 for $x in db:open($dbName,"category.xml")//resources/category
 where $x/category_id=$category_id 
 order by $x/category_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewCategoryNotById")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  function page:viewCategoryNotById($category_id as xs:string) 
{
 for $x in db:open($dbName,"category.xml")//resources/category
 where $x/category_id!=$category_id
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewCategoryByBulletin")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  function page:viewCategoryByBulletin($bulletin_id as xs:string) 
{
 for $x in db:open($dbName,"bulletin_category.xml")//resources/bulletin_category
 where $x/bulletin_id=$bulletin_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbUpdateCategory")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("category_name","{$category_name}","")
  %rest:form-param("description","{$description}","no passwd")
  %rest:form-param("level","{$level}","level")
  function page:postupdate($category_id as xs:string,$category_name as xs:string,$description as xs:string,$level as xs:string)
{
for $x in db:open($dbName,"category.xml")//resources/category
where $x/category_id=$category_id
  return (
     replace value of node $x/category_name with $category_name,
     replace value of node $x/description with $description,
     replace value of node $x/level with $level
   )
};
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteCategory")
  %rest:POST
  %rest:form-param("category_id","{$category_id}","category")
  function page:postdelete($category_id as xs:string)
{
for $x in db:open($dbName,"category.xml")//resources/category
where $x/category_id=$category_id
  return delete nodes $x
};
<html/>
bulletin:

(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_insertBulletin")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  %rest:form-param("start_date","{$start_date}","")
  %rest:form-param("end_date","{$end_date}","")
  %rest:form-param("content","{$content}","")
  function output:postinsert($bulletin_id as xs:string,$start_date as xs:string,$end_date as xs:string,$content as xs:string)
{
   let $server_date := format-dateTime(current-dateTime(),"[D01]/[M01]/[Y0001] [H01]:[m01]:[s01]")
for $x in db:open($dbName,"bulletin.xml")//resources
return insert nodes(
  <bulletin><bulletin_id>{$bulletin_id}</bulletin_id>
  <start_date>{$start_date}</start_date>
  <end_date>{$end_date}</end_date>
  <content>{$content}</content>
  <register_date>{$server_date}</register_date>
  </bulletin>
  ) into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_insertBulletinCategory")
  %rest:POST
  %rest:form-param("bulletin_category_id","{$bulletin_category_id}","")
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  %rest:form-param("category_id","{$category_id}","")
  function output:postinsert_Bulletin_Category($bulletin_category_id as xs:string,$bulletin_id as xs:string,$category_id as xs:string)
{
for $x in db:open($dbName,"bulletin_category.xml")//resources
return insert nodes(
  <bulletin_category>
        <bulletin_category_id>{$bulletin_category_id}</bulletin_category_id>
        <bulletin_id>{$bulletin_id}</bulletin_id>
        <category_id>{$category_id}</category_id>
  </bulletin_category>
  ) into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_insertBulletinUser")
  %rest:POST
  %rest:form-param("bulletin_user_id","{$bulletin_user_id}","")
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  %rest:form-param("user_id","{$user_id}","")
  function output:postinsert_Bulletin_User($bulletin_user_id as xs:string,$bulletin_id as xs:string,$user_id as xs:string)
{
for $x in db:open($dbName,"bulletin_user.xml")//resources
return insert nodes(
  <bulletin_user>
        <bulletin_user_id>{$bulletin_user_id}</bulletin_user_id>
        <bulletin_id>{$bulletin_id}</bulletin_id>
        <user_id>{$user_id}</user_id>
  </bulletin_user>
  ) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewAllBulletin")
  %rest:GET
 function output:viewbulletin() 
{
 for $x in db:open($dbName,"bulletin.xml")//resources/bulletin
 order by $x/content descending 
 return
 <result>
  <bulletin_id>{$x/bulletin_id/text()}</bulletin_id>
 <start_date>{$x/start_date/text()}</start_date>
 <end_date>{$x/end_date/text()}</end_date>
 <content>{$x/content/text()}</content>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewBulletinById")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
 function output:viewBulletinById($bulletin_id as xs:string) 
{
 for $x in db:open($dbName,"bulletin.xml")//resources/bulletin
 where $x/bulletin_id=$bulletin_id
 order by $x/content descending 
 return 
 <result>
  <bulletin_id>{$x/bulletin_id/text()}</bulletin_id>
 <start_date>{$x/start_date/text()}</start_date>
 <end_date>{$x/end_date/text()}</end_date>
 <content>{$x/content/text()}</content>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_viewBulletinNotById")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
 function output:viewBulletinNotById($bulletin_id as xs:string) 
{
 for $x in db:open($dbName,"bulletin.xml")//resources/bulletin
 where $x/bulletin_id !=$bulletin_id
 return 
 <result>
  <bulletin_id>{$x/bulletin_id/text()}</bulletin_id>
  <content>{$x/content/text()}</content>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wb_getUserByBulletin")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
 function output:getUserByBulletin($bulletin_id as xs:string) 
{
 for $x in db:open($dbName,"bulletin_user.xml")//resources/bulletin_user
 where $x/bulletin_id=$bulletin_id
 return
  <result>
 <bulletin_user_id>{$x/bulletin_user_id/text()}</bulletin_user_id>
 <bulletin_id>{$x/bulletin_id/text()}</bulletin_id>
 <user_id>{$x/user_id/text()}</user_id>
 </result>
};
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_updateBulletin")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  %rest:form-param("content","{$content}","")
  %rest:form-param("start_date","{$start_date}","")
  %rest:form-param("end_date","{$end_date}","")
    function output:updateBulletin($bulletin_id as xs:string,$content as xs:string,$start_date as xs:string,$end_date as xs:string)
{
  let $server_date := format-dateTime(current-dateTime(),"[D01]/[M01]/[Y0001] [H01]:[m01]:[s01]")
for $b in db:open($dbName,"bulletin.xml")//resources/bulletin
where $b/bulletin_id=$bulletin_id
  return (
     replace value of node $b/content with $content,
     replace value of node $b/start_date with $start_date,
     replace value of node $b/end_date with $end_date,
     replace value of node $b/register_date with $server_date
     )
};
(:delete bulletin_category khi thuc hien update:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteBulletin_Category")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  function output:deleteBulletin_Category($bulletin_id as xs:string)
{
 for $x in db:open($dbName,"bulletin_category.xml")//resources/bulletin_category
 where $x/bulletin_id=$bulletin_id
 return delete nodes $x
};

(:delete bulletin_user(promoter) khi thuc hien update:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteBulletin_Promoter")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  function output:deleteBulletin_Promoter($bulletin_id as xs:string)
{
 for $x in db:open($dbName,"bulletin_user.xml")//resources/bulletin_user
 where $x/bulletin_id=$bulletin_id
 return delete nodes $x
};
(:delete bulletin:)
declare
  %updating
  %rest:path("/AP_Mobility_Dev/wb_deleteBulletin")
  %rest:POST
  %rest:form-param("bulletin_id","{$bulletin_id}","")
  function output:deleteBulletin($bulletin_id as xs:string)
{
 for $x in db:open($dbName,"bulletin.xml")//resources/bulletin
 where $x/bulletin_id=$bulletin_id
 return delete nodes $x
 };
 
 declare
  %rest:path("/AP_Mobility_Dev/wb_getCategoryUser")
  %rest:GET
 function output:wbgetCategoryUser() 
{
  let $result:=(
  for $x in db:open($dbName,"category_user.xml")//resources/category_user
  return 
  <result>
  <category_user_id>{$x/category_user_id/text()}</category_user_id>
  <category_id>{$x/category_id/text()}</category_id>
  <category_name>{
    for $c in db:open($dbName,"category.xml")//resources/category
    where $c/category_id=$x/category_id
    return $c/category_name/text()  }
  </category_name>
   <user_id>{$x/user_id/text()}</user_id>
   <user_name>   {
    for $c in db:open($dbName,"user.xml")//resources/user
    where $c/user_id=$x/user_id
    return $c/full_name/text()  }
   </user_name>
  </result>
)
return 
for $c in $result
order by $c/category_name descending 
return
<result>
  <category_user_id>{$c/category_user_id/text()}</category_user_id>
  <category_id>{$c/category_id/text()}</category_id>
  <category_name>{$c/category_name/text()}</category_name>
   <user_id>{$c/user_id/text()}</user_id>
   <user_name>{$c/full_name/text()}</user_name>
</result>
};
<html/>
brand:

(:module namespace page = 'http://basex.org/modules/web-page';:)
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateBrand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  %rest:form-param("brand_name","{$brand_name}","")
  %rest:form-param("description","{$description}","")
  function page:postinsert($brand_id as xs:string,$brand_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"brand.xml")//resources
return insert nodes(
  <brand>
  <brand_id>{$brand_id}</brand_id>
  <brand_name>{$brand_name}</brand_name>
  <description>{$description}</description>
  </brand>
)
 into $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbInsert-Brand-Category")
  %rest:POST
  %rest:form-param("category_brand_id","{$category_brand_id}","")
  %rest:form-param("category_id","{$category_id}","")
  %rest:form-param("brand_id","{$brand_id}","")
  function page:wbcreateBrandCategory($category_brand_id as xs:string,$category_id as xs:string,$brand_id as xs:string)
{
for $x in db:open($dbName,"category_brand.xml")//resources
return insert nodes(<category_brand><category_brand_id>{$category_brand_id}</category_brand_id><category_id>{$category_id}</category_id><brand_id>{$brand_id}</brand_id></category_brand>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllBrand")
  %rest:GET
 function page:viewbrand() 
{
 for $x in db:open($dbName,"brand.xml")//resources/brand
 order by $x/brand_name ascending
 return 
  <result>
  <brand_id>{$x/brand_id/text()}</brand_id>
  <brand_name>{$x/brand_name/text()}</brand_name>
  <description>{$x/description/text()}</description>
 </result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewBrandById")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
 function page:viewareaById($brand_id as xs:string) 
{
 for $x in db:open($dbName,"brand.xml")//resources/brand
 where $x/brand_id=$brand_id
 order by $x/brand_name ascending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetCategoryNameByBrand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  function page:getCategoryNameByBrand($brand_id as xs:string) 
{
 let $category_brand_Infor:=(
  for $x in db:open($dbName,"category_brand.xml")//resources/category_brand
  where $x/brand_id=$brand_id 
return 
<result>
  <category_brand_id>{$x/category_brand_id/text()}</category_brand_id>
  <category_id>{$x/category_id/text()}</category_id>
  <brand_id>{$x/brand_id/text()}</brand_id>
</result>
)
return let $result:=(
for $category in $category_brand_Infor
return 
<result>
  <category_brand_id>{$category/category_brand_id/text()}</category_brand_id>
  <category_id>{$category/category_id/text()}</category_id>
  <brand_id>{$category/brand_id/text()}</brand_id>
  <category_name>
  {
    for $c in collection("AP_Mobility_Dev/category.xml")//resources/category
    where $c/category_id=$category/category_id
    return 
    $c/category_name/text()
  }
  </category_name>
  <level>
  {
    for $c in collection("AP_Mobility_Dev/category.xml")//resources/category
    where $c/category_id=$category/category_id
    return 
    $c/level/text()
  }
  </level>
</result>
)
return 
for $x in $result
order by $x/category_name descending 
return
<result>
  <category_brand_id>{$x/category_brand_id/text()}</category_brand_id>
  <category_id>{$x/category_id/text()}</category_id>
  <brand_id>{$x/brand_id/text()}</brand_id>
  <category_name>{$x/category_name/text()}</category_name>
  <level>  {$x/level/text()}</level>
</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetCategoryIdByBrand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  function page:getCategoryByBrand($brand_id as xs:string) 
{
 for $x in db:open($dbName,"category_brand.xml")//resources/category_brand
 where $x/brand_id=$brand_id
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewBrandNotById")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
 function page:viewareaNotById($brand_id as xs:string) 
{
 for $x in db:open($dbName,"brand.xml")//resources/brand
 where $x/brand_id!=$brand_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateBrand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  %rest:form-param("brand_name","{$brand_name}","")
  %rest:form-param("description","{$description}","")
  function page:postupdate($brand_id as xs:string,$brand_name as xs:string,$description as xs:string)
{
for $x in db:open($dbName,"brand.xml")//resources/brand
 where $x/brand_id=$brand_id
  return (
     replace value of node $x/brand_name with $brand_name,
     replace value of node $x/description with $description
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteBrand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  function page:postdelete($brand_id as xs:string)
{
for $x in db:open($dbName,"brand.xml")//resources/brand
  where $x/brand_id=$brand_id
  return delete nodes $x
};


declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdelete-Category-Brand")
  %rest:POST
  %rest:form-param("brand_id","{$brand_id}","")
  function page:wbdeleteCategoryBrand($brand_id as xs:string)
{
for $x in db:open($dbName,"category_brand.xml")//resources/category_brand
  where $x/brand_id=$brand_id
  return delete nodes $x
};

<html/>
branch:
declare namespace page = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option page:omit-xml-declaration "no";
declare option page:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateBranch")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  %rest:form-param("branch_name","{$branch_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("city_id","{$city_id}","city_id")
  function page:postinsert($branch_id as xs:string,$branch_name as xs:string,$description as xs:string,$city_id as xs:string)
{
 for $x in db:open($dbName,"branch.xml")//resources
 return insert nodes(<branch>
 <branch_id>{$branch_id}</branch_id>
 <branch_name>{$branch_name}</branch_name>
 <description>{$description}</description>
 <city_id>{$city_id}</city_id>
 </branch>) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Branch-By-city_id")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  function output:wbgetBranchByCityId($city_id as xs:string) 
{
 for $b in db:open($dbName,"branch.xml")//resources/branch 
 where $b/city_id=$city_id
 order by $b/branch_name descending
 return $b
};

declare
  %rest:path("/AP_Mobility_Dev/wbgetBranchIdNameIntoDropdowlist")
  %rest:GET
  function page:getBranchIdNameIntoDropdowlist() 
{
  for $b in db:open($dbName,"branch.xml")//resources/branch
  order by $b/branch_name descending
  return <result>{$b/branch_id}{$b/branch_name}</result>
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllBranch")
  %rest:GET
  function page:viewAllBranch() 
{
  let $branchwithCityInfor:=(
  for $br in db:open($dbName,"branch.xml")//resources/branch
  return 
  <result>
    <branch_id>{$br/branch_id/text()}</branch_id>
    <branch_name>{$br/branch_name/text()}</branch_name>
    <description>{$br/description/text()}</description>
    <city_id>{$br/city_id/text()}</city_id>
    <city_name>
      {
        for $ci in db:open($dbName,"city.xml")//resources/city
        where $ci/city_id=$br/city_id
        return $ci/city_name/text()
      }
    </city_name>
    <province_id>
      {
        for $ci in db:open($dbName,"city.xml")//resources/city
        where $ci/city_id=$br/city_id
        return $ci/province_id/text()
      }
    </province_id>
  </result>
)
return
let $branchToProvinceInfor :=(
  for $BP in $branchwithCityInfor
  return
  <result>
    <branch_id>{$BP/branch_id/text()}</branch_id>
    <branch_name>{$BP/branch_name/text()}</branch_name>
    <description>{$BP/description/text()}</description>
    <city_id>{$BP/city_id/text()}</city_id>
    <city_name>{$BP/city_name/text()}</city_name>
    <province_id>{$BP/province_id/text()}</province_id>
    <province_name>
      {
        for $pr in db:open($dbName,"province.xml")//resources/province
        where $pr/province_id=$BP/province_id
        return $pr/province_name/text()
      }
    </province_name>
    <area_id>
      {
        for $pr in db:open($dbName,"province.xml")//resources/province
        where $pr/province_id=$BP/province_id
        return $pr/area_id/text()
      }
    </area_id>
  </result>
)
return 
let $branchToAreaInfro:=(
  for $BA in $branchToProvinceInfor
  return
  <result>
     <branch_id>{$BA/branch_id/text()}</branch_id>
    <branch_name>{$BA/branch_name/text()}</branch_name>
    <description>{$BA/description/text()}</description>
    <city_id>{$BA/city_id/text()}</city_id>
    <city_name>{$BA/city_name/text()}</city_name>
    <province_id>{$BA/province_id/text()}</province_id>
    <province_name>{$BA/province_name/text()}</province_name>
    <area_id>{$BA/area_id/text()}</area_id>
    <area_name>
      {
         for $ar in db:open($dbName,"area.xml")//resources/area
        where $ar/area_id=$BA/area_id
        return $ar/area_name/text()
      }
    </area_name>
    <country_id>
      {
         for $ar in db:open($dbName,"area.xml")//resources/area
        where $ar/area_id=$BA/area_id
        return $ar/country_id/text()
      }
    </country_id>
  </result>
)
return
let $results:=(
  for $BC in $branchToAreaInfro
  return
  <result>
     <branch_id>{$BC/branch_id/text()}</branch_id>
    <branch_name>{$BC/branch_name/text()}</branch_name>
    <description>{$BC/description/text()}</description>
    <city_id>{$BC/city_id/text()}</city_id>
    <city_name>{$BC/city_name/text()}</city_name>
    <province_id>{$BC/province_id/text()}</province_id>
    <province_name>{$BC/province_name/text()}</province_name>
    <area_id>{$BC/area_id/text()}</area_id>
    <area_name>{$BC/area_name/text()}</area_name>
    <country_id>{$BC/country_id/text()}</country_id>
    <country_name>
      {
         for $co in db:open($dbName,"country.xml")//resources/country
        where $co/country_id=$BC/country_id
        return $co/country_name/text()
      }
    </country_name>
    </result>
)
return
for $BranchWithCountryInfro in $results
order by $BranchWithCountryInfro/branch_name descending 
return
<result>
    <branch_id>{$BranchWithCountryInfro/branch_id/text()}</branch_id>
    <branch_name>{$BranchWithCountryInfro/branch_name/text()}</branch_name>
    <description>{$BranchWithCountryInfro/description/text()}</description>
    <city_id>{$BranchWithCountryInfro/city_id/text()}</city_id>
    <city_name>{$BranchWithCountryInfro/city_name/text()}</city_name>
    <province_id>{$BranchWithCountryInfro/province_id/text()}</province_id>
    <province_name>{$BranchWithCountryInfro/province_name/text()}</province_name>
    <area_id>{$BranchWithCountryInfro/area_id/text()}</area_id>
    <area_name>{$BranchWithCountryInfro/area_name/text()}</area_name>
    <country_id>{$BranchWithCountryInfro/country_id/text()}</country_id>
    <country_name>
      {$BranchWithCountryInfro/country_name/text()}
    </country_name>
</result>
};

(: declare
  %rest:path("/AP_Mobility_Dev/wbviewBranchByCity")
  %rest:POST
  %rest:form-param("city_id","{$city_id}","")
  function page:viewBranchByCity($city_id as xs:string) 
{
 for $x in db:open($dbName,"branch.xml")//resources/branch
 where $x/city_id=$city_id
 return $x
}; :)

declare
  %rest:path("/AP_Mobility_Dev/wbviewBranchById")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function page:viewBranchById($branch_id as xs:string) 
{
 for $x in db:open($dbName,"branch.xml")//resources/branch
 where $x/branch_id=$branch_id
 order by $x/branch_name descending 
 return $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewBranchNotById")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function page:viewBranchNotById($branch_id as xs:string) 
{
 for $x in db:open($dbName,"branch.xml")//resources/branch
 where $x/branch_id!=$branch_id
 return $x
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbUpdateBranch")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  %rest:form-param("branch_name","{$branch_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("city_id","{$city_id}","city_id")
  function page:postupdate($branch_id as xs:string,$branch_name as xs:string,$description as xs:string,$city_id as xs:string)
{
for $x in db:open($dbName,"branch.xml")//resources/branch
where $x/branch_id=$branch_id
  return (
     replace value of node $x/branch_name with $branch_name,
     replace value of node $x/description with $description,
     replace value of node $x/city_id with $city_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteBranch")
  %rest:POST
  %rest:form-param("branch_id","{$branch_id}","")
  function page:postdelete($branch_id as xs:string)
{
for $x in db:open($dbName,"branch.xml")//resources/branch
where $x/branch_id=$branch_id
  return delete nodes $x
};
<html/>
area:

(:module area_namespace page = 'http://basex.org/modules/web-page';:)
declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:omit-xml-declaration "no";
declare option output:method "xhtml";
declare variable $dbName := "AP_Mobility_Dev";

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbcreateArea")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
  %rest:form-param("area_name","{$area_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("country_id","{$country_id}","")
  function output:postinsert($area_id as xs:string,$area_name as xs:string,$description as xs:string,$country_id as xs:string)
{
for $x in db:open($dbName,"area.xml")//resources
return insert nodes(
  <area><area_id>{$area_id}</area_id>
  <area_name>{$area_name}</area_name>
  <description>{$description}</description>
  <country_id>{$country_id}</country_id>
</area>
) into $x
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAllArea")
  %rest:GET
 function output:viewarea() 
{
    for $areaInfor in db:open($dbName,"area.xml")//resources/area
       order by $areaInfor/area_name ascending
       return 
       <result>
         <area_id>{$areaInfor/area_id/text()}</area_id>
         <area_name>{$areaInfor/area_name/text()}</area_name>
         <description>{$areaInfor/description/text()}</description>
         <country_id>{$areaInfor/country_id/text()}</country_id>
         <country_name>
         {
           for $c in collection("AP_Mobility_Dev/country.xml")//resources/country
           where $areaInfor/country_id=$c/country_id
           return $c/country_name/text()
         }
         </country_name>
       </result> 
};

declare
  %rest:path("/AP_Mobility_Dev/wbget-Area-By-country_id")
  %rest:POST
  %rest:form-param("country_id","{$country_id}","")
  function output:wbgetByCountryId($country_id as xs:string) 
{
 for $a in db:open($dbName,"area.xml")//resources/area 
 where $a/country_id=$country_id
 order by $a/area_name ascending
 return $a
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAreaById")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
 function output:viewareaById($area_id as xs:string) 
{
 for $areaInfor in db:open($dbName,"area.xml")//resources/area
 where $areaInfor/area_id=$area_id
 order by $areaInfor/area_name ascending
 return 
  <result>
         <area_id>{$areaInfor/area_id/text()}</area_id>
         <area_name>{$areaInfor/area_name/text()}</area_name>
         <description>{$areaInfor/description/text()}</description>
         <country_id>{$areaInfor/country_id/text()}</country_id>
  </result> 
};

declare
  %rest:path("/AP_Mobility_Dev/wbviewAreaNotById")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
 function output:viewareaNotById($area_id as xs:string) 
{
 for $areaInfor in db:open($dbName,"area.xml")//resources/area
 where $areaInfor/area_id!=$area_id
 return
  <result>
         <area_id>{$areaInfor/area_id/text()}</area_id>
         <area_name>{$areaInfor/area_name/text()}</area_name>
  </result> 
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbupdateArea")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
  %rest:form-param("area_name","{$area_name}","")
  %rest:form-param("description","{$description}","")
  %rest:form-param("country_id","{$country_id}","")
  function output:postupdate($area_id as xs:string,$area_name as xs:string,$description as xs:string,$country_id as xs:string)
{
for $x in db:open($dbName,"area.xml")//resources/area
 where $x/area_id=$area_id
  return (
     replace value of node $x/area_name with $area_name,
     replace value of node $x/description with $description,
     replace value of node $x/country_id with $country_id
   )
};

declare
  %updating
  %rest:path("/AP_Mobility_Dev/wbdeleteArea")
  %rest:POST
  %rest:form-param("area_id","{$area_id}","")
  function output:postdelete($area_id as xs:string)
{
for $x in db:open($dbName,"area.xml")//resources/area
  where $x/area_id=$area_id
  return delete nodes $x
};
<html/>
