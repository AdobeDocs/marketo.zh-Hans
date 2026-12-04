---
unique-page-id: 11377395
description: 在一个实例中为多个品牌添加额外的品牌域，以便每个品牌都有自己的品牌跟踪链接。
title: 添加附加品牌域名
exl-id: df6e5afe-dbb0-4fbe-bf06-79d92a91b986
feature: Email Setup
TQID: 'https://experienceleague.adobe.com/sPW8Gy4nhaxQ3kx7VPMaPG1ZrmE8ZnAN65qas0Idwqw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
subfeature_v2:
  - id: a03c57fb-0705-4a0d-b463-bbc931d4cefa
    internal-label: Email setup
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '683'
ht-degree: 14%
---
# 添加附加品牌域名 {#add-an-additional-branding-domain}

当您从单个Marketo实例中运行多个品牌并希望每个品牌都有自己的品牌跟踪链接时，可以添加额外的品牌推广域。

>[!PREREQUISITES]
>
>在添加其他品牌域之前，您必须[将通用跟踪链接](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"}替换为品牌域。

1. 在“我的Marketo”中，单击&#x200B;**[!UICONTROL Admin]**。

   ![](assets/add-an-additional-branding-domain-1.png)

1. 单击 **[!UICONTROL Email]**。

   ![](assets/add-an-additional-branding-domain-2.png)

1. 单击&#x200B;**[!UICONTROL Add]**&#x200B;可添加其他品牌策略域。

   ![](assets/add-an-additional-branding-domain-3.png){width="600"}

1. 输入新品牌化域的名称，选择&#x200B;_生成主域_&#x200B;和/或&#x200B;_生成SSL证书_（均为可选），然后单击&#x200B;**[!UICONTROL Save]**。

   ![](assets/add-an-additional-branding-domain-4.png)

>[!NOTE]
>
>* _设为主要域_：设为主要域，设为“默认”的所有现有未发送电子邮件和所有新创建的电子邮件将默认设为主要域。 您可以[根据每封电子邮件](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/overwrite-primary-domain-for-emails.md){target="_blank"}覆盖此内容。
>
>* _生成SSL证书_：您可以通过创建域来创建安全套接字层(SSL)。 第一个跟踪域将启动一次性的基础架构设置，这可能需要几个小时。 完成后，您将收到通知，然后您可以设置第一个域。 要将SSL添加到现有域，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。

## 编辑现有域的SSL

按照以下步骤为现有域启用SSL。

1. 从&#x200B;_[!UICONTROL Admin]_&#x200B;区域，选择&#x200B;**[!UICONTROL Email]**。

1. 在&#x200B;_[!UICONTROL Domain]_&#x200B;选项卡上，选择域行并单击&#x200B;**[!UICONTROL Add SSL]**。

   ![管理员 — 电子邮件 — 域 — 添加SSL](./assets/admin-email-branding-domain-add-ssl.png){width="600"}

1. 在对话框中，单击&#x200B;**[!UICONTROL Confirm]**。

   ![添加SSL — 确认](./assets/generate-ssl-cert-confirm.png){width="400"}

## 错误消息 {#error-messages}

<table><thead>
  <tr>
    <th>错误</th>
    <th>详细信息</th>
  </tr></thead>
<tbody>
<tr>
    <td><i>域已存在。</i></td>
    <td>具有相同名称的域已存在。</td>
  </tr>
  <tr>
    <td><i>域未映射到默认域。</i></td>
    <td>自定义域未正确映射到默认域。 验证域映射设置并确保DNS配置指向正确的默认域。</td>
  </tr>
  <tr>
    <td><i>由于不支持的CAA记录，无法颁发SSL证书。 请求您的IT更新CAA记录。</i></td>
    <td>CAA记录不是最新的。 对于使用Marketo Engage托管的SSL证书的使用者，CAA记录需要更新为Marketo供应商推荐的证书。 请联系您的IT部门以更新CAA记录。 有关其他详细信息，请参阅<a href="https://nation.marketo.com/t5/product-blogs/changes-to-marketo-engage-secured-domains-platform/ba-p/329305#M2246">此页面</a>。</td>
  </tr>
  <tr>
    <td><i>已颁发SSL证书。</i></td>
    <td>此自定义域已存在SSL证书。 除非证书已过期或需要重新颁发，否则无需执行进一步操作。</td>
  </tr>
  <tr>
    <td><i>未找到默认域。 请联系支持人员以获取帮助。</i></td>
    <td>尝试查找默认域时出现问题。 联系支持部门进行调查。</td>
  </tr>
  <tr>
    <td><i>创建域时遇到意外错误。 请联系支持人员以获取帮助。</i></td>
    <td>发生意外错误。 收集日志和错误详细信息，并将问题上报给<a href="https://experienceleague.adobe.com/support/v2/?lang=zh-Hans" target="_blank">Marketo支持</a>。</td>
  </tr>
</tbody></table>

## 注意事项 {#things-to-note}

* 将域的&#x200B;**DNS映射到Marketo Engage**：在UI中添加域之前，必须[将CNAME映射到Marketo提供的域](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/getting-started/initial-setup/setup-steps#customize-your-landing-page-urls-with-a-cname){target="_blank"}。

* **自定义SSL**：如果您需要自定义SSL，请提交[支持票证](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。 请勿使用自助复选框来创建SSL。

* **预先存在的SSL**：在添加域时，系统会检查预先存在的SSL，这些SSL可能是以前手动创建的。 如果遇到此验证，请在不选择SSL创建的情况下创建域，并联系[支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}以连接它们。

* **删除域**：自动删除域&#x200B;**不会**&#x200B;删除SSL证书。 此护栏可防止导致网站没有SSL证书的用户错误。 如果您确实要删除SSL证书，请[联系支持人员](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。

* 如果您添加的域被列为CNAME以外的任何域，则添加更多品牌跟踪域的功能将被锁定。 您需要编辑任何现有域并确保它是CNAME记录而不是（例如）A记录。 “添加”按钮仅动态检查CNAME。

>[!MORELIKETHIS]
>
>[编辑您的默认品牌策略域](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"}
