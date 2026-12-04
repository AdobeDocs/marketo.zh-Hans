---
unique-page-id: 3571830
description: 了解如何通过服务器到服务器连接将Marketo解决方案连接到Dynamics 365。 在Marketo Admin中输入同步用户信息并在启用同步之前进行验证。
title: 第3步（共3步） — 将Marketo解决方案与服务器到服务器连接连接
exl-id: e3ede749-f787-45d3-adb4-f71ef1221208
feature: Microsoft Dynamics
TQID: 'https://experienceleague.adobe.com/CtVAFVltlfzpVkB28kTjz7YTIdk-8sMKHKDEp5XQMuY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '444'
ht-degree: 1%
---
# 第3步（共3步）：将Marketo解决方案与服务器到服务器连接连接 {#step-3-of-3-connect-microsoft-dynamics-with-marketo-solution-s2s}

这是同步的最后一步。

>[!PREREQUISITES]
>
>* [第1步（共3步）：安装具有服务器到服务器连接的Marketo解决方案](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/microsoft-dynamics-365-with-s2s-connection/step-1-of-3-install.md){target="_blank"}
>* [第2步（共3步）：设置具有服务器到服务器连接的Marketo解决方案](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/microsoft-dynamics-365-with-s2s-connection/step-2-of-3-set-up.md){target="_blank"}

>[!NOTE]
>
>**需要管理员权限**

>[!IMPORTANT]
>
>如果您从Basic Authentication升级到[!DNL OAuth]，则需要联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans)以获取有关更新其他参数的帮助。 启用此功能将暂时停止同步，直到输入新凭据并重新启用同步为止。 如果您希望恢复到旧的身份验证模式，可以禁用该功能（直到2022年4月）。

>[!NOTE]
>
>在输入新凭据之前，您可以[在此处](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync.md){target="_blank"}验证它们。

## 输入[!DNL Dynamics]同步用户信息 {#enter-dynamics-sync-user-information}

1. 登录到Marketo并单击&#x200B;**[!UICONTROL Admin]**。

   ![](assets/login-admin.png)

1. 单击&#x200B;**[!UICONTROL CRM]**。

   ![](assets/image2015-3-16-9-3a47-3a34.png)

1. 选择 **[!UICONTROL Microsoft]**。

   ![](assets/image2015-3-16-9-3a50-3a6.png)

1. 在&#x200B;**[!UICONTROL Step 1: Enter Credentials]**&#x200B;中单击&#x200B;**[!UICONTROL Edit]**。

   ![](assets/image2015-3-16-9-3a48-3a43.png)

   >[!CAUTION]
   >
   >验证您的组织URL是否正确。 提交后无法还原后续架构更改。 如果使用的组织URL不正确，则需要新的Marketo订阅。 如果您不知道该URL，[请在此处了解如何查找该URL](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/view-the-organization-service-url.md){target="_blank"}。

1. 输入[!DNL Dynamics]同步用户信息，完成后单击&#x200B;**[!UICONTROL Save]**。

   ![](assets/step-3-of-3-connect-s2s-5.png)

   >[!NOTE]
   >
   >Marketo中的用户名必须与CRM中应用程序用户的[电子邮件地址](https://docs.microsoft.com/en-us/power-platform/admin/manage-application-users#view-or-edit-the-details-of-an-application-user){target="_blank"}匹配。 格式可以是`user@domain.com`或DOMAIN\user。

## 要同步的Select字段 {#select-fields-to-sync}

1. 在&#x200B;**[!UICONTROL Step 2: Select Fields to Sync]**&#x200B;中单击&#x200B;**[!UICONTROL Edit]**。

   ![](assets/image2015-3-16-9-3a51-3a28.png)

1. Select您希望同步到Marketo的字段，以便预先选择它们。 单击 **[!UICONTROL Save]**。

   ![](assets/image2016-8-25-15-3a6-3a11.png)

>[!NOTE]
>
>Marketo存储对要同步的字段的引用。 如果删除[!DNL Dynamics]中的字段，我们建议在禁用[同步](/help/marketo/product-docs/crm-sync/salesforce-sync/enable-disable-the-salesforce-sync.md)的情况下执行此操作。 然后通过编辑并保存[Select字段以同步](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/microsoft-dynamics-sync-details/microsoft-dynamics-sync-field-sync/editing-fields-to-sync-before-deleting-them-in-dynamics.md)来刷新Marketo中的架构。

## 同步自定义筛选器的字段 {#sync-fields-for-a-custom-filter}

如果已创建自定义过滤器，请进入并选择要与Marketo同步的新字段。

1. 转到[!UICONTROL Admin]并选择&#x200B;**[!UICONTROL Microsoft Dynamics]**。

   ![](assets/image2015-10-9-9-3a50-3a9.png)

1. 单击[!UICONTROL Field Sync Details]上的&#x200B;**[!UICONTROL Edit]**。

   ![](assets/image2015-10-9-9-3a52-3a23.png)

1. 向下滚动到字段并选中。 实际名称必须是new_synctomkto ，但“显示名称”可以是任何内容。 单击 **[!UICONTROL Save]**。

   ![](assets/image2016-8-25-15-3a7-3a35.png)

## 启用同步 {#enable-sync}

1. 在&#x200B;**[!UICONTROL Step 3: Enable Sync]**&#x200B;中单击&#x200B;**[!UICONTROL Edit]**。

   ![](assets/image2015-3-16-9-3a52-3a2.png)

   >[!CAUTION]
   >
   >Marketo不会针对[!DNL Microsoft Dynamics]同步或手动输入人员或潜在客户时自动执行重复数据删除。

1. 读取弹出窗口中的所有内容，输入您的电子邮件地址，然后单击&#x200B;**[!UICONTROL Start Sync]**。

   ![](assets/image2015-3-16-9-3a55-3a10.png)

1. 根据记录数量，初始同步可能需要几小时到几天时间。 完成后，您将收到电子邮件通知。

   ![](assets/image2015-3-16-9-3a59-3a51.png)
