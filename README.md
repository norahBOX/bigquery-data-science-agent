# BigQuery Data Science Agent 만들어보기 

자세한 내용은 [여기](https://jungpark.notion.site/ADK-Data-Agent-2b00c02265d780699f32d43b7e53225b?source=copy_link)를 참조하세요.



## 개요

- 데이터 사이언티스트용 AI 에이전트를 직접 만들어 보고 사용해 보면서 ADK의 기본 사용법과 에이전트 구조를 익힌다.
- 샘플 코드: **[repository](https://github.com/norahBOX/bigquery-data-science-agent.git)** ([adk-samples의 data-science](https://github.com/google/adk-samples/tree/main/python/agents/data-science) 에서 일부 발췌)
- 샘플 데이터: **[모두의 안전 대피소 인천 재난대피시설 모니터링](https://modoosafe.mixon.io/datasets/3KRHAB)**

![architecture](./data_agent_architecture.png)

## 이 데이터 에이전트가 할 수 있는 일

- 빅쿼리(BigQuery) 데이터셋과 연동하여
    - 해당 데이터셋에 있는 테이블 데이터 조회, 집계 및 분석
    - `BQML`을 이용하여 ML 모델링
- Vertex AI Code Interpreter Extensions를 이용하여
    - pandas를 이용한 데이터 분석
    - 기본적인 시각화 차트 이미지 생성

## 이 데이터 에이전트의 한계

- 한 개의 데이터셋만 연동 가능하다.
- 애널리틱 에이전트(Analytic Agent)는 ‘-”현재 컨텍스트에 있는 데이터”만 가지고 분석한다.
    - 예: 사용자가 A 데이터 요청 → 이어서 B 데이터 요청을 하면, 컨텍스트에 있는 데이터가 `A → B`로 덮어써진다. 
    이후 A 데이터에 대한 후속 작업을 요청하면, 컨텍스트에는 B만 남아 있어 A에 대한 후속 작업을 수행하지 못한다.
    따라서, **현재 컨텍스트에 있는 데이터가 사용자가 분석하려는 대상인지**를 중간에 판별하는 로직이 필요할 수 있다.


## 환경 세팅 가이드

### 로컬 개발 환경

- 윈도우 사용자라면 WSL 환경 권장
- git 설치되어 있어야 함
- git clone 
    ```python
    $ git clone https://github.com/norahBOX/bigquery-data-science-agent.git
    ```
- gcloud CLI 설치, gcloud 로그인(application-default login)
- python uv 설치 및 가상환경 생성

### GCP 프로젝트(클라우드 환경)

- GCP에서 BigQuery, Vertex AI API 사용 설정(enable)
- Vertex AI에서 Code Interpreter 생성, 서비스 어카운트에 권한 추가 

### .env 파일에 환경변수 설정

.env.example 파일을 하나 복제해서 .env 라는 이름으로 만든다. 그리고 .env 파일 내 값을 환경에 맞게 수정한다.

```
## Choose Model Backend: 0 -> ML Dev, 1 -> Vertex
GOOGLE_GENAI_USE_VERTEXAI=1 -> 고정 

## Vertex backend config / **location은 us-west4로 통일함** 
## (기존에 us-central1, us-east4를 권장했는데 이제 모자라는지 여기서 못하게 함) 
GOOGLE_CLOUD_PROJECT=프로젝트이름
GOOGLE_CLOUD_LOCATION=us-west4 

## SQLGen method / CHASE로 바꿔도 되긴 한데 BASELINE 써도 됨. 
BQ_NL2SQL_METHOD="BASELINE" # BASELINE or CHASE

## Set up BigQuery Agent
BQ_COMPUTE_PROJECT_ID=프로젝트이름 ## GOOGLE_CLOUD_PROJECT와 동일
BQ_DATA_PROJECT_ID=프로젝트이름 ## GOOGLE_CLOUD_PROJECT와 동일
BQ_DATASET_ID='shelter' ## 고정

## Set up RAG Corpus for BQML Agent
BQML_RAG_CORPUS_NAME=YOUR_VALUE_HERE # -> 빈 스트링('')으로 변경한다. 
## 뒤에 utils에 있는 과정을 실행하면 이 부분이 알아서 채워진다. 

## Set up Code Interpreter, if it exists. Else leave empty
CODE_INTERPRETER_EXTENSION_NAME=YOUR_VALUE_HERE 
## -> 앞서 만든 code interpreter의 fullname을 적는다. 
## 예: projects/프로젝트이름/locations/us-central1/extensions/익스텐션고유번호

## Dataset configurations
DATASET_CONFIG_FILE='./shelter_dataset_config.json' ## 고정 

## Models used in Agents 
ROOT_AGENT_MODEL='gemini-2.5-pro'
ANALYTICS_AGENT_MODEL='gemini-2.5-pro'
BIGQUERY_AGENT_MODEL='gemini-2.5-pro'
BASELINE_NL2SQL_MODEL='gemini-2.5-pro'
CHASE_NL2SQL_MODEL='gemini-2.5-pro'
BQML_AGENT_MODEL='gemini-2.5-pro'

```

### 데이터 준비

- BQML RAG Engine 만들기
```
$ uv run ./data_science/utils/reference_guide_RAG.py
```

- 샘플 데이터셋 만들기
재난 대피소 모니터링 설문 데이터를 BigQuery 데이터셋에 업로드하는 Python 스크립트를 실행한다. 
```
$ uv run ./data_science/utils/create_bq_table.py
```

## 에이전트 실행하기

프로젝트 디렉토리에서 다음과 같이 ADK 서버를 실행한다:

```
$ adk web -v
```

`-v` : debug 로그까지 볼 수 있는 옵션(생략 가능) 

명령어를 실행 후 브라우저에서 [localhost:8000](http://localhost:8000) 으로 접속하면 챗봇 화면을 확인할 수 있다.
