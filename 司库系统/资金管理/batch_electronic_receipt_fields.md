# `batchElectronicReceipt` 接口入参字段来源说明

- **接口方法**：`cn.ztessc.client.ZfsFmsSettlementDaoErsClient#batchElectronicReceipt`
- **定时器入口**：[JobCenter.java#L3014-L3049](file:///D:/代码/BackEnd/4.2.0.4/zfs-fms/zfs-fms-server-core/src/main/java/cn/ztessc/service/task/JobCenter.java#L3014-L3049)（`synEleReceiptToFile`）
- **入参组装位置**：[FmsElectronicReceiptForJobService.java](file:///D:/代码/BackEnd/4.2.0.4/zfs-fms/zfs-fms-settlement-core/src/main/java/cn/ztessc/service/payment/FmsElectronicReceiptForJobService.java)
  - `receiptListTransMap`（[L953-L1042](file:///D:/代码/BackEnd/4.2.0.4/zfs-fms/zfs-fms-settlement-core/src/main/java/cn/ztessc/service/payment/FmsElectronicReceiptForJobService.java#L953-L1042)）
  - `receiptfieldTransMap`（[L1149-L1244](file:///D:/代码/BackEnd/4.2.0.4/zfs-fms/zfs-fms-settlement-core/src/main/java/cn/ztessc/service/payment/FmsElectronicReceiptForJobService.java#L1149-L1244)）
  - `receiptSimpleTrans`（[L1251-L1310](file:///D:/代码/BackEnd/4.2.0.4/zfs-fms/zfs-fms-settlement-core/src/main/java/cn/ztessc/service/payment/FmsElectronicReceiptForJobService.java#L1251-L1310)）

---

## 一、直接来自电子回单表（`FmsElectronicReceiptDTO`）

在 `receiptSimpleTrans` 方法中直接映射：

| 参数字段 | 含义 | 来源字段 / 转换逻辑 |
|---|---|---|
| `rowId` | 行ID | `fmsElectronicReceipt.getId()` |
| `bankReceiptId` | 电子回单主键ID | `fmsElectronicReceipt.getId()` |
| `ebankslipNo` | 回单编号 | `fmsElectronicReceipt.getReceiptNo()` |
| `transType` | 交易类型 | `fmsElectronicReceipt.getTransactionTypeName()` |
| `transDate` | 记账日期 / 交易日期 | `fmsElectronicReceipt.getTransactionDate()`，格式化为 `yyyy-MM-dd` |
| `transFlow` | 交易流水号 | `fmsElectronicReceipt.getBatchNumber()`（判空后赋值） |
| `transCurreny` | 交易币种 | `fmsElectronicReceipt.getPaymentCurrency()`（判空后赋值） |
| `transAmount` | 交易金额 | `String.valueOf(fmsElectronicReceipt.getApplyAmount())`（判空后赋值） |
| `payAccName` | 付款户名 | `fmsElectronicReceipt.getPayerBankAccountName()`（判空后赋值） |
| `payAccNo` | 付款账号 | `fmsElectronicReceipt.getPayerBankAccountNum()`（判空后赋值） |
| `payAccBank` | 付款账号开户行 | `fmsElectronicReceipt.getPayerBankBranchName()`（判空后赋值） |
| `recAccName` | 收款户名 | `fmsElectronicReceipt.getGatherBankAccountName()`（判空后赋值） |
| `recAccNo` | 收款账号 | `fmsElectronicReceipt.getGatherBankAccountNum()`（判空后赋值） |
| `recAccBank` | 收款账号开户行 | `fmsElectronicReceipt.getGatherBankBranchName()`（判空后赋值） |
| `bankSource` | 回单来源 | 固定值 `FmsConstants.FMS`（`"fms"`） |
| `filePath` | 文件路径 | `fmsElectronicReceipt.getSyncFileUrl()`（判空后赋值） |

---

## 二、关联查询与缓存组装字段

在 `receiptListTransMap` 和 `receiptfieldTransMap` 方法中组装：

| 参数字段 | 含义 | 来源与组装逻辑 |
|---|---|---|
| `groupCode` | 集团编码 | 通过 `fmsElectronicReceipt.getGroupId()` 查询 `GROUP_PUBLIC` 缓存获取 `code` |
| `leCode` | 核算主体编码 | 1. 付款取 `payerBankAccountNum`，收款取 `gatherBankAccountNum`<br>2. 调 `fmsAccountService.findAccountByBankNumberList` 获取 `leId`<br>3. 通过 `leId` 查询 `FULECC` 缓存获取 `code` |
| `sobCode` | 账套编码 | 1. 由上述 `leId` 查询 `FULECC` 缓存，从 `obj` 中取 `sobId`<br>2. 通过 `sobId` 查询 `SOB` 缓存获取 `code` |
| `voucherSeq` | 凭证号 | 通过 `fmsEleVoucherNoService.queryByElectronicId(electronicId)` 查询，多条以 `^`（`Constant.DELIMITER_ANGLE_ESCAPE`）拼接 |
| `boeNum` | 报账单号 | 通过 `fmsEleBoeNoService.queryByElectronicId(electronicId)` 查询，多条以 `^`（`Constant.DELIMITER_ANGLE_ESCAPE`）拼接 |

### 特殊业务规则说明
1. **付款类型（`transactionType = "0"`）**：
   - 若同时存在凭证号（`voucherList`）和单据号（`boeList`），**只传 `voucherSeq`，不传 `boeNum`**（此时 `boeNum` 为 `null`）。
   - 若两者均为空且 `operationType` 不为 `"1"`，则跳过该条记录不推送。
2. **收款类型（`transactionType = "1"`）**：
   - 存在凭证号或单据号时分别赋值 `voucherSeq` 和 `boeNum`。
   - 受系统参数 `GATHER_CORRELATION_BOE_ERP` 控制：默认为 `"Y"`，若未关联报账单（`boeList` 为空）则跳过不推送。
