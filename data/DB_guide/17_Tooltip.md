# 17_Tooltip (툴팁)

DB 등록: 3차
담당자: Lani
분류: 03. Component
작업: 2026년 11월 26일 오전 10:34
작업상태: 1차 완료
하위 항목: Marked Tooltip (https://app.notion.com/p/Marked-Tooltip-423159291832801cbec4d6c53d58ee5f?pvs=21), Multi Language Tooltip (https://app.notion.com/p/Multi-Language-Tooltip-423159291832802a9857d16a9d9871d5?pvs=21), Standard Tooltip (https://app.notion.com/p/Standard-Tooltip-41e159291832805096f1f86085da30ca?pvs=21), Label Tooltip (https://app.notion.com/p/Label-Tooltip-41e15929183280d1ba56e3641d6583cf?pvs=21), Meta Tooltip (https://app.notion.com/p/Meta-Tooltip-41e15929183280acb72ad9debe3d3009?pvs=21), Bubble Tooltip (https://app.notion.com/p/Bubble-Tooltip-41e159291832807288ccffed0821dfc7?pvs=21)

# Tooltip (툴팁)

## 0. 메타

### 0.1. 분류

- category: Tooltip
- group: Component

### 0.2. 타입 목록

- Marked Tooltip: 본문 텍스트와 선택적 닫기 아이콘으로 구성된 툴팁
- Multi Language Tooltip: 매뉴얼의 지원 언어 정보를 담는 툴팁
- Standard Tooltip: 제목과 본문 항목을 담는 기본 툴팁
- Label Tooltip: 짧은 본문 텍스트로 구성된 툴팁
- Meta Tooltip: 항목명과 오른쪽 정렬 데이터로 구성된 툴팁
- Bubble Tooltip: 라벨과 보조 설명을 담는 말풍선 툴팁

### 0.3. 검색 키워드

- Marked Tooltip: 요소 설명, 기능 안내
- Multi Language Tooltip: 매뉴얼, 다국어, 다운로드
- Standard Tooltip: 기본 툴팁, Standard A, Standard B, 본문 항목
- Label Tooltip: 텍스트 툴팁, 짧은 안내, 라벨
- Meta Tooltip: 항목별 정보, 금액, 오른쪽 정렬 데이터
- Bubble Tooltip: 말풍선, 보조 설명, 꼬리 위치

---

## 1. 개요

### 1.1. 정의

- Tooltip은 사용자가 요소에 호버하거나 탭할 때 관련 부가 정보를 일시적으로 제공하는 UI 요소입니다.
- 요소의 기능이나 내용을 이해하는 데 필요한 보충 설명을 간결하게 제공합니다.

### 1.2. 적용 상황

- 요소의 기능·동작·내용에 대한 보충 설명이 필요할 때 사용합니다.
- 현재 화면의 맥락을 유지하면서 짧은 안내나 추가 데이터를 확인해야 할 때 사용합니다.
- 매뉴얼을 다운로드하기 전에 지원 언어를 확인해야 할 때 사용합니다.

---

## 2. 사용 규칙 (Usage Rules)

### 2.1. 공통 규칙

- status: MUST
    
    content: 버튼 등 주요 UI 요소와 중요한 콘텐츠를 가리지 않도록 배치합니다.
    
- status: MUST
    
    content: 툴팁을 호출하는 요소(Trigger)를 기준으로 Top-Left, Top-Center, Top-Right, Bottom-Left, Bottom-Center, Bottom-Right 중 하나로 정렬합니다.
    
- status: SHOULD
    
    content: 사용자의 이해를 돕는 짧고 간결한 보조 정보로 구성합니다.
    
- status: AVOID
    
    content: 작업을 완료하는 데 반드시 필요한 정보를 Tooltip에 제공하지 않습니다.
    

### 2.2. 타입 선택 기준

- Marked Tooltip: 요소의 동작이나 내용에 대한 부가 정보를 호버하거나 탭할 때 제공해야 하는 경우 사용합니다.
- Multi Language Tooltip: 매뉴얼 다운로드 시 지원 언어를 안내해야 할 때 사용합니다.
- Standard Tooltip: 제목과 본문을 함께 제공하거나 본문을 항목으로 나누어 설명할 때 사용합니다.
- Label Tooltip: 요소의 의미나 짧은 안내를 간단한 텍스트로 제공할 때 사용합니다.
- Meta Tooltip: 항목별 명칭과 금액 등의 데이터를 함께 확인해야 할 때 사용합니다.
- Bubble Tooltip: 관련 요소를 말풍선으로 가리켜 짧은 안내나 보충 설명을 제공할 때 사용합니다.

### 2.3. 타입별 사용 규칙

#### 2.3.1. Type: Marked Tooltip

- status: MUST
    
    content: Container, Border, Body Text로 구성합니다.
    
- status: ALLOW
    
    content: Close Icon을 선택적으로 제공합니다.
    
- status: MUST
    
    content: 배경 테마에 따라 Light BG 또는 Dark BG Variant를 사용합니다.
    

#### 2.3.2. Type: Multi Language Tooltip

- status: MUST
    
    content: Container, Border, Body Text로 구성합니다.
    
- status: MUST
    
    content: Body Text에 해당 매뉴얼이 지원하는 언어를 제공합니다.
    
- status: ALLOW
    
    content: Close Icon을 선택적으로 제공합니다.
    

#### 2.3.3. Type: Standard Tooltip

- status: MUST
    
    content: 본문 영역은 Standard A에 Item A, Standard B에 Item B를 사용해 구성합니다.
    
- status: ALLOW
    
    content: Standard A는 Title Text와 Close Icon을 생략할 수 있습니다.
    
- status: ALLOW
    
    content: Standard B는 Title Text, Title Divider, Close Icon을 생략할 수 있습니다.
    
- status: ALLOW
    
    content: Item A와 Item B의 Body Text와 Bullet은 필요한 항목을 선택해 구성할 수 있습니다.
    
- status: ALLOW
    
    content: Standard B의 Container는 default 또는 light_gray 구성을 사용할 수 있습니다.
    

#### 2.3.4. Type: Label Tooltip

- status: MUST
    
    content: Body Text로 간단한 안내 내용을 구성합니다.
    

#### 2.3.5. Type: Meta Tooltip

- status: MUST
    
    content: Right Aligned Data 구성에서 항목명은 왼쪽, 대응하는 데이터는 오른쪽에 정렬합니다.
    
- status: ALLOW
    
    content: Item에 Title Text와 Subtitle Text를 선택적으로 제공합니다.
    
- status: ALLOW
    
    content: 항목명과 데이터는 Default Text·Default Metadata, Primary Text·Primary Metadata, Bold Text·Bold Metadata를 조합해 구성할 수 있습니다.
    
- status: ALLOW
    
    content: Item에 Bullet과 Description Text를 선택적으로 제공합니다.
    

#### 2.3.6. Type: Bubble Tooltip

- status: MUST
    
    content: Label을 기본으로 제공합니다.
    
- status: ALLOW
    
    content: Label 아래에 Description Text를 추가할 수 있습니다.
    
- status: MUST
    
    content: Center, Right, Left는 말풍선 꼬리를 각각 중앙, 오른쪽, 왼쪽에 배치합니다.
    
- status: SHOULD
    
    content: Bubble Tooltip은 Trigger 위쪽에 배치하는 것을 기본으로 합니다.
    
- status: AVOID
    
    content: Bubble Tooltip의 배경, 꼬리, 텍스트 색상을 임의로 변경하는 것을 지양합니다.
    
- status: MUST
    
    content: 모바일에서 Trigger를 기준으로 왼쪽 또는 오른쪽 정렬을 적용할 때는 Tooltip 컨테이너의 가장자리를 Trigger의 같은 쪽 가장자리에 맞춥니다.
    
- status: MUST
    
    content: Bubble Tooltip의 꼬리는 Trigger의 가로 중앙에 맞춥니다.
    

### 2.4. 세부 적용 규칙

#### 2.4.1. 제공 범위

- Marked Tooltip과 Multi Language Tooltip은 Common 구성입니다.
- Standard Tooltip, Label Tooltip, Meta Tooltip, Bubble Tooltip은 SEC 전용(Only_SEC)으로 사용합니다.

#### 2.4.2. 배경 테마별 제공 구성

- Marked Tooltip / Light BG: Default, White.
- Marked Tooltip / Dark BG: Default.
- Multi Language Tooltip / Light BG: Default, White.

### 2.5. 내부 운영 규칙

- status: MUST
    
    content: Trigger와 Tooltip 사이의 간격은 4px로 적용합니다.
    
- status: MUST
    
    content: Standard A, Label Tooltip, Meta Tooltip은 PC와 모바일에서 동일한 기본 사이즈를 사용합니다.
    
- status: MUST
    
    content: Standard B와 Bubble Tooltip은 PC와 모바일을 구분하여 디바이스별 규격을 적용합니다.
    
- status: MUST
    
    content: 모바일에서 Tooltip의 최대 너비는 화면 너비에서 좌우 페이지 여백을 제외한 범위로 제한합니다. 텍스트가 최대 너비를 초과하면 줄바꿈합니다.
    
- status: MUST
    
    content: Tooltip 배치 방향과 관계없이 내부 텍스트는 항상 좌측 정렬을 적용합니다.
    
- status: MUST
    
    content: 모바일에서는 Trigger 위치에 따라 Tooltip의 가로 정렬을 왼쪽 또는 오른쪽으로 선택합니다. 텍스트가 긴 경우 시각적 균형을 고려하여 Tooltip을 화면 중앙에 정렬합니다.