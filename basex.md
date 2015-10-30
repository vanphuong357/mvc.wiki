let $listCity :=
(
  for $ci in collection("ApMobilityDev/city.xml")//resources/city
  return $ci
)
return
let $listCityWithProvince :=(
for $cityInfo in $listCity
return
  <result>
      <city_id>{$cityInfo/city_id/text()}</city_id>
      <city_name>{$cityInfo/city_name/text()}</city_name>
      <description>{$cityInfo/description/text()}</description>
      <province_id>{$cityInfo/province_id/text()}</province_id>
      <province_name>
      {
         for $provinceInfo in collection("ApMobilityDev/province.xml")//resources/province
         where $provinceInfo/province_id = $cityInfo/province_id
         return $provinceInfo/province_name/string()
      }
      </province_name>
      <area_id>
      {
         for $provinceInfo in collection("ApMobilityDev/province.xml")//resources/province
         where $provinceInfo/province_id = $cityInfo/province_id
         return $provinceInfo/area_id/string()
      }
      </area_id>
  </result>
)
 for $cityWithProvinceInfo in $listCityWithProvince
return
  <result>
      <city_id>{$cityWithProvinceInfo/city_id/text()}</city_id>
      <city_name>{$cityWithProvinceInfo/city_name/text()}</city_name>
      <description>{$cityWithProvinceInfo/description/text()}</description>
      <province_id>{$cityWithProvinceInfo/province_id/text()}</province_id>
      <province_name>{$cityWithProvinceInfo/province_name/text()}</province_name>
      <area_id>{$cityWithProvinceInfo/province_id/text()}</area_id>
      <area_name>
      {
         for $areaInfo in collection("ApMobilityDev/area.xml")//resources/area
         where $areaInfo/area_id = $cityWithProvinceInfo/area_id
         return $areaInfo/area_name/string()
      }
      </area_name>
  </result> 