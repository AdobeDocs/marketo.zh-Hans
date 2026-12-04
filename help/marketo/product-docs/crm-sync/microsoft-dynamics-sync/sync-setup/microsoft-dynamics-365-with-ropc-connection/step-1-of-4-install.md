---
description: 了解如何在Dynamics 365中通过ROPC连接安装Marketo解决方案。 从Office 365导入解决方案并完成安装步骤。
title: 步骤4之1 — 安装具有资源所有者密码控制连接的Marketo解决方案
exl-id: aab3bbb8-4e52-4c40-94d1-631af1d63f9f
feature: Microsoft Dynamics
TQID: 'https://experienceleague.adobe.com/n6k54dW0WmIUFt7ErxsR1K6Ld-aEjhGSFLgVAZzTqL0'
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
source-wordcount: '287'
ht-degree: 2%
---
# 第1步（共4步）：安装具有资源所有者密码控制连接的Marketo解决方案 {#step-1-of-4-install-the-marketo-solution-ropc}

在同步[!DNL Microsoft Dynamics] 365和Marketo之前，您需要先在[!DNL Dynamics]中安装Marketo解决方案。**[!DNL Dynamics]需要管理员权限。**

>[!CAUTION]
>
>* 在初始同步完成之前，请勿启用自定义实体同步。 初始同步完成后，您将收到电子邮件通知。
>* 如果您为[!DNL Dynamics]同步启用了多重身份验证(MFA)，则必须禁用它才能使[!DNL Dynamics]与Marketo正确同步。 有关其他信息，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans)。

>[!NOTE]
>
>将Marketo同步到CRM后，如果不替换该实例，则无法执行新的同步。

>[!PREREQUISITES]
>
>[下载Marketo潜在客户管理解决方案](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/download-the-marketo-lead-management-solution.md)

1. 登录到&#x200B;**[[!DNL Microsoft Office 365]](https://login.microsoftonline.com/)**。

   ![](assets/image2015-3-16-15-3a58-3a55.png)

1. 单击![](assets/image2015-3-16-16-3a1-3a13.png)菜单并选择&#x200B;**[!UICONTROL CRM]**。

   ![](assets/image2015-3-16-16-3a0-3a10.png)

1. 单击![](assets/image2015-5-13-10-3a5-3a8.png)菜单。 在下拉菜单中选择&#x200B;**[!UICONTROL Settings]**，然后选择&#x200B;**[!UICONTROL Solutions]**。

   ![](assets/image2015-5-13-10-3a4-3a1.png)

1. 单击 **[!UICONTROL Import]**。

   ![](assets/image2015-3-19-8-3a34-3a8.png)

1. 单击 **[!UICONTROL Choose File]**。 您[下载了Select Marketo潜在客户管理解决方案](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/download-the-marketo-lead-management-solution.md)。 单击 **[!UICONTROL Next]**。

   ![](assets/image2015-10-9-14-3a44-3a14.png)

1. 查看解决方案信息并单击&#x200B;**[!UICONTROL View solution package details]**。

   ![](assets/image2015-10-9-15-3a4-3a16.png)

1. 检查完所有详细信息后，单击&#x200B;**[!UICONTROL Close]**。

   ![](assets/image2015-10-9-14-3a57-3a3.png)

1. 现在，返回“解决方案信息”页面，单击&#x200B;**[!UICONTROL Next]**。

   ![](assets/image2015-10-9-14-3a59-3a24.png)

1. 确保选中SDK选项复选框。 单击 **[!UICONTROL Import]**。

   ![](assets/image2015-10-9-15-3a7-3a12.png)

   >[!TIP]
   >
   >您需要启用浏览器上的弹出窗口才能完成安装过程。

1. 现在等待导入完成。

   ![](assets/image2015-3-11-11-3a34-3a9.png)

1. 单击 **[!UICONTROL Close]**。

   >[!NOTE]
   >
   >您可能会看到一条消息，显示“Marketo潜在客户管理已完成，但有警告”。 这是完全符合预期的。

   ![](assets/image2015-3-13-9-3a54-3a39.png)

1. “Marketo潜在客户管理”现在将出现在解决方案列表中。

   ![](assets/image2015-3-19-8-3a40-3a38.png)

1. 选择 **[!UICONTROL Marketo Lead Management]** 并点击 **[!UICONTROL Publish All Customizations]**。

   ![](assets/image2015-3-19-8-3a41-3a21.png)

   安装完成。

   >[!MORELIKETHIS]
   >
   >[第2步（共4步）：使用资源所有者密码控制连接设置Marketo解决方案](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/microsoft-dynamics-365-with-ropc-connection/step-2-of-4-set-up.md){target="_blank"}
