---
unique-page-id: 45417125
description: 了解如何为非本机Salesforce集成配置Sales Insight。 在Marketo通过自定义同步连接到Salesforce时设置MSI。
title: 非本机[!DNL Salesforce]集成的[!DNL Sales Insight]
exl-id: a771ecdf-c610-44e4-9e93-7fdcc9d79f4b
feature: Marketo Sales Insights
TQID: 'https://experienceleague.adobe.com/RoXhGAxqBvub-s-QWYh3Vw0oy-WEv-MCoUL8QyI3otY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: 62f69a42-2389-532a-9af6-0e08fdaa397f
    internal-label: Marketo Sales Insights
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1478'
ht-degree: 1%
---
# 非本机[!DNL Salesforce]集成的[!DNL Sales Insight] {#sales-insight-for-non-native-salesforce-integrations}

如果您的Adobe Marketo Engage帐户通过自定义或非本机集成连接到[!DNL Salesforce]，请使用本文配置[!DNL Sales Insight]。

>[!PREREQUISITES]
>
>* 在开始设置MSI之前，已为您的Marketo实例启用“MSI非本地”功能。 如果不是，并且您已经购买该功能，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。 如果您尚未购买此功能，请联系Adobe客户团队（您的客户经理）。
>* 设置了[MSI包](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}的Salesforce帐户。
>* Marketo REST API [已成功设置](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/rest-api){target="_blank"}。 公开的CRUD API将是执行非本机同步的基础。
>* 阅读[这篇博客文章](https://developers.marketo.com/blog/create-and-associate-leads-companies-and-opportunities-with-the-marketo-rest-api/){target="_blank"}以了解对象和关系。
>* 设置[!DNL Salesforce]对象以显示18个字符不区分大小写的全局唯一标识符，而不是15个字符区分大小写的全局唯一标识符。

>[!NOTE]
>
>Marketo MSI管理面板中的REST API配置无法用于非本机同步。

## 要成功实现MSI的非本机同步，需要满足以下条件 {#successful-non-native-sync-for-msi-requires-the-following}

1. 将[!DNL Salesforce]销售用户同步到Marketo。

   [!DNL Salesforce]销售用户是拥有[!DNL Salesforce]中的潜在客户/联系人的外部用户。 需要为[!DNL Salesforce]销售用户更新Marketo销售人员。 *externalSalesPersonId*&#x200B;字段必须用于更新销售人员。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo销售人员字段</strong></td>
        <td><strong><span class="dnl">Salesforce</span>销售用户字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td><span class="dnl">Salesforce</span>销售用户不区分大小写的全局唯一标识符</td>
      <td><p>向外部<span class="dnl">Salesforce</span>销售用户对象标识Marketo销售人员记录。</p><p>要求先同步销售人员，然后再同步其他对象，以便创建正确的关系。</p></td>
     </tr>
    </tbody>
   </table>

   * 销售人员的API文档： [https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/sales-persons](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/sales-persons){target="_blank"}
   * 同步销售人员的API文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Sales-Persons/operation/syncSalesPersonsUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Sales-Persons/operation/syncSalesPersonsUsingPOST){target="_blank"}

1. 将[!DNL Salesforce]帐户同步到Marketo。

   需要为[!DNL Salesforce]帐户更新插入一个Marketo公司。 *externalCompanyId*&#x200B;和&#x200B;*externalSalesPersonId*&#x200B;字段强制用于公司的更新插入。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo公司字段</strong></td>
        <td><strong><span class="dnl">Salesforce</span>帐户字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td><span class="dnl">Salesforce</span>帐户不区分大小写的全局唯一标识符</td>
        <td>向外部<span class="dnl">Salesforce</span>帐户对象标识Marketo公司记录。</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td><span class="dnl">Salesforce</span>销售用户不区分大小写的全局唯一标识符</td>
        <td>向作为帐户所有者的外部<span class="dnl">Salesforce</span>销售用户对象标识Marketo公司记录。<br><br>在Marketo中还用于将公司关联到拥有公司记录的销售人员。 要求在设置此字段之前先同步销售人员。</td>
     </tr>
    </tbody>
   </table>

   * 公司的API文档： [https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/companies](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/companies){target="_blank"}
   * 同步公司的API文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Companies/operation/syncCompaniesUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Companies/operation/syncCompaniesUsingPOST){target="_blank"}

1. 将[!DNL Salesforce]潜在客户/联系人同步到Marketo。

   您需要为[!DNL Salesforce]潜在客户/联系人更新插入Marketo潜在客户。 *externalPersonId*、*externalSalesPersonId*&#x200B;和&#x200B;*externalCompanyId*&#x200B;字段强制用于潜在客户的上行插入。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo潜在客户字段</strong></td>
        <td><strong><span class="dnl">Salesforce</span>潜在客户/联系人字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>externalPersonId</td>
        <td><span class="dnl">Salesforce</span>潜在客户/联系人不区分大小写的全局唯一标识符</td>
        <td>将Marketo潜在客户记录标识到外部<span class="dnl">Salesforce</span>潜在客户/联系人对象。<br><br>这是为MSI非本机引入的新字段。</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td><span class="dnl">Salesforce</span>销售用户不区分大小写的全局唯一标识符</td>
        <td>标识拥有此潜在客户/联系人的外部<span class="dnl">Salesforce</span>销售用户对象。<br><br>还将此潜在客户与Marketo中的销售人员相关联。 要求首先正确同步销售人员。</td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td><span class="dnl">Salesforce</span>帐户不区分大小写的全局唯一标识符</td>
        <td>标识潜在客户/联系人所属的外部<span class="dnl">Salesforce</span>帐户对象。<br><br>还将潜在客户记录关联到Marketo中的公司。 要求首先正确同步Salesforce帐户。</td>
     </tr>
    </tbody>
   </table>

   * 潜在客户的API文档： [https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/leads](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/leads)
   * 用于同步潜在客户的API文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/syncLeadUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/syncLeadUsingPOST)

1. 将[!DNL Salesforce]机会同步到Marketo。

   您需要为[!DNL Salesforce]机会更新插入Marketo Opportunity。 *externalOpportunityId*、*externalCompanyId*&#x200B;和&#x200B;*externalSalesPersonId*&#x200B;字段必须用于更新该机会。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo机会对象字段</strong></td>
        <td><strong><span class="dnl">Salesforce</span>机会对象字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>externalOpportunityId</td>
      <td>Salesforce潜在客户/联系人不区分大小写的全局唯一标识符</td>
      <td>向外部Marketo Opportunity对象标识Salesforce Opportunity记录。</td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td><span class="dnl">Salesforce</span>帐户不区分大小写的全局唯一标识符</td>
        <td>标识此机会所属的外部<span class="dnl">Salesforce</span>帐户对象。 <br><br>要求首先正确同步<span class="dnl">Salesforce</span>帐户。</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td><span class="dnl">Salesforce</span>销售用户不区分大小写的全局唯一标识符</td>
        <td>标识拥有此Opportunity的外部<span class="dnl">Salesforce</span>销售用户对象。 </td>
     </tr>
    </tbody>
   </table>

   * 机会的API文档： [https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/opportunities](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/opportunities){target="_blank"}
   * 同步机会的API文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST){target="_blank"}

1. 将[!DNL Salesforce]联系人角色同步到Marketo。

   随后，可以通过Marketo Opportunity Role同步[!DNL Salesforce]机会的[!DNL Salesforce]联系人角色。 机会角色记录授权&#x200B;*externalOpportunityId*、*role*&#x200B;和&#x200B;*leadId*&#x200B;字段。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo机会角色字段</strong></td>
      <td><strong>Salesforce联系人角色字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>externalOpportunityId</td>
        <td><span class="dnl">Salesforce</span>机会不区分大小写的全局唯一标识符</td>
        <td>向外部<span class="dnl">Salesforce</span>机会对象标识Marketo机会角色。<br><br>要求首先正确同步<span class="dnl">Salesforce</span>机会。</td>
     </tr>
     <tr>
      <td>leadId</td>
      <td>不适用，这将是Marketo潜在客户ID</td>
        <td>这将是已同步的<span class="dnl">Salesforce</span>联系人的Marketo潜在客户ID。<br><br>一旦联系人在Marketo中同步，您就可以使用<span class="dnl">Salesforce</span>不区分大小写的全局唯一标识符作为externalPersonId，并使用Marketo REST API查询Marketo潜在客户。</td>
     </tr>
     <tr>
      <td>角色</td>
        <td><span class="dnl">Salesforce</span>联系人的“角色”字段</td>
      <td>描述此机会的联系人的角色。</td>
     </tr>
    </tbody>
   </table>

   * 机会的API文档： [https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/opportunities](https://experienceleague.adobe.com/zh-hans/docs/marketo-developer/marketo/rest/lead-database/opportunities){target="_blank"}
   * 同步机会的API文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST){target="_blank"}

1. 将上一个有趣时刻/MSI评分字段同步到SFDC。

   将[!DNL Salesforce]对象正确同步到Marketo后，您就可以利用MSI功能。 MSI最后一个有趣时刻/评分字段将在潜在客户的REST API中公开。 这些字段由MSI计算并且是只读的。

   Marketo潜在客户的“上一个有趣时刻/得分”字段需要使用REST API潜在客户端点定期同步到[!DNL Salesforce]。 使用&#x200B;*externalPersonId*&#x200B;作为filterType，并将[!DNL Salesforce]潜在客户GUID作为filterValue传递，查询此Marketo潜在客户的端点。

   | GET /rest/v1/leads.json?filterType=externalPersonId&amp;filterValues=salesforceLeadId1,salesforceLeadId2 |
   |---|

   然后，您可以使用这些字段的值同步到[!DNL Salesforce]潜在客户/联系人对象。

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo潜在客户字段</strong></td>
        <td><strong><span class="dnl">Salesforce</span>潜在客户/联系人字段</strong></td>
      <td><strong>描述</strong></td>
     </tr>
     <tr>
      <td>msiLastInterestedMomentType</td>
      <td>标签：上一个有趣的时刻类型<br>名称：Last_Interested_Moment_Type__c</td>
      <td>潜在客户最后一个有趣时刻的类型</td>
     </tr>
     <tr>
      <td>msiLastInterestedMomentDate</td>
      <td><p>标签：上一个有趣的时刻日期</p><p>名称：Last_Interested_Moment_Date__c</p></td>
      <td>潜在客户最后一个有趣时刻的日期</td>
     </tr>
     <tr>
      <td>msiLastInterestedMomentDesc</td>
      <td><p>标签：上一个有趣时刻描述</p><p>名称：Last_Interested_Moment_Desc__c</p></td>
      <td>商机最后有趣时刻的描述</td>
     </tr>
     <tr>
      <td>msiLastInterestedMomentSource</td>
      <td><p>标签：Source上一个有趣的时刻</p><p>名称：Last_Interested_Moment___c</p></td>
      <td>Lead最后一个有趣时刻的Source</td>
     </tr>
     <tr>
      <td>优先级</td>
      <td><p>标签：参与度</p><p>名称： Priority__c</p></td>
      <td>商机的优先级</td>
     </tr>
     <tr>
      <td>相对紧迫性</td>
      <td><p>标签：相对紧急值</p><p>名称：Urgency_Value__c</p></td>
      <td>潜在客户的相对紧迫性</td>
     </tr>
     <tr>
      <td>相对评分</td>
      <td><p>标签：相对评分值</p><p>名称：Relative_Score_Value__c</p></td>
      <td>商机的相对评分</td>
     </tr>
    </tbody>
   </table>

   潜在客户REST API的文档： [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/getLeadByIdUsingGET](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/getLeadByIdUsingGET){target="_blank"}。

   正确使用外部字段是成功进行非本机同步的关键。 如果您未能在某些视图中查看数据，则可能是因为某个字段未正确同步。 例如，如果在查看“帐户”下的MSI构件时，没有显示商机的活动和有趣的时刻，则可能是商机的公司或帐户未正确同步。 在指定外部字段时对此潜在客户执行GET请求将帮助您验证该潜在客户是否正确同步。 此外，Marketo中外部销售人员的电子邮件必须与Salesforce中该用户的电子邮件匹配。 如果电子邮件不匹配，数据可能不会显示在Salesforce的Marketo选项卡中。
