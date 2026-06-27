# Architecture

## Purpose

이 문서는 개인 업무 에이전트 워크플로우를 실제로 가능하게 만들기 위한 초기 아키텍처 뼈대를 정의한다.

핵심 아이디어는 다음과 같다.

- 외부 신호 감지는 프로그래밍 가능한 수집기가 담당한다.
- 수집기는 소스별로 가장 현실적인 방식으로 Teams, Email, Jira 이벤트를 가져온다.
- 가져온 이벤트는 먼저 raw event 파일로 저장한다.
- Hermes Agent Runtime은 raw event 파일과 LLM Wiki를 읽고 의미를 해석한다.
- 판단 결과와 작업 상태는 작업 파일로 관리한다.
- 사용자가 보는 프론트는 Slack을 우선 고려한다.

## Architecture Diagram

이 다이어그램은 실행 순서를 모두 표현하기보다, 주요 저장소와 런타임의 책임 경계를 보여준다. 추가 레퍼런스는 작업 파일 뒤에 순서대로 오는 단계가 아니라, Hermes Agent가 승인 후 맥락 보강이 필요할 때 참조하는 보조 입력이다.

큰 영역은 수집, 원천 저장, 지식과 상태, 에이전트 런타임, 사용자 접점, 산출물로 나눈다.

```mermaid
flowchart TD
    subgraph collect["수집 영역"]
        scheduler["스케줄러<br/>예: 10분마다 실행"]
        teams["Teams 수집기<br/>Playwright"]
        email["Outlook Mail 수집기<br/>AppleScript"]
        jira["Jira 수집기<br/>PAT API"]
        adapters["트리거 어댑터<br/>소스별 이벤트 수집"]
        state["수집 상태 저장소<br/>커서, 중복 방지, 읽음 안전성"]
    end

    subgraph storage["원천 저장"]
        raw["Raw Event Store<br/>원본 이벤트 파일"]
    end

    subgraph knowledge["지식과 상태"]
        wiki["LLM Wiki<br/>도메인 맥락"]
        workfiles["Work File Store<br/>작업 파일"]
        refs["추가 레퍼런스<br/>LGTM, 소스 코드, 문서"]
    end

    subgraph runtime["에이전트 런타임"]
        hermes["Hermes Agent Runtime<br/>요청 여부, 책임, 계획 초안"]
    end

    subgraph interface["사용자 접점"]
        slack["Slack Frontend<br/>사용자 확인과 인터랙션"]
    end

    subgraph outputs["산출물"]
        drafts["외부 행동 초안<br/>회신, 댓글, 업데이트"]
    end

    scheduler --> teams
    scheduler --> email
    scheduler --> jira
    teams --> adapters
    email --> adapters
    jira --> adapters
    adapters <--> state
    adapters --> raw

    raw --> hermes
    wiki --> hermes
    workfiles <--> hermes
    refs -.필요할 때 참조.-> hermes
    hermes <-->|판단 확인과 사용자 지시| slack
    hermes --> drafts
    drafts -.Slack에서 검토.-> slack
```

## Runtime Shape

초기 런타임은 상시 서버보다 주기적으로 깨어나는 작업에 가깝다.

예를 들어 10분에 한 번씩 다음을 수행한다.

1. 스케줄러가 소스별 수집 런타임을 깨운다.
2. Teams, Email, Jira 수집기를 실행한다.
3. 각 소스의 트리거 어댑터를 실행한다.
4. 새 이벤트나 변경 이벤트를 가져온다.
5. 이벤트를 raw event 파일로 저장한다.
6. raw event 파일을 정규화한다.
7. Hermes Agent Runtime의 판단 파이프라인에 넘긴다.

수집 방식은 소스마다 다를 수 있다. Teams는 Playwright로 브라우저 화면을 자동화해서 가져와야 할 수 있고, Outlook Mail은 macOS AppleScript로 브라우저 없이 가져올 수 있다. Jira는 Personal Access Token을 사용해 API로 사용자에게 할당된 티켓이나 관련 이벤트를 가져올 수 있다.

따라서 아키텍처의 중심은 "브라우저 기반 수집"이 아니라 "소스별 수집 어댑터"다. 브라우저 자동화는 여러 수집 방식 중 하나일 뿐이다.

## Trigger Collection

트리거 수집은 LLM이 아니라 프로그래밍 가능한 어댑터가 담당한다.

어댑터의 역할은 의미 판단이 아니라 이벤트 수집이다.

예시는 다음과 같다.

- Jira에서 사용자에게 할당된 티켓 변화 수집
- Jira에서 사용자의 확인이 필요한 댓글이나 상태 변화 수집
- Email에서 새 메일, 읽지 않은 메일, 답장이 필요한 가능성이 있는 메일 수집
- Teams에서 멘션, 관련 채널 메시지, 담당 도메인 키워드가 포함된 메시지 수집

초기 수집 방식 예시는 다음과 같다.

- Teams: Playwright 기반 브라우저 자동화
- Outlook Mail: macOS AppleScript 기반 수집
- Jira: Personal Access Token 기반 API 수집

어댑터는 가능한 한 원문과 출처를 보존한다. 의미 판단을 너무 많이 하지 않고, LLM이 나중에 해석할 수 있는 재료를 남기는 것이 중요하다.

## Collection State and Read Safety

수집 어댑터는 외부 시스템의 읽음 상태와 에이전트 내부의 처리 상태를 분리해야 한다.

특히 Teams는 메시지를 확인하는 행위가 읽음 처리에 영향을 줄 수 있다. 에이전트가 10분마다 Teams 메시지를 열어보면서 사용자의 읽음/읽지 않음 구분을 망가뜨리면 안 된다.

Teams 수집기에는 다음 원칙이 필요하다.

- 가능하면 사용자의 읽음 상태를 바꾸지 않는 방식으로 메시지를 수집한다.
- 수집 과정에서 메시지가 읽음 처리된다면, 필요한 경우 다시 읽지 않음 상태로 되돌릴 수 있어야 한다.
- 단, 읽지 않음 상태로 되돌리면 같은 메시지가 매번 새 이벤트처럼 보일 수 있으므로 내부 처리 상태를 별도로 기록해야 한다.
- 사용자가 직접 읽은 메시지와 에이전트가 수집 과정에서 읽은 메시지를 구분할 수 있어야 한다.

이를 위해 에이전트는 내부적으로 수집 커서와 처리 기록을 가진다.

초기에는 SQLite 같은 작은 로컬 상태 저장소를 고려할 수 있다. 이 저장소는 다음 정보를 기록한다.

- 어떤 Teams 메시지를 이미 수집했는지
- 어떤 메시지를 Hermes Agent 판단 파이프라인에 넘겼는지
- 어떤 메시지가 기존 작업 파일에 연결되었는지
- 어떤 메시지가 새 작업 후보로 올라갔는지
- 마지막으로 확인한 채널, 스레드, 메시지 시점
- 수집 과정에서 읽음 처리되었고 다시 읽지 않음 처리한 메시지 여부

이 내부 상태 저장소는 raw event 파일과 역할이 다르다. raw event 파일은 LLM이 읽을 수 있는 원천 자료이고, 내부 상태 저장소는 수집기가 중복 이벤트를 만들지 않고 안전하게 동작하기 위한 운영 장치다.

## Raw Event Store

raw event store는 외부 소스에서 가져온 이벤트를 원본에 가깝게 저장하는 파일 저장소다.

raw event 파일은 다음 목적을 가진다.

- 수집한 원천 이벤트를 잃지 않는다.
- LLM 판단 전후를 비교할 수 있게 한다.
- 재처리와 디버깅이 가능하게 한다.
- 트리거 어댑터와 Hermes Agent 판단 파이프라인을 분리한다.

예시 필드는 다음과 같다.

- `source_type`
- `source_id`
- `source_url`
- `collected_at`
- `occurred_at`
- `actor`
- `raw_title`
- `raw_content`
- `raw_metadata`
- `collection_reason`

초기에는 JSON 또는 Markdown frontmatter를 가진 파일 형태를 고려할 수 있다. 구체 포맷은 이후 `work-file.md`나 별도 저장소 설계에서 정한다.

## Hermes Agent Runtime

Hermes Agent Runtime은 이 아키텍처에서 의미 해석과 사용자 인터랙션을 담당하는 에이전트 런타임이다.

Hermes Agent를 사용하는 이유는 다음과 같다.

- Slack과 이미 연결되어 있어 사용자 확인 프론트로 쓰기 좋다.
- 로컬 파일 시스템을 읽을 수 있어 LLM Wiki, 작업 파일, 프로젝트 소스 코드를 직접 참고할 수 있다.
- Python 런타임을 사용할 수 있어 raw event 전처리, 검색, 정리 작업을 수행할 수 있다.
- Teams 메시지 같은 외부 맥락을 읽기 위한 스킬이나 도구를 붙일 수 있다.
- 로컬 파일, 외부 메시지, Slack 인터랙션, 실행 도구를 한 런타임 안에서 연결할 수 있다.

Hermes Agent가 담당하는 일은 다음과 같다.

- raw event 요약
- LLM Wiki 기반 도메인 맥락 주입
- 실제 업무 요청인지 판단
- 사용자의 일인지 판단 초안 작성
- 기존 작업과 연결되는지 판단
- 작업 파일 초안 또는 기존 작업 업데이트 초안 작성
- 사용자에게 보여줄 Slack 메시지 초안 작성
- 필요할 경우 로컬 프로젝트 파일과 추가 레퍼런스 읽기
- Python 런타임을 활용한 보조 분석

Hermes Agent는 기본적으로 외부 이벤트 수집 책임을 갖지 않는다. 수집은 소스별 어댑터가 하고, Hermes Agent는 저장된 raw event와 LLM Wiki, 기존 작업 파일을 읽고 해석한다. 다만 맥락 보강 단계에서는 Hermes Agent가 가진 스킬과 도구를 통해 Teams 메시지, 로컬 프로젝트 파일, 추가 문서 같은 외부 맥락에 접근할 수 있다.

## Hermes Triggering and Slack Delivery

Hermes Agent는 CLI나 automation trigger를 통해 특정 스텝을 실행할 수 있다.

예를 들어 수집기가 raw event 파일을 만든 뒤, 다음과 같은 방식으로 Hermes Agent를 깨울 수 있다.

```text
Hermes CLI trigger
  -> raw event 파일 경로와 step 이름 전달
  -> Hermes Agent가 해당 step 실행
  -> 작업 파일 생성 또는 업데이트
  -> 사용자 확인이 필요하면 Slack으로 메시지 전달
```

여기서 CLI는 Hermes에게 작업을 넣는 트리거 역할을 한다. Slack 메시지 전송 자체는 CLI가 직접 처리하기보다 Hermes Gateway 또는 Hermes의 Slack integration을 통해 수행하는 방향으로 둔다.

따라서 초기 가정은 다음과 같다.

- 수집기나 스케줄러는 Hermes CLI 또는 Hermes automation trigger로 step 실행을 요청한다.
- Hermes Agent는 같은 세션 맥락과 로컬 파일 시스템을 활용해 작업을 처리한다.
- 사용자에게 보여줄 판단 초안, 승인 요청, 외부 행동 초안은 Hermes의 Slack 연동을 통해 전달한다.
- Slack 응답은 다시 Hermes 세션의 다음 입력이 되어 다음 step으로 이어진다.

## Work File Store

작업 파일 저장소는 사용자의 업무 상태를 파일로 관리한다.

작업 파일은 두 가지 경로로 만들어지거나 갱신된다.

- 새 업무 후보가 사용자 승인 후 실제 작업으로 확정될 때
- 기존 작업을 진전시키는 새 외부 신호가 들어왔을 때

작업 파일에는 최소한 다음 정보가 들어간다.

- 작업 제목
- 상태
- 원천 이벤트 링크
- 판단 근거
- 참고한 LLM Wiki 맥락
- 다음 행동
- 진행 로그
- 결과 또는 후속 조치

작업 파일은 에이전트의 현재 업무 메모이자 실행 기록이다.

## Slack Frontend

Slack은 사용자가 에이전트의 판단을 확인하고 지시를 내리는 프론트로 사용한다.

Slack을 우선 고려하는 이유는 다음과 같다.

- 사용자가 어디서든 확인하기 쉽다.
- 에이전트가 판단 초안을 메시지로 보여주기 좋다.
- 사용자가 "진행", "보류", "내 일 아님", "보완해서 진행" 같은 결정을 빠르게 줄 수 있다.
- 스레드나 버튼, 짧은 답장을 통해 인터랙션을 만들기 좋다.

초기 Slack 메시지는 다음을 포함한다.

- 업무 후보 요약
- 판단 초안
- 판단 근거
- 참고한 LLM Wiki 맥락
- 새 작업인지 기존 작업 업데이트인지
- 제안하는 다음 행동
- 사용자가 선택할 수 있는 응답 옵션

Slack은 초기에는 사용자 확인과 초안 전달에 집중한다. Teams, Email, Jira에 직접 쓰는 외부 행동은 별도 승인 정책이 생긴 뒤 단계적으로 추가한다.

## Data Flow

```mermaid
sequenceDiagram
    participant S as 스케줄러
    participant C as 소스별 수집 런타임
    participant A as 트리거 어댑터
    participant R as Raw 이벤트 파일
    participant T as Hermes CLI/Trigger
    participant L as Hermes Agent
    participant W as LLM Wiki
    participant F as 작업 파일
    participant G as Hermes Slack Gateway
    participant U as Slack 사용자 인터페이스

    S->>C: 주기적으로 수집기 실행
    C->>A: Teams/Email/Jira 이벤트 제공
    A->>R: 새 이벤트를 raw 파일로 저장
    S->>T: 처리할 raw event와 step 전달
    T->>L: Hermes step 실행 요청
    L->>R: raw 이벤트 읽기
    L->>W: 도메인 맥락 읽기
    L->>F: 기존 작업 파일 검색
    L->>G: 판단 초안과 계획 전달
    G->>U: Slack 메시지 전송
    U->>G: 승인, 보완, 보류, 내 일 아님
    G->>L: 사용자 응답 전달
    L->>F: 작업 파일 생성 또는 업데이트
```

## Boundaries

초기 아키텍처의 책임 경계는 다음과 같다.

- 트리거 어댑터는 이벤트를 수집하고 raw 파일을 만든다.
- Hermes Agent는 raw 파일을 읽고 업무적 의미를 판단한다.
- LLM Wiki는 도메인 맥락을 제공한다.
- 작업 파일은 업무 상태와 진행 기록을 저장한다.
- Slack은 사용자 확인과 인터랙션을 담당한다.
- Python 런타임과 Hermes Agent 스킬은 맥락 보강과 보조 분석에 사용된다.
- 외부 시스템에 쓰는 행동은 초기 범위에서 제외하거나 초안 생성까지만 한다.

## Initial Implementation Scope

초기 구현 범위는 다음 정도로 제한한다.

- 소스별 수집 어댑터 기반 주기적 수집
- Teams, Email, Jira 중 우선순위가 높은 소스부터 트리거 어댑터 구현
- raw event 파일 저장
- Hermes Agent가 LLM Wiki와 raw event를 읽는 판단 파이프라인
- 작업 파일 생성과 업데이트
- Slack으로 판단 초안 전송
- Slack에서 사용자 결정 수집
- 외부 행동은 초안 생성까지만 지원

## Deferred Decisions

아직 뒤로 미루는 결정은 다음과 같다.

- raw event 파일 포맷
- 작업 파일 디렉터리 구조
- Slack 인터랙션 방식
- Teams Playwright 세션 관리 방식
- Teams 읽음/읽지 않음 상태를 안전하게 다루는 방식
- 수집 커서와 중복 이벤트 처리를 위한 SQLite 같은 내부 상태 저장소 구조
- Outlook AppleScript 수집 범위
- Jira API 쿼리와 이벤트 범위
- 실패한 수집 작업의 재시도 정책
- 중복 이벤트 제거 방식
- 외부 시스템에 실제로 쓰는 승인 정책
- 능동적인 Jira 이슈 생성이나 티켓 재분류 정책
