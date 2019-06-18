![](https://github.com/lge-robot-navi/Intelligent-Information-Analysis-Platform/blob/master/2_SW_architeture/SDMS/SDMS_code_ratio.PNG)
![](https://github.com/lge-robot-navi/Intelligent-Information-Analysis-Platform/blob/master/2_SW_architeture/SDMS/SDMS_package.png)

## 상호 참조
* 양방향 의존성 → 단방향 의존성으로 단순화
### .admin.management → .admin.common으로 재구조화 개선 대상
* class com.lge.crawling.admin.common.util.CommonCode contains class com.lge.crawling.admin.management.system.service.CodeGroupService
* class com.lge.crawling.admin.common.util.CommonCode contains class com.lge.crawling.admin.management.system.service.CodeService
* class com.lge.crawling.admin.common.web.controller.LoginController contains class com.lge.crawling.admin.management.system.service.AdminService
* class com.lge.crawling.admin.common.web.controller.LoginController contains class com.lge.crawling.admin.management.system.service.GroupAuthService
* class com.lge.crawling.admin.common.util.CommonCode references class com.lge.crawling.admin.management.system.entity.CodeEntity
* class com.lge.crawling.admin.common.web.controller.HomeController references class com.lge.crawling.admin.management.system.entity.ProgramEntity
* class com.lge.crawling.admin.common.web.controller.HomeController references class com.lge.crawling.admin.management.system.entity.ProgramTreeRcsvEntity
* class com.lge.crawling.admin.common.web.controller.LoginController references class com.lge.crawling.admin.management.system.entity.AdminEntity
* class com.lge.crawling.admin.common.web.controller.LoginController references class com.lge.crawling.admin.management.system.entity.ProgramTreeEntity
* class com.lge.crawling.admin.common.web.controller.LoginController references class com.lge.crawling.admin.management.system.entity.ProgramTreeRcsvEntity
### .admin.management.sensorData → .admin.management.sensorDataInfo로 재구조화 개선 대상
class com.lge.crawling.admin.management.sensorDataInfo.service.SensorDataFilePackageInfoService contains interface com.lge.crawling.admin.management.sensorData.mapper.SensorDataTaggingGetInfoMapper
* interface com.lge.crawling.admin.management.sensorDataInfo.mapper.SensorDataFileInfoMapper references class com.lge.crawling.admin.management.sensorData.entity.SensorDataTaggingEntity
* class com.lge.crawling.admin.management.sensorDataInfo.service.SensorDataFileInfoService references class com.lge.crawling.admin.management.sensorData.entity.SensorDataTaggingEntity
* class com.lge.crawling.admin.management.sensorDataInfo.service.SensorDataFileInfoService.AjcClosure17 references class com.lge.crawling.admin.management.sensorData.entity.SensorDataTaggingEntity
* class com.lge.crawling.admin.management.sensorDataInfo.service.SensorDataFilePackageInfoService references class com.lge.crawling.admin.management.sensorData.entity.SensorDataTaggingGetInfoEntity
### .admin.common.web → .admin.common.util로 재구조화 개선 대상
* class com.lge.crawling.admin.common.util.JsonDataRequest references class com.lge.crawling.admin.common.web.entity.JsonEntity
* class com.lge.crawling.admin.common.util.JsonDataResponse references class com.lge.crawling.admin.common.web.entity.JsonEntity
### .admin.common → .admin.aspect로 재구조화 개선 대상
* class com.lge.crawling.admin.aspect.EntityAspect references class com.lge.crawling.admin.common.web.entity.BaseEntity