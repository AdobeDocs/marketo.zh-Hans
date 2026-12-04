---
description: 了解预测受众模型和影响因素。 使用AI见解调整定位并提高营销活动性能。
title: 模型与洞察
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 2%
---
# 模型与洞察 {#models-and-insights}

模型的性能取决于输入数据的质量和完整性。 查看每个可能性AI模型的最大影响因素。 此外，还可了解导致活动注册率、活动出席率或取消订阅率提高/降低的前几个因素。

>[!NOTE]
>
>标有(+)的行为会对预测产生正向影响（反之亦然）。

使用以下方法评估模型的健康情况。

导航到Marketo Engage **[!UICONTROL Admin]**&#x200B;区域的&#x200B;**[!UICONTROL Predictive Audiences]**&#x200B;下的&#x200B;**[!UICONTROL Models and Data Health]**&#x200B;部分。 此处显示了所有模型及其状态。

![图像1](assets/models-and-insights-1.png)

* **训练状态**：指示模型是否正在积极训练（改进预测）。 每两周自动进行一次培训。 任何处于&#x200B;_处理_&#x200B;状态的模型最多可能需要24小时才能完成。 对于任何&#x200B;_失败_&#x200B;模型，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。
* **评分状态**：指示模型是否正在主动计算计划成员的预测（可能性百分比）。
* **性能**：根据数据完整性和数据质量对模型运行状况进行分类（请参阅下文）。
* **数据完整性**：存在/完成的数据属性的百分比。
* **数据质量**：包含良好可用数据的属性的百分比。
* **上次训练时间**：当前模型与每两周训练一次的新模型之间在评估中表现最佳的模型日期。
