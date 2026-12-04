---
unique-page-id: 7512524
description: 获取有关智能列表最佳实践的帮助。 使用这些提示构建更快、更准确的列表。
title: 智能列表最佳做法
exl-id: 466de198-1012-4ac3-906c-d41943fe5bc0
feature: Smart Lists
TQID: 'https://experienceleague.adobe.com/Z1k--jj24QHIEThtPbj29i9FBhcEp0Hf9hBeZEgSP3w'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '589'
ht-degree: 1%
---
# 智能列表最佳做法 {#best-practices-for-smart-lists}

智能列表是营销领域功能最强大的查询工具。 他们以神奇的速度轻松找到您要找的人。

为了使其易于使用并优化性能，提供了以下最佳实践。

>[!NOTE]
>
>**每个Marketo Engage用户都不一样。** 数据库越大，处理过程就越多。 存储的活动越多，搜索这些活动所需的时间就越长。
>
>如果您遇到速度变慢的问题，请尝试下面的提示。 如果问题仍然存在，请联系[Marketo支持](https://experienceleague.adobe.com/support/v2/?lang=zh-Hans){target="_blank"}。

1. **限制历史记录 —**&#x200B;历史记录筛选器（也称为活动筛选器）是资源最密集、最耗时的操作之一。 如果必须使用它们，请尝试将日期范围限制在尽可能短的时间，这会减少可搜索的数据集。 此外，日期范围不会取代保留期。 例如：如果您查询的活动具有90天的保留期，并且您选择“过去100天”，则仅返回过去90天的结果。 可以在此处[&#128279;](https://nation.marketo.com/t5/knowledgebase/marketo-activities-data-retention-policy/ta-p/251480){target="_blank"}找到活动保留期。
1. **限制嵌套智能列表 —**&#x200B;创建新智能列表时，请限制使用的“智能列表成员”过滤器的数量。 这称为嵌套智能列表，引用的每个智能列表都将增加处理时间。 请改为引用静态列表或利用[分段](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md){target="_blank"}。
1. **使用正运算符而非负运算符 —**&#x200B;虽然“不”筛选器可用，但它们必须搜索实例中的整个数据集，这可能非常耗时。 积极的“is”过滤器能够利用更有效的搜索算法。
1. **避免“包含” —**&#x200B;如果您只有部分数据，则“开头为”限定符产生的结果将比“包含”快得多。 “是”的运行速度会更快。 请避免将“包含”与多值一起使用；这两种情况结合使用可能会进一步降低营销活动的速度。
1. **单独使用随机样本 —**&#x200B;随机样本是一个特殊的筛选器。 单独使用它可将您的人员列入预先创建的列表。 然后，使用“列表的成员”使您的智能列表变得超快。 随机抽样将&#x200B;**NOT**&#x200B;用于嵌套式智能列表。 如果随机采样过滤器是为“智能列表的成员”过滤器引用的智能列表，则该过滤器将不起作用。
1. **使用非活动筛选器要节俭 —**&#x200B;诸如“未填写表单”之类的筛选器可能非常有用，但需要更大的处理能力。
1. **粘贴多个值时请节俭 —**&#x200B;多选可粘贴数十个或数百个值。 然而，如果放太多了，就会慢慢放慢速度。
1. **添加约束时请节俭 —**&#x200B;这些是规则和相关值的一些细微细节。 添加的约束越多，处理时间越慢。
1. **简化您的营销活动 —** 100多个独立规则显然需要一些时间才能处理。 保持简单，您会注意到速度的提高 — 而且它更易于您理解。
1. **使用电子邮件地址筛选器时，在域名前包含@符号** **-**&#x200B;这使其使用更快的查询。 示例：使用&#x200B;_email contains &#39;somedomain.com_，而不使用&#x200B;_email contains &#39;@somedomain.com&#39;_。 如果您使用带有“包含”的多个电子邮件地址，则所有电子邮件地址都必须以“@”开头。

>[!TIP]
>
>Marketo Engage可以通过多种方式使用，某些技术更适合您和您的业务。 如果您希望获得帮助，以充分利用您的投资，请联系您的Adobe Professional Services销售代表。
