---
title: 담당자별 이메일 콘텐츠 개인화
description: Marketo Optimizer의 콘텐츠 Personalization 스킬을 사용하여 이메일을 사용자 기반의 데이터 정보 변형으로 전환합니다. 이메일을 개인화하거나 분석합니다.
TQID: 'https://experienceleague.adobe.com/9fa1wfsHH6h46jJ-slLxMpB6fud1VHgmiWxbao-bWvo'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 1650dadf-b034-5ac9-a309-77ad1e2f5035
    internal-label: Chat Interface
  - id: 46e599c6-e20f-5f67-9824-93415016f66b
    internal-label: Audiences
  - id: 64b90904-e4f0-5c1b-a871-8c6a40b204a1
    internal-label: Journeys
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2c26dd06e5aad24308b3220ab2e276fbe8773730
workflow-type: tm+mt
source-wordcount: '1440'
ht-degree: 0%
---

# 담당자별 이메일 콘텐츠 개인화

_콘텐츠 Personalization_ 스킬은 전자 메일을 사용자 기반의 데이터 정보에 기반한 변형으로 전환하므로 각 대상자에 대해 별도의 전자 메일을 만들 필요가 없습니다. 이 스킬은 이벤트 후 메시지를 한 개 보내는 대신 대상을 [파생 사용자](../audiences/personas.md) 집단으로 확인하고 통찰력을 노출하며 개인화된 변형을 생성합니다. 모든 변형은 단일 이메일 내에 조건부 콘텐츠로 저장되므로 여정이 보낼 때 각 사용자는 자신의 성향과 일치하는 버전을 자동으로 수신하게 됩니다.

* **스킬** - `content-personalization`
* **호출** - [채팅 인터페이스](./chat-interface.md)에서 새 전자 메일의 대상 대상을 설명하거나 _프로그램 트리의 초안 [전자 메일](../marketing/email-channel.md#personalize-analyze)의 자세히_ 메뉴에서 **[!UICONTROL 전자 메일 개인화]** 또는 **[!UICONTROL 전자 메일 분석]**&#x200B;을(를) 선택하십시오.
* **읽기/쓰기 대상** - [!DNL Marketo Optimizer]

## 주요 개념 {#key-concepts}

| 용어 | 정의 |
| --- | --- |
| **성향 집단** | _CXO/EVP_ 또는 _개인 참가자_&#x200B;와 같이 [파생된 성향](../audiences/personas.md)을 공유하는 사람들의 그룹입니다. |
| **세그먼트** | 성향, 업계 또는 참여 계층과 같은 모든 기준으로 정의되는 사용자 그룹입니다. 성향 집단은 특별히 공유된 파생 성향에 의해 정의된 세그먼트입니다. |
| **대상 그룹** | 자연어로 설명하는 대상자입니다. 이 기술은 성향 집단에 맞게 배정됩니다. |
| **Insight** | 사용자 집단에서 가장 잘 실행되는 메시지, 위치 지정 또는 색조에 대한 데이터 기반 검색 결과로, 사용자 데이터를 기반으로 도출됩니다. |
| **변형** | 개인화하기 위해 선택한 이메일 섹션의 개인화된 버전으로, 한 개인 사용자 집단에 대해 생성됩니다. |
| **AI 개인 맞춤화된 전자 메일** | 모든 변형을 [조건부 콘텐츠](../content/conditional-content.md) 블록으로 번들로 제공하는 저장된 단일 전자 메일입니다. |
| **전자 메일 감사** | 각 타겟 그룹 세그먼트에 대한 기존 이메일을 검토하여 개인화하기 전에 모든 개인에게 어떤 반향을 일으키고 무엇을 개선해야 하는지 보여 줍니다. |

## 필요 조건 {#prerequisites}

* [!DNL CX Coworker]이(가) 활성화된 [!DNL Marketo Optimizer]에 대한 액세스
* [파생 가상 사용자](../audiences/personas.md)이(가) 데이터에서 확인되었습니다. 이 기술은 이러한 분류에 따라 성향 집단을 구축합니다. 사용자 정의 사용자 지원은 향후 릴리스에서 제공될 예정입니다.
* 인사이트를 위한 충분한 내역 데이터. 성향 집단에 대한 통찰력을 사용할 수 없는 경우 이 기술은 데이터가 부족하며 해당 성향에 대한 일반적인 모범 사례로 후퇴함을 알려줍니다.
* 프로그램의 [이메일 템플릿](../content/templates.md) 또는 기존 초안 [이메일](../marketing/email-channel.md).
* 개인화된 전자 메일을 전달하는 데 사용되는 _전자 메일 보내기_ 작업 노드가 포함된 [개인 여정](../marketing/person-journeys.md).

## 템플릿에서 이메일 만들기 및 개인화 {#create-personalize-from-template}

이 흐름은 새 이메일을 작성하고 동일한 대화에서 개인화합니다.

1. [!DNL Coworker] 채팅 인터페이스에서 **`/content-personalization` 스킬 호출**.

1. **콘텐츠를 제공합니다.**

   컨텐츠 개요를 업로드하거나 원하는 컨텐츠를 자연어로 설명합니다.

1. [템플릿](../content/templates.md) 라이브러리에서 **템플릿을 선택**&#x200B;합니다.

1. **초안을 검토합니다.**

   [!DNL Coworker]이(가) 콘텐츠를 템플릿에 매핑하고 초안 전자 메일을 만듭니다. 기본 텍스트 편집 내용을 인라인으로 만들 수 있습니다.

   >[!WARNING]
   >
   >작성 중에는 기본적인 텍스트 편집 내용만 인라인으로 사용할 수 있습니다. 고급 편집 기능을 사용하려면 전자 메일을 저장하고 [시각적 디자인 공간](../content/email-authoring.md)에서 여세요.

1. **대상 그룹을 설명하십시오**.

1. **확인된 사용자 집단을 검토하십시오**.

   [!DNL Coworker]이(가) 데이터를 검사하고 설명과 일치하는 사용자 집단을 각각에 대한 카운트와 함께 반환합니다. 대상 그룹 설명을 수정하고 필요한 경우 다시 시도하십시오.

1. **대상 그룹을 확인**&#x200B;합니다.

   [!DNL Coworker]은(는) 확인된 각 성향 집단에 대한 인사이트를 검색합니다.

1. **개인화할 섹션 선택**(예: 제목 줄 또는 본문 섹션) 및 생성된 변형을 검토합니다.

   적절하지 않은 경우 변형을 재생성합니다. 성향 집단의 수는 고정되어 있지 않습니다. 대상 그룹 및 데이터에 따라 다릅니다.

1. **전자 메일을 저장**&#x200B;합니다.

   모든 변형은 별도의 이메일이 아닌 하나의 AI 개인화된 이메일에 저장됩니다.

<!-- screenshot: Coworker chat panel showing the resolved persona cohorts with counts, and the "Personalized variants" review grid -->

## 기존 이메일 분석 {#analyze-existing-email}

_분석_ 도구는 초안 이메일에만 사용할 수 있습니다. 이메일이 게시된 후에는 변경할 수 없습니다. 프로그램 트리에서 _자세히_ 아이콘(**...**)을 클릭합니다. 초안 [전자 메일](../marketing/email-channel.md#manage-emails) 옆에 있는 **[!UICONTROL 전자 메일 분석]**&#x200B;을 선택하세요.

![프로그램 트리 전자 메일 추가 메뉴](../marketing/assets/email-tree-more-menu.png){width="400"}

전자 메일 감사를 실행하려면

1. **개인화할 대상 그룹을 설명하세요**(사용자 지정).

   예를 들어 _마케팅 역할을 하는 직원_ 또는 _리더십 기능을 하는 직원_&#x200B;입니다.

1. **전자 메일 감사를 검토합니다.**

   [!DNL Coworker]이(가) 사용자의 설명을 성향 세그먼트로 확인하고 각 세그먼트를 나열하는 **전자 메일 감사** 카드를 표시한 다음 각 세그먼트에 대해 전자 메일을 검토하여 공감과 개선 사항을 강조 표시합니다.

1. [!DNL Coworker]이(가) **[!UICONTROL 섹션별 감사 보기]** 및 **[!UICONTROL 이 전자 메일 개인화]**&#x200B;를 포함하여 다음에 수행할 작업을 묻습니다.

1. **[!UICONTROL 섹션별 감사 보기]**&#x200B;를 선택하여 사용자 선택기와 각 섹션에 대한 특정 권장 사항이 있는 **_전자 메일 분석_** 보기를 엽니다.

   각 섹션에는 권장되는 변경 사항의 수가 표시되며, 각 성향에는 `4 recommendations for SVP/VP`과(와) 같은 권장 사항 수가 표시됩니다. 채팅에 _개인화_&#x200B;를 입력하여 권장 사항을 직접 적용할 수도 있습니다.

1. 감사에서 **[!UICONTROL 이 전자 메일 개인화]**&#x200B;를 선택하여 인사이트를 적용하고 변형을 생성합니다.

   [_기존 전자 메일 개인화_](#personalize-existing-email) 섹션을 참조하세요.

<!-- screenshot: Email analysis view with persona selector, per-section "N changes" badges, and "what needs work" recommendations -->

## 기존 이메일 개인화 {#personalize-existing-email}

프로그램 트리에서 초안 전자 메일의 _자세히_ 메뉴에서 **[!UICONTROL 전자 메일 개인화]**&#x200B;를 선택하거나 [전자 메일 감사](#analyze-existing-email)를 선택하여 이미 만든 전자 메일을 개인화합니다.

1. **확인된 사용자 집단을 검토합니다.**

   [!DNL Coworker]이(가) 데이터를 검사하고 설명과 일치하는 사용자 집단을 각각에 대한 카운트와 함께 반환합니다. 대상 그룹 설명을 수정하고 필요한 경우 다시 시도하십시오.

   전자 메일 감사를 통해 이 단계에 도달한 경우 [!DNL Coworker]은(는) 감사 인사이트에서 직접 계속됩니다.

1. 전자 메일 미리 보기에서 제목란 및 특정 콘텐츠 섹션과 같은 **개인화할 섹션을 선택**&#x200B;한 다음 확인합니다.

1. **생성된 변형을 검토합니다.**

   변형은 또한 의료 서비스 대 금융 서비스의 CXO와 같이 산업별로 다를 수 있다. [!DNL Coworker]은(는) 제목 줄, 제목, 본문 및 **[!UICONTROL 미리 보기]** 옵션이 있는 **[!UICONTROL 개인화된 변형]** 표, 성향 집단에 대해 하나의 카드를 제공합니다.

   카드에서 _정보_ 아이콘을 선택하여 해당 변형에 대한 insight(해당 변형의 기반 담당자와 해당 변형에 대해 알려 준 참여 insight)를 확인하고 필요한 경우 변형을 다시 생성합니다.

   담당자별로 격자를 필터링할 수 있습니다.

1. **집합을 저장합니다.**

   **[!UICONTROL 저장]**&#x200B;을 클릭하고 확인하십시오. [!DNL Coworker]은(는) 전자 메일을 이제 AI 라이브러리에서 사용할 수 있는지 확인한 다음 변경 사항을 원래 전자 메일에도 적용할지 여부를 묻습니다. 원본 전자 메일도 이에 맞게 업데이트됩니다.

<!-- screenshot: "Personalized variants" grid showing persona cards with subject, headline, body, Preview, and the info-icon insight tooltip -->

## 여정에 저장된 출력 및 사용 {#saved-output}

어떤 흐름에서 시작하든 개인화는 AI 라이브러리에 저장된 단일 _AI 개인화된 이메일_&#x200B;을 생성합니다. 전자 메일에 담당자별로 입력된 [조건부 콘텐츠](../content/conditional-content.md) 블록이 포함되어 있습니다. 섹션을 편집하려면 [시각적 디자인 공간](../content/email-authoring.md)에서 열고 각 사용자 지정 블록이 어떻게 확인되는지 미리 보려면 **[!UICONTROL 콘텐츠 시뮬레이션]**&#x200B;을 사용하십시오.

시스템은 프로그램 트리의 이메일과 다르게 AI 개인화된 이메일을 여정에 추가합니다. _전자 메일 보내기_ 여정 내의 AI 라이브러리에서 선택하고 채널 구성을 설정한 다음 노드를 게시하면 게시됩니다.

1. 여정 캔버스에서 [_작업 수행_ 노드](../marketing/action-nodes.md#add-an-action-node)을(를) 선택하거나 추가하고 **[!UICONTROL 작업 선택]**&#x200B;을(를) **[!UICONTROL 전자 메일 보내기]**(으)로 설정합니다.

1. _[!UICONTROL 이메일 소스]_&#x200B;에서 **[!UICONTROL AI 개인 설정 이메일 사용]**&#x200B;을 선택한 다음 **[!UICONTROL 이메일 선택]**&#x200B;을 클릭합니다.

   ![조치 취하기 - 전자 메일 보내기 - AI 개인화 전자 메일 사용](../marketing/assets/person-action-node-email-source-personalized.png){width="450"}

1. _[!UICONTROL AI 생성 전자 메일 선택]_ 대화 상자에서 원하는 전자 메일의 확인란을 선택하고 **[!UICONTROL 선택]**&#x200B;을 클릭합니다.

   대화 상자에 AI 라이브러리에 저장된 이메일이 나열됩니다.

   ![AI가 생성한 전자 메일 대화 상자 선택](../marketing/assets/person-action-node-email-select-ai-generated.png){width="450" zoomable="yes"}

1. 노드 속성에서 **[!UICONTROL 전자 메일 편집]**&#x200B;을 클릭합니다.

   이제 노드에 이메일 이름이 표시되며, 아직 게시되지 않았으므로 빨간 아이콘으로 프로그램 트리의 여정 아래에 이메일이 표시됩니다.

1. **[!UICONTROL 작업]** 탭에서 **[!UICONTROL 전자 메일 채널 구성]**&#x200B;을 선택합니다.

   이 구성은 여정을 게시하기 전에 필요합니다.

   프로그램 트리의 여정 아래에 전자 메일 채널 구성과 게시되지 않은 전자 메일이 있는 ![작업 탭](../marketing/assets/person-action-node-email-ai-channel-configuration.png){width="700" zoomable="yes"}

1. 여정으로 돌아가서 [게시](../marketing/person-journeys.md#publish)합니다.

여정이 게시되면 AI 개인화된 이메일이 함께 게시되며 프로그램 트리의 여정 아래에 있는 해당 아이콘이 빨간색에서 녹색으로 변경됩니다. 아이콘이 즉시 변경되지 않으면 프로그램 트리를 새로 고칩니다.

![여정 게시 후 녹색 전자 메일 아이콘 표시](../marketing/assets/person-action-node-email-ai-published.png){width="350"}

## 런타임 동작 {#run-time-behavior}

대상자당 하나의 변형이 아닌 여정에서 단일 AI 개인화된 이메일을 선택합니다. 여정이 실행되면 이메일은 각 수신자의 성향과 일치하는 변형으로 자동 확인됩니다. 수신자별로 변형을 선택하지 않습니다.

## 제한 사항 {#limitations}

| 제한 사항 | 세부 정보 |
| --- | --- |
| **사용자 지정 가상 사용자** | 아직 지원되지 않습니다. 이 기술은 기본 [파생된 가상 사용자](../audiences/personas.md)에서만 가상 사용자 집단을 분류합니다. |
| **인사이트에 필요한 데이터가 충분하지 않음** | 데이터가 성향 집단에 대한 insight을 지원하지 않는 경우 이 기술은 이 사항을 기술하고 해당 성향 모범 사례로 돌아갑니다. |
| 작성 중 **인라인 편집** | [템플릿에서 전자 메일을 만들고 개인화](#create-personalize-from-template)할 때 인라인으로 기본 텍스트 편집 기능만 사용할 수 있습니다. 고급 편집 기능을 사용하려면 [시각적 디자인 공간](../content/email-authoring.md)이 필요합니다. |
| **시작 지점 필요** | 이메일을 개인화하려면 프로그램에 템플릿 또는 기존 초안 이메일이 필요합니다. |
