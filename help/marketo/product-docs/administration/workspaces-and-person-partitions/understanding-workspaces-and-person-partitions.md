---
unique-page-id: 2360309
description: 了解工作区如何组织营销资产以及人员分区如何充当单独的数据库。
title: 了解工作区和人员分区
exl-id: 27d00a0d-ebf1-4dff-b41e-1644ec9dbd28
feature: Partitions, Workspaces
TQID: 'https://experienceleague.adobe.com/Ex-WBSNYTFvevcwryuO4CzUsg79nOmjkVx4WMUx9nqA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: b4e49ca2-9149-5443-90e6-11978bb87c2f
    internal-label: Partitions
  - id: fffc2f21-ba05-5d98-924c-16da987a5b69
    internal-label: Workspaces
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 74%
---
# 了解工作区和人员分区 {#understanding-workspaces-and-person-partitions}

## 工作区 {#workspaces}

>[!CAUTION]
>
>工作区的设置可能较为复杂。 联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans)以了解他们是否适合您。

工作区是 Marketo 中彼此独立的区域，用于存放项目、登陆页面、电子邮件等营销资源。 工作区可供多位用户共同使用。 每位用户可以访问一个或多个工作区。

>[!NOTE]
>
>**示例**
>
>您可能使用工作区的原因包括：
>
>* 地域：欧洲、亚洲和北美的营销团队各自使用独立的工作区
>* 业务单元：[!DNL Quicken]、[!DNL Quickbooks] 和 [!DNL TurboTax] 各自拥有独立的工作区
>
>在上述情况下，进行区分是因为各自使用的营销资源完全不同。 如果需要共享营销资源，那么工作区可能并不适合您的需求。

>[!NOTE]
>
>了解如何[创建新工作区](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-new-workspace.md)。

## 跨工作区共享 {#sharing-across-workspaces}

以下步骤说明了如何在工作区之间共享资源。 该方法适用于所有可共享的内容；此示例以分段为例。

>[!NOTE]
>
>只能共享包含资源的父文件夹，不能共享其子文件夹。

1. 单击 **[!UICONTROL Database]**。

   ![](assets/understanding-workspaces-and-person-partitions-1.png)

1. 右键点击“分段”文件夹，然后点击 **[!UICONTROL New Folder]**。

   ![](assets/understanding-workspaces-and-person-partitions-2.png)

1. 为文件夹命名，然后点击 **[!UICONTROL Create]**。

   ![](assets/understanding-workspaces-and-person-partitions-3.png)

1. 将需要共享的资产移动到该文件夹中。

   ![](assets/understanding-workspaces-and-person-partitions-4.png)

1. 右键点击该文件夹，并选择 **[!UICONTROL Share Folder]**。

   ![](assets/understanding-workspaces-and-person-partitions-5.png)

1. 选择要共享该文件夹的工作区，然后点击 **[!UICONTROL Save]**。 “共享文件夹”对话框只会显示您有权限查看的工作区。

   ![](assets/understanding-workspaces-and-person-partitions-6.png)

   >[!NOTE]
   >
   >现在，原始文件夹将有一个绿色的小箭头，指示该文件夹已共享。 在共享的工作区中，该文件夹将显示一个锁定图标，表示为只读。

以下项目可以在不同工作区之间共享。

* 电子邮件模板
* 登陆页面模板
* 模型
* 智能营销活动
* [智能列表](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/reference-a-list-or-smart-list-across-workspaces.md)
* [分段](/help/marketo/product-docs/administration/workspaces-and-person-partitions/share-segmentations-across-workspaces-and-partitions.md)
* 代码段

## 跨工作区克隆 {#cloning-across-workspaces}

对于不是模板的资产，建议在项目中将其克隆为本地资产。 在具备相应访问权限的情况下，您可以将以下资源拖放到另一个工作区中：

* 项目
* 电子邮件
* 登陆页面
* 表单

>[!IMPORTANT]
>
>虽然上述所有项目都可以跨工作区克隆，但电子邮件、表单和登陆页面在克隆时&#x200B;_必须位于某个项目中_。

>[!NOTE]
>
>在克隆包含模板的资源时，相关模板必须已共享给目标工作区。

## 将资源移动到其他工作区 {#moving-assets-to-other-workspaces}

要将资源移动到新的工作区，请先将其放入一个文件夹中，然后将该文件夹拖动到目标工作区。

>[!NOTE]
>
>包含成员的程序不能从一个工作区移动到另一个工作区。

## 人员分区 {#person-partitions}

人员分区的作用类似于独立的数据库。 每个分区都有自己独立的人员数据，不会与其他分区进行去重或混合。 如果您的业务用例需要具有相同电子邮件地址的重复记录，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans)。

您可以按以下配置方式将人员分区分配给[工作区](create-a-new-workspace.md)：

* 一个工作区对一个人分区(1:1)
* 一个工作区对应多个人员分区（1:x）
* 多个工作区到一人分区(x：1)

>[!NOTE]
>
>您可能使用人员分区的原因包括：
>
>* 您的工作区不仅有不同的资源，而且还未共享任何人员
>* 出于其他业务原因，您需要允许存在重复记录

>[!CAUTION]
>
>人员分区彼此之间不会交互，因此在设置时需格外谨慎。

>[!NOTE]
>
>了解如何[创建人员分区](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-person-partition.md)。
