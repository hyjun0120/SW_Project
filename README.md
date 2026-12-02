## 시스템 구성도 (System Architecture)

```mermaid
flowchart LR
    %% 스타일 정의 (메인 컬러: 블루 계열 / 보조: 무채색)
    classDef coreHighlight fill:#E3F2FD,stroke:#1565C0,stroke-width:3px,color:#0D47A1,font-weight:bold
    classDef normalModule fill:#FFFFFF,stroke:#455A64,stroke-width:1.5px,color:#263238
    classDef externalDb fill:#F5F5F5,stroke:#9E9E9E,stroke-width:1px,color:#616161
    classDef boundary fill:none,stroke:#78909C,stroke-width:1.5px,stroke-dasharray: 5 5

    %% 1. 입력 및 엣지 계층 (Input & Edge Layer)
    subgraph L1 ["1. 입력 및 엣지 계층 (Input & Edge Layer)"]
        direction TB
        subgraph EDGE ["온디바이스 엣지 (V2L 스마트 멀티탭)"]
            direction TB
            SENSOR["전류·전력 센서 모듈<br/>(PZEM-004T / ESP32)"]:::normalModule
            RELAY["4채널 SSR 릴레이<br/>(개별 포트 차단기)"]:::normalModule
        end
        
        subgraph EXT ["외부 공공 데이터 (External APIs)"]
            direction TB
            API_CHG["충전소 위치·상태 API<br/>(환경부 무공해차)"]:::externalDb
            API_WTH["기상·외기온도 API<br/>(기상청 단기예보)"]:::externalDb
        end
    end

    %% 2. 처리 및 코어 계층 (Processing & Core Layer - Cloud Server)
    subgraph L2 ["2. 처리 및 코어 계층 (Cloud Server - FastAPI)"]
        direction TB
        BROKER["실시간 메시지 브로커<br/>(MQTT Broker)"]:::normalModule
        
        subgraph CORE_ENGINES ["핵심 지능형 제어 엔진"]
            direction TB
            SHEDDING["우선순위 자동 부하 셰딩 엔진<br/>(Real-time Load Shedding)"]:::coreHighlight
            MARGIN["귀가 가능 배터리 마진 역산기<br/>(Safe-Return Margin Calculator)"]:::coreHighlight
        end

        subgraph AI_SERVICES ["AI 분석 및 플래닝"]
            direction TB
            AI_LOAD["가전 부하 파형 분류 모델<br/>(LightGBM)"]:::normalModule
            LLM_PLAN["캠핑 전력 스케줄러<br/>(LLM + RAG)"]:::normalModule
        end
    end

    %% 3. 저장 및 출력 계층 (Storage & Output Layer)
    subgraph L3 ["3. 저장 및 출력 계층 (Storage & Output Layer)"]
        direction TB
        DB[("시계열 전력·로그 DB<br/>(InfluxDB / PostgreSQL)")]:::externalDb
        UI["사용자 관제 대시보드<br/>(React / Next.js)"]:::normalModule
    end

    %% 경계 스타일 적용
    class EDGE,EXT,L2 boundary

    %% 데이터 흐름 (실선: 실시간/정기 데이터)
    SENSOR -- "전력 계측 데이터 (MQTT)" --> BROKER
    BROKER -- "실시간 스트림" --> SHEDDING
    BROKER -- "파형 시계열 데이터" --> AI_LOAD
    
    API_CHG -- "최단 충전소 거리 (REST)" --> MARGIN
    API_WTH -- "외기온도·전비 보정 (REST)" --> MARGIN

    SHEDDING -- "포트 상태·차단 이력" --> DB
    MARGIN -- "가용 전력량(kWh)" --> DB
    AI_LOAD -- "식별된 가전 라벨" --> DB
    
    SHEDDING -- "과부하 경보 (WebSocket)" --> UI
    MARGIN -- "안전 마진 브리핑 (WebSocket)" --> UI
    AI_LOAD -- "추천 우선순위" --> UI
    LLM_PLAN -- "맞춤형 전력 스케줄 (REST)" --> UI

    %% 제어 및 피드백 루프 (점선: 제어 신호 및 사용자 설정)
    UI -. "포트 우선순위·일정 입력 (REST)" .-> LLM_PLAN
    UI -. "수동 제어·우선순위 설정 (WebSocket)" .-> SHEDDING
    SHEDDING -. "후순위 포트 차단 명령 (MQTT)" .-> RELAY
    MARGIN -. "마진 임계치 도달 차단 (MQTT)" .-> RELAY
    RELAY -. "부하 차단 후 재계측 (피드백 루프)" .-> SENSOR
```
