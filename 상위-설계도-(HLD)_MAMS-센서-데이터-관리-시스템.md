![](https://github.com/lge-robot-navi/Intelligent-Information-Analysis-Platform/blob/master/2_SW_architeture/MAMS/MAMS_code_ratio.PNG)
![](https://github.com/lge-robot-navi/Intelligent-Information-Analysis-Platform/blob/master/2_SW_architeture/MAMS/MAMS_package.png)

## 상호 참조
* 양방향 의존성 → 단방향 의존성으로 단순화
### .mams.management.system → .mams.common으로 재구조화 개선 대상
* class com.lge.mams.common.util.CommonCode references class com.lge.mams.management.system.entity.CodeEntity
* class com.lge.mams.common.web.controller.HomeController references class com.lge.mams.management.system.entity.ProgramEntity
* class com.lge.mams.common.web.controller.HomeController references class com.lge.mams.management.system.entity.ProgramTreeRcsvEntity
* class com.lge.mams.common.web.controller.LoginController references class com.lge.mams.management.system.entity.AdminEntity
* class com.lge.mams.common.web.controller.LoginController references class com.lge.mams.management.system.entity.ProgramTreeEntity
* class com.lge.mams.common.web.controller.LoginController references class com.lge.mams.management.system.entity.ProgramTreeRcsvEntity
* class com.lge.mams.common.util.CommonCode contains class com.lge.mams.management.system.service.CodeGroupService
* class com.lge.mams.common.util.CommonCode contains class com.lge.mams.management.system.service.CodeService
* class com.lge.mams.common.web.controller.LoginController contains class com.lge.mams.management.system.service.AdminService
* class com.lge.mams.common.web.controller.LoginController contains class com.lge.mams.management.system.service.GroupAuthService
### .mams.agentif → .mams.jpa로 재구조화 개선 대상
* class com.lge.mams.jpa.model.TbAgentStat references class com.lge.mams.agentif.model.DataAgentStat
* class com.lge.mams.jpa.model.TbAgentStat references class com.lge.mams.agentif.model.Header
* class com.lge.mams.jpa.model.TbEventInfo references class com.lge.mams.agentif.model.DataAgentEvent
* class com.lge.mams.jpa.model.TbEventInfo references class com.lge.mams.agentif.model.Header
### .mams.common → .mams.aspect로 재구조화 개선 대상
* class com.lge.mams.aspect.EntityAspect references class com.lge.mams.common.web.entity.BaseEntity