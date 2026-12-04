---
unique-page-id: 11378713
description: 如何在智能营销活动智能列表中为Marketo自定义对象使用自定义对象添加或更改触发器，以及添加触发器和设置约束的步骤。
title: 基于自定义对象更改触发
exl-id: a2a3d82f-33ae-4191-b114-dbbf944a66c8
feature: Custom Objects
TQID: 'https://experienceleague.adobe.com/KjZuM-gPLIFa1umPF4pzN2OTak51i9I5TUcC7SacmZ8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '196'
ht-degree: 6%
---
# 基于自定义对象更改触发 {#trigger-off-custom-object-changes}

>[!NOTE]
>
>此功能仅可用：
>
>* 仅用于Marketo自定义对象，而不用于通过本机[!DNL Salesforce]或[!DNL Microsoft Dynamics]集成同步的自定义对象
>
>* 作为触发器，而不是过滤器
>
>联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans)以启用自定义对象更改触发器。

在智能营销活动的智能列表中，您可以在将自定义对象添加到人员或公司时触发流量操作。 您还可以创建一个在自定义对象中使用&#x200B;_change_&#x200B;作为触发器的智能列表。 例如，使用它可在课程名称更新时发送电子邮件。

>[!NOTE]
>
>更改自定义对象记录时，不会创建活动日志条目。

1. 在Marketo Engage中，转到&#x200B;**[!UICONTROL Marketing Activities]**。

   ![](assets/trigger-off-custom-object-changes-1.png)

1. 创建或打开现有的Smart Campaign，然后选择智能列表。

   ![](assets/trigger-off-custom-object-changes-2.png)

1. 搜索所需的触发器，并将其拖动到画布上。

   ![](assets/trigger-off-custom-object-changes-3.png)

1. 选择 [!UICONTROL trigger attribute]。

   ![](assets/trigger-off-custom-object-changes-4.png)

1. （可选）设置约束。

   ![](assets/trigger-off-custom-object-changes-5.png)

1. 更改将自动保存。

   ![](assets/trigger-off-custom-object-changes-6.png)

   >[!NOTE]
   >
   >* [创建智能列表](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md)
   >* [了解Marketo自定义对象](/help/marketo/product-docs/administration/marketo-custom-objects/understanding-marketo-custom-objects.md)
