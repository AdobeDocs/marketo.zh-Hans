---
description: 了解AWS迁移如何影响您的Marketo Engage订阅，包括计划、预期的服务影响以及建议的准备步骤。
title: AWS迁移
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# AWS迁移 {#aws-migration}

在接下来的几个月中，所有Marketo Engage订阅都将从专用数据中心迁移到AWS公共云，以提高可靠性、可扩展性和速度。

您将在[迁移](#identify)前约30天收到电子邮件以及应用程序内通知。 使用本指南进行准备。

## 建议的操作 {#actions}

在迁移期间，所有Marketo Engage服务将不可用。 我们建议您采取以下步骤来减轻对您的业务产生的任何影响。

* **避免创建或更新潜在客户/人员**，或避免运行修改人员记录的进程。

* **不触发后续流程**，因为所有计划的营销活动都将暂停。

* **暂时禁用向Marketo Engage发送数据或从中接收数据的任何集成**。

* **避免运行**&#x200B;数据导入或导出，或任何主要的潜在客户/人员生成营销活动。

* **查看和更新IP允许列表**&#x200B;的登录、API访问、电子邮件发送、Web跟踪和集成（如CRM同步和Webhook）。

* **添加新IP地址**&#x200B;并保留您当前的IP不变。 有关要添加的IP地址，请参阅下面[&#128279;](#ip-addresses)的表。

## 预期的服务影响 {#impacts}

您无需对以下影响执行任何操作。

* **CRM集成和LaunchPoint服务**&#x200B;将被禁用，但以后应自动恢复。
* **登陆页面、表单和数据收集**&#x200B;将不可用，并且将显示维护消息（请参阅下文）。

  ![客户在停机期间访问您的Marketo Engage登陆页面时看到的消息](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>如果您使用[外部表单](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"}，并且希望避免丢失在Marketo Engage在迁移期间不可用时收集的表单提交数据，请提前联系[Adobe支持](https://experienceleague.adobe.com/zh-hans/support){target="_blank"} **至少两个工作日**，并提供表单ID和您的订阅Munchkin ID。

## 识别您的数据中心/面板 {#identify}

在查看下面的计划之前，[了解如何识别](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"}您的订阅所在的数据中心和面板/服务器。

## 计划 {#schedule}

新日期和数据中心/面板信息会定期添加或更改，因此请监视此计划以获取更新。 没有选择退出或请求将您的迁移移至其他日期的选项。

如果由于某种原因迁移不成功，您将收到通知，并且Adobe将重新安排迁移。

+++2026年时间表

### 2026 年 7 月 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2026年7月8日</td>
   <td>AB69<br>
   AB64</td>
   <td>下午5点（太平洋夏令时间）<br>
   下午6点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月9日</td>
   <td>AB70</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月11日</td>
   <td>AB46</td>
   <td>上午10:00（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月13日</td>
   <td>NLD101</td>
   <td>上午10:00（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月15日</td>
   <td>NLD102<br>
   NLD104</td>
   <td>上午10:00（太平洋夏令时间）<br>
   上午11:00（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月17日</td>
   <td>NLD103<br>
   NLD105</td>
   <td>上午10:00（太平洋夏令时间）<br>
   上午11:00（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月21日</td>
   <td>AB54</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月23日</td>
   <td>AB48</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月31日</td>
   <td>AB43</td>
   <td>下午3点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 8 月 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2026年8月12日</td>
   <td>AB61<br>
   AB17</td>
   <td>下午3点（太平洋夏令时间）<br>
   下午4点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
  <td>2026年8月13日</td>
   <td>AB68</td>
   <td>下午4点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年8月20日</td>
   <td>AB42</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年8月26日</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td>下午<i>5 PDT</i><br>
   下午6点（太平洋夏令时间）</td>
   <td><i>已延迟（日期待定）</i><br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年8月28日</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>下午3点PDT</i><br>
   下午4点（太平洋夏令时间）</td>
   <td><i>已延迟（日期待定）</i><br>
   已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 9 月 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2026年9月8日</td>
   <td>AB01<br>
   AB02</td>
   <td>下午5点（太平洋夏令时间）<br>
   下午6点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年9月10日</td>
   <td>AB03</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月15日</td>
   <td>AB05</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月17日</td>
   <td>AB07</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月22日</td>
   <td>AB09</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月25日</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td>下午<i>4 PDT</i><br>
   下午5点（太平洋夏令时间）</td>
   <td><i>已延迟（日期待定）</i><br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年9月29日</td>
   <td><i>AB14</i></td>
   <td><i>下午6点（太平洋夏令时间）</i></td>
   <td><i>已延迟（日期待定）</i></td>
  </tr>
  </tbody>
</table>

### 2026 年 10 月 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2026年10月1日</td>
   <td>AB16</td>
   <td>下午6点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年10月9日</td>
   <td>AB19<br>
   AB22</td>
   <td>下午4点（太平洋夏令时间）<br>
   下午5点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年10月16日</td>
   <td>AB23</td>
   <td>下午4点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
   <tr>
   <td>2026年10月21日</td>
   <td>AB38</td>
   <td>下午5点（太平洋夏令时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年10月22日</td>
   <td>AB51<br>
   AB52</td>
   <td>下午5点（太平洋夏令时间）<br>
   下午6点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年10月28日</td>
   <td>AB15<br>
   AB25</td>
   <td>下午5点（太平洋夏令时间）<br>
   下午6点（太平洋夏令时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 11 月 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2026年11月6</td>
   <td>AB18</td>
   <td>下午4点（太平洋标准时间）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年11月18日</td>
   <td><i>西日本航空14</i></td>
   <td><i>下午5点（太平洋标准时间）</i></td>
   <td><i>已延迟（日期待定）</i></td>
  </tr>
  <tr>
   <td>2026年11月20日</td>
   <td>AB44<br>
   SJ38</td>
   <td>下午5点（太平洋标准时间）<br>
   下午6点（太平洋标准时间）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">数据中心/面板</th>
   <th style="width:25%">时间</th>
   <th style="width:25%">状态</th>
  </tr>
  <tr>
   <td>2027年1月14日</td>
   <td>SJ01<br>
   ABQ</td>
   <td>下午4点（太平洋标准时间）<br>
   下午5点（太平洋标准时间）</td>
   <td>按计划进行<br>
   按计划</td>
  </tr>
  <tr>
   <td>2027年1月20日</td>
   <td>AB04<br>
   SJ19</td>
   <td>下午4点（太平洋标准时间）<br>
   下午5点（太平洋标准时间）</td>
   <td>按计划进行<br>
   按计划</td>
  </tr>
  <tr>
   <td>2027年1月22日</td>
   <td>SJ27<br>
   AB21</td>
   <td>下午4点（太平洋标准时间）<br>
   下午5点（太平洋标准时间）</td>
   <td>按计划进行<br>
   按计划</td>
  </tr>
  <tr>
   <td>2027年1月27日</td>
   <td>SJ03<br>
   AB12</td>
   <td>下午4点（太平洋标准时间）<br>
   下午5点（太平洋标准时间）</td>
   <td>按计划进行<br>
   按计划</td>
  </tr>
  <tr>
   <td>2027年1月29日</td>
   <td>SJ39<br>
   SJ29</td>
   <td>下午4点（太平洋标准时间）<br>
   下午5点（太平洋标准时间）</td>
   <td>按计划进行<br>
   按计划</td>
  </tr>
  </tbody>
</table>

## 要添加的IP地址 {#ip-addresses}

如果您的组织使用IP允许列表、防火墙、访问控制列表、安全组，或者使用配置为接受来自Marketo Engage的连接的任何其他服务器或第三方服务，请与您的IT部门合作，为您的数据中心添加下表列出的IP地址。

<table>
<tbody>
<tr>
  <th style="width:25%">数据中心</th>
  <th style="width:75%">IP地址</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## 更新和支持 {#support}

有关最新信息，请将此页加入书签。

有关状态更新，您可以[订阅以在迁移开始和完成时接收这些更新](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"}。 您还可以在迁移时段访问[status.adobe.com](https://status.adobe.com/zh-cn/){target="_blank"}。

如果您有任何问题，请通过Admin Console或[Experience League](https://experienceleague.adobe.com/zh-hans/support){target="_blank"}中的支持门户联系Adobe支持部门。

## 常见问题解答 {#faq}

**数据存储在何处？**

所有Marketo用户数据都存储在Amazon Web Services (AWS)上。 Marketo已将其基础架构从自有物理数据中心迁移到AWS的企业级云平台。

**个人数据具体存储在何处？**

个人数据存储在AWS完全托管的关系数据库服务Amazon Aurora中。 Aurora在AWS地区的三个独立可用区中以六种方式复制数据，以保护个人数据免受硬件故障、存储降级和本地化基础架构事件的影响。

**谁拥有存储环境？**

该存储基础架构由Amazon Web Services (AWS)拥有和运营。 Adobe (Marketo)作为AWS的客户运行，采用共同责任模式：AWS负责基础基础架构的安全性和可用性，而Adobe负责其中运行的数据和应用程序的安全性。

**有关生产、备份/灾难恢复位置和存储技术的完整详细信息是什么？**

Marketo使用Amazon Aurora（完全由AWS管理的云原生关系数据库引擎）作为其主要数据库技术。 Aurora将计算和存储分离，以六种方式在生产区域中的三个可用区之间自动复制数据，并且需要四个拷贝的法定数量来确认任何写入操作。

Aurora还实时执行到Amazon S3的连续、自动备份，从而能够在配置的保留时间范围内随时进行时间点恢复(PITR)。

目前，Marketo的Aurora部署在单个AWS区域内运行，无需跨区域复制。 生产数据保留在指定的区域基础架构中，灾难恢复通过Aurora的多可用区存储冗余和连续备份提供，而不是通过地理故障切换到辅助区域。 随着Marketo的AWS基础设施的成熟，可以进一步评估此情况。

**在停机期间如何处理取消订阅？**

系统仍会收到标准和列表取消订阅（来自电子邮件客户端），并且将在迁移后不久处理它们。

**暂停营销活动是否有其他方法？**

可以。 如果要防止用户前进，但不希望丢失传入数据，请考虑以下选项：

* 添加选择步骤：不要禁用您的营销活动，而要将其保留为活动状态，但在流程的最顶部添加一个[等待流程步骤](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"}或一个立即的“不执行任何操作”步骤。 设置一个[选择规则](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"}，将您的人员引导至此暂停状态，然后在您准备就绪时更新选择规则。
* 从流量中删除：如果人员已进入营销活动，但您需要停止其进度，请使用[从流量中删除](https://experienceleague.adobe.com/zh-hans/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"}操作将其退出，而不永久禁用营销活动的触发器。
* 替代批处理：如果您不需要即时传送或回应，而只想按夜间或计划时间间隔处理人员，请考虑将触发器促销活动转换为批处理促销活动。
