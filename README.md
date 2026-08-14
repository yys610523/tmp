这张图片展示的是 **产品下架流程图**（`Product Demise Workflow v.5`）。图中通过泳道图（Swimlane Diagram）清晰界定了 **5 个参与方/系统** 之间的协作逻辑。

---

## 一、 流程图节点与逻辑文字解析

### 参与方 (泳道)

1. **Local Product Manager (LPM)**：本地产品经理
2. **Local 2LOD**：本地第二道防线（风险与合规审查）
3. **Local Product Committee (LPOC)**：本地产品委员会
4. **Local Admin**：本地管理员
5. **System**：系统自动处理

---

### 详细流程步骤

1. **LPM 发起阶段**
* **Start**：流程启动。
* **Initiates Request**：LPM 发起产品下架申请（Product Demise Request）。
* **Complete Details**：LPM 根据产品提供商的“产品退市模板”补全产品细节，可通过上传离线下架模板（仅适用于保险产品），或在 PMGS 系统内置预定义模板中填写。
* **Submit for Review**：提交产品给 2LOD 进行审查和背书。


2. **2LOD 审核阶段**
* **Review Risk Assessment**：2LOD 审查并背书 LPM 提交的风险评估。
* **System Notification**：提交的同时，系统向风险管理人员发送邮件通知（支持自定义触发）。
* **Information Validated 判定**：
* **No（未通过）**：打回至 LPM 重新提交（`Submit Product for 2LOD...`）。
* **Yes（通过）**：流转至 LPOC 进行审批。




3. **LPOC 审批阶段**
* **LPOC Approval 判定**：
* **GPB&W and Retail 业务**：流转至 Local Admin 创建变更申请。
* **Insurance 业务**：直接审批通过，进入 **Process Ends**（流程结束）。




4. **Local Admin 审批与系统更新阶段**
* **Admin Approval**：创建带有更新细节的变更申请并由 Admin 审批。
* **Approved**：Admin 审批通过后，流程结束（**Process Ends**）。
* **系统自动操作**：
* 更新产品 GPI（`Product GPI update`）。
* 向 Global Product Head（全球产品负责人）发送下架完成邮件通知。





---

## 二、 Mermaid 流程图 (Flowchart)

```mermaid
flowchart TD
    subgraph LPM ["Local Product Manager (LPM)"]
        Start(("Start")) --> A1["Local Product Manager Initiates Product Demise Request"]
        A1 --> A2["LPM complete the product details as per the product provider Product Withdrawal Template either by uploading offline Demise Template (applicable only for Insurance products) or providing information in the pre-defined template within PMGS"]
        A2 --> A3["Submit Product for 2LOD review and endorsement"]
    end

    subgraph L2LOD ["Local 2LOD"]
        B1["2LOD review and endorse the risk assessment submitted by LPM"]
        B2{"Information validated"}
    end

    subgraph LPOC ["Local Product Committee (LPOC)"]
        C1{"LPOC Approval"}
    end

    subgraph Admin ["Local Admin"]
        D1["Change request created with the updated details for Admin Approval"]
        End(("Process Ends"))
    end

    subgraph Sys ["System"]
        S1["Mail notification to the risk stewards for completing the endorsement. Custom trigger for the notifications, if needed."]
        S2["Product GPI update"]
        S3["Demise process completion mail notification to Global Product head"]
    end

    %% 流程连接
    A3 --> B1
    A3 --> S1
    B1 --> B2
    
    B2 -- "No" --> A3
    B2 -- "Yes" --> C1
    
    C1 -- "GPB&W and Retail" --> D1
    C1 -- "Insurance" --> End
    
    D1 -- "Approved" --> End
    D1 --> S2
    D1 --> S3

```

---

## 三、 Mermaid 时序图 (Sequence Diagram)

时序图更直观地展现了各角色与系统之间的交互顺序：

```mermaid
sequenceDiagram
    autonumber
    actor LPM as Local Product Manager (LPM)
    actor L2LOD as Local 2LOD
    actor LPOC as Local Product Committee (LPOC)
    actor Admin as Local Admin
    participant Sys as System

    %% 1. 发起阶段
    LPM->>LPM: 发起产品下架申请 (Initiates Request)
    LPM->>LPM: 填写产品退市详情 (PMGS / 离线模板)
    LPM->>L2LOD: 提交 2LOD 审查 (Submit for 2LOD review)
    LPM->>Sys: 触发风控人员邮件通知 (Mail to risk stewards)

    %% 2. 2LOD 审核
    loop 风险审核与校验
        L2LOD->>L2LOD: 审查并背书风险评估 (Risk Assessment)
        alt 信息校验未通过 (Information Validated = No)
            L2LOD-->>LPM: 退回重新提交
        end
    end

    L2LOD->>LPOC: 信息校验通过 (Information Validated = Yes)

    %% 3. LPOC 审批分流
    alt 业务类型：Insurance
        LPOC-->>Admin: 审批通过，直接结案 (Process Ends)
    else 业务类型：GPB&W and Retail
        LPOC->>Admin: 创建变更申请待 Admin 审批 (Change Request)
        Admin->>Admin: Admin 审批通过 (Approved)
        Admin->>Sys: 触发产品 GPI 更新 (Product GPI update)
        Admin->>Sys: 发送结案邮件至 Global Product Head
        Admin-->>Admin: 流程结束 (Process Ends)
    end

```
