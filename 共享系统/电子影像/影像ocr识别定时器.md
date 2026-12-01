# 影像ocr识别定时器


### 【定时器】影像ocr识别定时器
- com.ztessc.evs.job.ImageOcrTask
```sql
-- 查询需要进行ocr识别的image: ocrImages
select	EI.id,	EI.id as image_id,	EI.image_name,	EI.image_path,	EI.thumbnail_path,	EI.is_show_image as img_sec,	EI.order_num as img_order,	EI.classify_count as seg_counts,	EI.image_info_id,	EII.image_number
  from EID_IMAGE EI
		join EID_IMAGE_INFOS EII on EII.ID = EI.IMAGE_INFO_ID
		join EVS_OPERATION_TYPES EOT on EOT.ID = EII.OPERATION_TYPE_ID and EOT.GROUP_ID = EII.group_id
 where EI.OCR_FLAG in ('N', 'F')
   and EI.IMAGE_SOURCE_SYSTEM != 'FSSC'
   and EI.IMAGE_SOURCE_SYSTEM is not null
   and EII.IMAGE_PROCESS in ('01', '02')
   and EII.IMAGE_STATUS in ('COMPLEMENT', 'HEAVY_AND', 'UPLOADING', 'AUDITED')
   and EOT.OPERATION_TYPE_CODE = 'IMAGE_TYPE_BOE'

-- 获取真正需要识别的image
-- 影像任务的业务类型为【报账单据】, 来源系统为【扫描端】,影像任务状态为【已上传】【待重扫】【待补扫】【已审核】，影像处理为【影像比对】或者【影像写入】
select	EII.ID,	EII.ID as IMAGE_INFO_ID,	EII.IMAGE_PROCESS,	EII.GROUP_ID,	EII.IMAGE_NUMBER,	EII.IMAGE_COUNT,	EII.IMAGE_STATUS,	EII.UPLOAD_DATE, 	EII.UPLOAD_EMPLOYEE_ID,
	(select  look.meaning from evs_lookup_values look
	where look.group_id = EII.group_id
		and look.lookup_code = EII.image_status
		and look.lookup_type = 'IMG_STATUS_TYPE'
		and look.enabled = 'Y') as STATUS,
	(select o.operation_type_code from evs_operation_types o
	where EII.operation_type_id = o.id and o.enabled = 'Y') as OPERATION_TYPE
from
	EID_IMAGE_INFOS EII
where	EII.IMAGE_PROCESS in ('01', '02')
	and EII.IMAGE_STATUS in ('COMPLEMENT', 'HEAVY_AND', 'UPLOADING', 'AUDITED')
	and EII.SOURCE_CODE != 'EAS'
	and EII.SOURCE_CODE is not null
	and EII.id in ('26a0b0e7865b47c5852594512145b545') -- 影像任务id
	and EII.OPERATION_TYPE_ID in (
	select	EOT.ID
	from 	EVS_OPERATION_TYPES EOT
	where	EOT.OPERATION_TYPE_CODE = 'IMAGE_TYPE_BOE'
		and EOT.GROUP_ID = EII.group_id)

		
```
