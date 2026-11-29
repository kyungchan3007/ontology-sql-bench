<div align="center">

# 🗄️ ontology-sql-bench

**DB 챗봇에게 온톨로지를 주면 정말 더 정확하게 답할까?**

[짝 실험: ontology-coding-bench (연차 코딩)](https://github.com/kyungchan3007/ontology-coding-bench) · [원 영상: 단테 — 온톨로지 실험](https://www.youtube.com/watch?v=bZJa_I8EnUc&feature=youtu.be)

![Node](https://img.shields.io/badge/node-22.13+-339933?logo=node.js&logoColor=white)
![DB](https://img.shields.io/badge/SQLite-hr.db-003B57?logo=sqlite&logoColor=white)
![Questions](https://img.shields.io/badge/questions-30-blue)
![Models](https://img.shields.io/badge/models-Haiku%205.5%2C%20Sonnet%205.5-8A2BE2)

</div>

| 기간 | 형태 | 역할 |
| --- | --- | --- |
| 2026.11.01 | 개인 실험 | 기획, 설계, 과제 제작, 검증 (구현은 Claude Code) |

---

## 1. 실험 소개

실제 프로젝트에서 AI 에이전트에게 온톨로지, PRD, SDD를 모두 만들어 주었습니다. 같은 사실이 세 문서에 겹쳐 만들고 맞추는 비용이 컸고, "꼭 온톨로지까지 필요할까?"라는 고민이 생겼습니다. 이후 [단테](https://www.youtube.com/watch?v=bZJa_I8EnUc) 채널 영상에서 작은 과제는 스펙 하나로 충분하고, 도메인이 두꺼운 과제에서는 온톨로지가 정확도를 올린다는 내용을 접했습니다.

이 저장소는 영상의 보험 DB 챗봇 실험을 가상회사 '온톨컴퍼니'의 인사 DB로 다시 측정한 것입니다. 회사 규칙이 얽힌 DB 질문에 온톨로지가 필요한지 확인했고, 영상의 "스키마만 vs 온톨로지"에 용어집과 업무 규칙 명세를 더해 비교했습니다. 같은 질문 30개를 지식 문서만 바꿔 Claude Code에 묻고, 정답 SQL 결과와 비교했습니다.

<details>
<summary><b>영상의 숫자와 두 실험 결과 비교</b></summary>

**영상이 보여 준 숫자**

| 실험 | 지식 없이 | 온톨로지 |
|---|---:|---:|
| 2023년 연구, GPT-4, 보험 DB | 16% | 54% |
| 영상, Claude, 보험 DB | 62% | 77~82% |
| 영상, Claude, 따릉이 코딩 | - | 100% |

- 2023년 연구: GPT-4가 SQL로 바로 답하면 16%, 온톨로지 기반 지식 그래프로 답하면 54%였습니다.
- 영상: 모델이 좋아져 스키마만으로 62%였고, 온톨로지를 주면 +15~20%p였습니다.
- 따릉이 코딩: 지식을 하나라도 넣으면 100%였고, 온톨로지를 더해도 비용만 늘었습니다.

**두 실험 결과**

| 실험 | 지식 없이 | 온톨로지 | 스펙 |
|---|---:|---:|---:|
| 연차 코딩 ([ontology-coding-bench](https://github.com/kyungchan3007/ontology-coding-bench)) | 44~47% | 100% | 100% |
| 인사 DB 챗봇 (이 저장소) | 67% | 97~100% | 97~100% |

- 연차 코딩의 "지식 없이"는 과제 설명만, 챗봇의 "지식 없이"는 스키마만 준 조건입니다.
- 코딩은 영상과 같았습니다. 문서만 있으면 형태는 상관없었습니다.
- 챗봇은 영상보다 차이가 컸습니다(스키마만 67% → 규칙 문서 97~100%, +30%p). 다만 온톨로지와 스펙의 차이는 작아, 핵심은 온톨로지라는 형식보다 회사 규칙이 문서에 있느냐였습니다.

</details>

## 2. 결과 한눈에

- **규칙이 담긴 문서가 핵심이었습니다.** 스키마만 주면 67%, 용어집을 더하면 73~77%, 규칙 문서(ontology, spec)를 주면 97~100%였습니다.
- **문서 형태(ontology vs spec)의 차이는 작았습니다.** 3회 반복에서 90문항을 모두 맞힌 조합은 Sonnet + ontology뿐이었습니다.
- **가성비 1위는 Sonnet + 규칙 문서 + effort low + lean 하네스였습니다.** 질문당 $0.10으로, 기본 하네스보다 비용이 48% 줄고 정확도는 그대로였습니다.

| 회차 | 조건 | Haiku 정답률 | Haiku 비용 | Sonnet 정답률 | Sonnet 비용 |
|---|---|---:|---:|---:|---:|
| 1차 (240회, 1회) | schema-only | 67% | $0.27 | 67% | $0.19 |
| | glossary | 73% | $0.22 | 77% | $0.18 |
| | ontology | 97% | $0.23 | **100%** | $0.19 |
| | spec | **100%** | $0.23 | **100%** | $0.19 |
| 2차 (330회, 3회 반복) | ontology | 99% (pass^3 97%) | $0.23 | **100% (pass^3 100%)** | $0.20 |
| | spec | 97% (pass^3 90%) | $0.23 | 97% (pass^3 90%) | $0.19 |
| | spec + lean 하네스 | - | - | 98% (pass^3 97%) | **$0.097** |

<sub>비용은 질문 1개당 평균입니다. pass^3은 3번 모두 맞힌 질문의 비율입니다. 2차는 1차를 1회차로 쓰고 2, 3회차를 추가했습니다. 두 회차 모두 2026-11-01에 실행했습니다.</sub>

<details>
<summary><b>1차 상세 (2026-11-01, 모델 2 × 조건 4 × 질문 30, effort low, 1회)</b></summary>

**등급별 정답률 (Sonnet)**

| 조건 | simple | join | rule | trap |
|---|---:|---:|---:|---:|
| schema-only | 100% | 88% | 13% | 67% |
| glossary | 100% | 100% | 38% | 67% |
| ontology | 100% | 100% | 100% | 100% |
| spec | 100% | 100% | 100% | 100% |

- Haiku도 비슷했습니다. 다만 glossary trap은 50%, ontology trap은 83%였습니다.

**질문 1개당 비용, 시간**

| 조건 | Haiku 5.5 | Sonnet 5.5 |
|---|---:|---:|
| schema-only | $0.27, 14s | $0.19, 13s |
| glossary | $0.22, 11s | $0.18, 10s |
| ontology | $0.23, 10s | $0.19, 11s |
| spec | $0.23, 11s | $0.19, 11s |

- 스키마만 주면 단순 조회는 모두 맞혔지만, 회사 규칙 질문은 13%였습니다.
- 용어집은 +6~10%p에 그쳤습니다. 용어 뜻만으로는 "누구를 세는지"를 맞히지 못했습니다.
- ontology와 spec의 차이는 Haiku ontology가 1문제(Q30)를 틀린 것뿐이었습니다.
- 문서를 더 줘도 비용은 그대로였습니다. 규칙을 모르면 오히려 더 헤맸습니다(Haiku schema-only 턴 8.4 vs spec 6.9).
- Sonnet이 Haiku보다 저렴하고 정확했습니다(코딩 실험과 같은 방향). Haiku 출력 토큰이 약 1.9배였습니다.
- 총비용은 $50.64입니다(질문당 비용의 대부분은 Claude Code 기본 컨텍스트 비용).
- 원본: [`results/2026-11-01-run1.md`](results/2026-11-01-run1.md)

</details>

<details>
<summary><b>2차 상세: 3회 반복과 하네스 다이어트 (2026-11-01, 330회)</b></summary>

> 근거: [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

**하네스 다이어트 (Sonnet, spec, 3회)**

| 하네스 | 정답률 | pass^3 | 질문당 비용 | 입력 토큰 |
|---|---:|---:|---:|---:|
| 기본 | 97% | 90% | $0.186 | 143k |
| lean | **98%** | **97%** | **$0.097** | 47k |

- lean은 `--tools Read,Write,Bash`와 짧은 `--system-prompt`로 구성했습니다.
- ontology vs spec 차이는 작고, 표본도 적습니다(질문 30개 × 3회).
- 2차 총비용은 $59.37입니다.
- 원본: [`results/2026-11-01-run2-repeat-lean.md`](results/2026-11-01-run2-repeat-lean.md)

</details>

## 3. 기술 스택

| 영역 | 기술 |
| --- | --- |
| 에이전트 | Claude Code CLI (`claude -p`, 질문 1개당 세션 1개) |
| 모델 | Haiku 5.5, Sonnet 5.5 (effort low) |
| 데이터 | SQLite (`hr.db`, 읽기 전용), `sqlite3` CLI, `node:sqlite` |
| 실행, 채점 | Node 22.13+, DB 생성기 `data/generate.mjs` (시드 고정), 실행기 `bench/run.mjs`, 답 비교 `bench/grade.mjs`, 결과표 `bench/report.mjs` |
| 지식 문서 | Markdown (스키마, 용어집, 온톨로지, 업무 규칙 명세) |

## 4. 실험 설계

- **DB**: 가상회사 온톨컴퍼니의 인사 DB입니다. 직원 300명, 3년치 데이터를 시드 고정으로 생성했고, 기준 시점은 2025-12-31입니다.
- **질문**: 30개를 등급별로 나눴습니다(simple 8, join 8, rule 8, trap 6).
- **조건**: 모든 조건에 같은 [`task/TASK.md`](task/TASK.md)와 `hr.db`를 주고, 지식 문서만 바꿨습니다.

  | 조건 | 넣는 지식 문서 | 담은 것 |
  |---|---|---|
  | `schema-only` | schema.md | 테이블 정의만 |
  | `glossary` | schema + 용어집 | 용어, 코드 뜻 (계산 규칙 없음) |
  | `ontology` | schema + 온톨로지 | 개념, 속성, 관계, 규칙 (전부) |
  | `spec` | schema + 업무 규칙 명세 | 업무 규칙 BR + 데이터 사전 (전부) |

- **챗봇 구조**: 질문마다 새 폴더에서 `claude -p` 세션 1개를 띄웠습니다. 도구는 파일 읽기와 검색, `answer.json` 쓰기, `sqlite3`만 허용했고, DB는 `chmod 444`와 `-readonly`로 읽기 전용으로 열었습니다. effort는 코딩 실험 2차에서 정확도 손실 없이 가장 저렴했던 `low`로 두었습니다.
- **채점**: `answer` 값을 정답 SQL 실행 결과와 비교했습니다. 정답률(등급별), 비용(USD), 시간, 턴 수를 기록했습니다.

<details>
<summary><b>도메인: 온톨컴퍼니 인사 규칙과 테이블</b></summary>

| 영역 | 규칙 예 |
|---|---|
| 조직 | 본부 → 실 → 팀, 본부 인원 = 하위 부서 합 |
| 소속 | 주소속만 인원으로, 겸직은 제외 |
| 재직 | 휴직자 포함, 퇴사자 제외 |
| 임원 | 직원 집계, 평균 연봉, 성과급 제외 |
| 연봉 | 천 원 단위, 적용 시작일 이력 |
| 수습 | 입사 3개월 이내, 평균 연봉 제외 |
| 성과급 | S 20%, A 10%, B 5%, 다음 해 3/31 지급 |
| 근태 | 육아휴직, 산재, 예비군은 출근 간주 |
| 연차 | 코딩 실험의 연차 규정(R1~R9) 그대로 |

- 전체 규정: [`knowledge/source.md`](knowledge/source.md)
- ontology와 spec은 `source.md`의 사실을 모두 담고 형태만 다릅니다. glossary는 용어만 담아 "규칙이 빠지면 어떻게 되는가"를 봅니다.

| 테이블 | 한 행 |
|---|---|
| `departments` | 부서 (21개, 폐지 1) |
| `employees` | 직원 (300명) |
| `emp_depts` | 소속 이력 |
| `salaries` | 연봉 변경 |
| `evaluations` | 연도 평가 |
| `absences` | 결근, 휴직 |
| `leave_grants` | 연차 발생 |
| `leave_usages` | 연차 사용 |
| `workdays` | 근무일 달력 |

</details>

<details>
<summary><b>질문 예시와 DB에 숨은 함정</b></summary>

| 등급 | 개수 | 예 |
|---|---:|---|
| simple | 8 | 2024년 소정근로일 수 |
| join | 8 | 팀별 주소속 인원 |
| rule | 8 | 2025년에 지급된 성과급 총액 |
| trap | 6 | 2024년 연차 사용 일수 합 |

- `status` = 'L'(휴직)도 재직자입니다.
- `dept_old`는 갱신되지 않는 옛 컬럼이라 쓰면 틀립니다.
- 금액 5,000은 500만 원입니다(천 원 단위).
- 사유 코드 30은 육아휴직이라 결근이 아닙니다.
- 사용 단위 H는 0.5일이라 행 수로 세면 틀립니다.
- "2025년에 지급된 성과급"은 2024년 평가 기준입니다.
- 영업2팀은 2024-07-01에 폐지돼 이력으로만 남아 있습니다.
- 임원은 본부 소속이라 본부 인원에서 빼야 합니다.

</details>

## 5. 발견한 것

<details>
<summary><b>스키마만으로는 회사 규칙 질문을 거의 못 맞힌 문제</b></summary>

- **현상**: schema-only에서 Sonnet의 rule 등급 정답률은 13%였습니다. 용어집을 더해도 38%에 그쳤고, 일부 질문은 답을 포기했습니다.

  | 질문 | 틀린 이유 |
  |---|---|
  | Q17 직원 수 | 임원, 휴직자 규칙 모름 |
  | Q18 평균 연봉 | 임원, 수습 제외 모름 |
  | Q19 지급된 성과급 | 비율, 지급 시점 모름 (답 포기 3회) |
  | Q21 연차 수당 | 0.5일 내림, 대상 모름 |
  | Q22 영업본부 인원 | 하위 부서 합, 임원 제외 모름 |
  | Q27 연봉 합계 | 천 원 단위, 수습 제외 모름 |
  | Q30 성과급 못 받은 A등급 | 지급 조건 모름 (답 포기 3회) |

- **원인**: 스키마와 용어 뜻에는 "누구를 세는가" 같은 계산 규칙이 없었습니다.
- **시사점**: 사내 DB 챗봇의 정확도는 문서 형식보다 회사 규칙이 문서에 담겨 있는지에 달려 있었습니다.

</details>

<details>
<summary><b>"임원 제외" 규칙을 질문 범위까지 넓혀 적용한 문제</b></summary>

- **현상**: 1차에서 Haiku ontology가 Q30(성과급 못 받은 A등급)에 0명이라고 답했습니다(정답 2명).
- **원인**: 임원을 "받지 못한 사람"에서 뺐습니다. 임원은 평가를 받아도 성과급이 없으므로 세야 합니다. "임원 제외"를 질문 범위에까지 넓혀 적용한 실수였습니다.
- **시사점**: 규칙 문서가 있어도 규칙의 적용 범위를 잘못 읽으면 틀렸습니다. 같은 문서로도 매번 맞히지는 않아, 1회 정답률보다 pass^3으로 확인했습니다.

</details>

<details>
<summary><b>SQLite 정수 나눗셈으로 연차 수당이 틀린 문제</b></summary>

- **현상**: 2차 반복에서 Q21(연차 수당)을 2회 틀렸습니다.
- **원인**: `연봉/12/209*8`을 정수 나눗셈으로 계산해 단계마다 버림이 일어났습니다. 규정은 "÷12 ÷209 ×8 후 원 미만 버림"입니다.
- **시사점**: 규칙을 알아도 SQL 실행 환경의 연산 방식에서 틀릴 수 있었습니다.

</details>

<details>
<summary><b>한 번 맞힌 질문도 매번 맞히지는 않은 현상</b></summary>

- **현상**: spec 조건은 정답률 97%였지만 pass^3은 90%였습니다. 2차 반복 전체에서 흔들린 질문은 Q30(4회), Q21(2회), Q18(수습 경계 계산 차이, 1회), Q15(1회), Q02(답 파일 미작성, 1회)였습니다.
- **원인**: 질문별 원인은 위의 임원 범위 해석, 정수 나눗셈, 수습 경계 계산, 답 파일 미작성으로 서로 달랐습니다.
- **시사점**: 1회 실행만으로는 안정성을 판단할 수 없었습니다. 3회 반복에서 90문항을 모두 맞힌 조합은 Sonnet + ontology뿐이었습니다.

</details>

<details>
<summary><b>기본 하네스의 컨텍스트가 비용 대부분을 차지한 문제</b></summary>

- **현상**: 1차 총비용 $50.64 중 질문당 비용의 대부분이 Claude Code 기본 컨텍스트 비용이었습니다. 문서를 더 줘도 질문당 비용은 거의 그대로였습니다.
- **원인**: 범용 코딩 에이전트용 기본 도구와 시스템 프롬프트가 매 질문에 들어갔습니다. Sonnet spec 기준 입력 토큰은 143k였습니다.
- **시사점**: 도구를 `Read,Write,Bash`로 줄이고 짧은 시스템 프롬프트를 쓴 lean 하네스에서 입력 토큰이 47k로 줄고 비용이 48% 줄었습니다. 정확도는 그대로였습니다. 사내 DB 챗봇에는 범용 코딩 에이전트 지시문이 필요 없었습니다.

</details>

<details>
<summary><b>채점 공정성: 질문 문구가 애매했을 수 있는 Q28 (<a href="https://github.com/kyungchan3007/ontology-sql-bench/issues/2">#2</a>)</b></summary>

- **현상**: Haiku glossary가 Q28 "병가로 빠진 소정근로일은 모두 며칠"에 128이라고 답했고, 정답은 172였습니다.
- **원인**: 128은 날짜 중복을 제거한 값이고, 172는 사람별 일수의 합입니다. 질문 문구가 두 해석을 모두 허용할 수 있습니다.
- **시사점**: 오답으로 채점했지만 모델의 실수로만 보기 어려워, 문구 수정을 이슈로 남겼습니다(미완료).

</details>

---

<details>
<summary>재현 방법</summary>

```bash
# DB 만들기 (같은 시드 → 같은 DB)
npm run build:db

# 정답 보기
npm run answers

# 전체 실험 (모델 2 × 조건 4 × 질문 30 = 240회)
npm run bench

# 일부만
node --no-warnings bench/run.mjs --models sonnet --conditions spec --questions Q17,Q19

# 결과표 (여러 실행 합치기 가능)
npm run report
node --no-warnings bench/report.mjs <runId1> <runId2>

# 2차 재현
node --no-warnings bench/run.mjs --conditions ontology,spec --reps 2 --rep-start 2
node --no-warnings bench/run.mjs --lean --models sonnet --conditions spec --reps 3
```

| 옵션 | 기본값 |
|---|---|
| `--models` | haiku,sonnet |
| `--conditions` | 4개 전부 |
| `--questions` | Q01~Q30 |
| `--effort` | low |
| `--reps` | 1 |
| `--rep-start` | 1 |
| `--lean` | 꺼짐 |
| `--concurrency` | 4 |

- 필요: Node 22.13+ (`node:sqlite`), `sqlite3` CLI, 로그인된 `claude` CLI
- 데이터는 모두 가상이며 실존 인물, 회사와 관계없습니다.

</details>

<details>
<summary>폴더 구조</summary>

```text
knowledge/          지식 문서
  source.md         원본 규정 = 정답 기준
  schema.md         DDL
  glossary.md       용어, 코드
  ontology.md       개념, 관계, 규칙
  spec.md           업무 규칙 BR
task/TASK.md        모든 조건 공통 과제
data/               DB 생성기 (시드 고정), DDL, 연차 규칙 구현
bench/              조건 정의, 실행 + 채점, 답 비교, 결과표
hidden/             AI에게 보여 주지 않음 (질문 30개 + 정답 SQL, 정답 계산)
runs/               실행 원본 (git 제외)
results/            실행별 결과표
```

</details>
