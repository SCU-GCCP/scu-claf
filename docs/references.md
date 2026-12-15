# 문헌 안내

[첫 화면](../README.md) · [프롬프트 설명서](PROMPT_GUIDE.md) · [판정 방법](judgment_method.md)

이 목록은 판정 자료에 등록된 18개 문헌과 자료의 역할을 설명한다. 16개는 적어도 한 심사 대상 라벨에 연결되어 [문헌 카드](../prompts/reference_cards.json)에 수록했다. 나머지 2개는 연구 방법과 원자료의 배경을 설명하기 위해 등록한 자료다.

아래 제목, 요약, 확인 위치와 한계는 관리표에 기록된 범위를 따른다. 위치와 확인일은 당시 기록이며 이번 공개본에서 외부 링크의 현재 상태나 문헌 전문을 다시 검증했다는 의미가 없다. 서지와 목차만 확인한 교재는 해당 범위로 한정한다. `BACP_TIMING_2015`는 논문 부록 C.1에서 Wallace(2015, p. 3)로 인용한 자료의 내부 식별키다.

<a id="index"></a>

## 문헌 찾아보기

| 문헌 식별키 | 문헌·자료명 | 연결 라벨 수 |
|---|---|---:|
| [MI_TIP35](#ref-mi_tip35) | TIP 35, Chapter 3: Motivational Interviewing as a Counseling Style | 6 |
| [CBT_TIP34](#ref-cbt_tip34) | TIP 34, Chapter 4: Brief Cognitive-Behavioral Therapy | 9 |
| [ACT_ACBS](#ref-act_acbs) | Six Core Processes of ACT | 9 |
| [WHO_STRESS](#ref-who_stress) | Doing What Matters in Times of Stress: An Illustrated Guide | 5 |
| [NIMH_DEP](#ref-nimh_dep) | Depression | 12 |
| [NIMH_GAD](#ref-nimh_gad) | Generalized Anxiety Disorder: What You Need to Know | 13 |
| [NIMH_PANIC](#ref-nimh_panic) | Panic Disorder: What You Need to Know | 3 |
| [NIMH_SOCIAL](#ref-nimh_social) | Social Anxiety Disorder: What You Need to Know | 1 |
| [NIMH_PTSD](#ref-nimh_ptsd) | Post-Traumatic Stress Disorder | 2 |
| [NIAAA_AUD](#ref-niaaa_aud) | Alcohol Use Disorder: From Risk to Diagnosis to Recovery | 9 |
| [WHO_GAMBLING](#ref-who_gambling) | Gambling | 8 |
| [WHO_DETERMINANTS](#ref-who_determinants) | Determinants of Health | 5 |
| [BACP_TIMING_2015](#ref-bacp_timing_2015) | The contribution of private practice counselling | 1 |
| [BACP_ETHICS_2018](#ref-bacp_ethics_2018) | Ethical Framework for the Counselling Professions (2018) | 1 |
| [KIM_INTERVIEW_2024](#ref-kim_interview_2024) | 김환, 이장호. (2024). 상담면접의 기초: 마음을 성장시키는 대화 (2판). | 6 |
| [DSM5TR_2022](#ref-dsm5tr_2022) | American Psychiatric Association. (2022). Diagnostic and statistical manual of mental disorders (5th ed., text rev.). | 26 |
| [METHOD_GEVAL](#ref-method_geval) | G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment | 연구 배경 |
| [AIHUB_COUNSELING_GUIDE](#ref-aihub_counseling_guide) | AI Hub. 심리상담 데이터 구축·활용 가이드. | 연구 배경 |

## 라벨에 연결한 문헌

<a id="ref-mi_tip35"></a>

### MI_TIP35

**[TIP 35, Chapter 3: Motivational Interviewing as a Counseling Style](https://www.ncbi.nlm.nih.gov/books/NBK571068/)**

SAMHSA　·　검색 발췌 확인 기록　·　2026-10-07

**기록된 위치**　OARS; reflective listening; change talk (DARN–CAT)

**자료에 수록된 요약**　동기강화상담은 협력, 반영, 강점 인정과 변화 언어 탐색을 강조한다. 변화 언어에는 바람·이유와 전념·행동 단계가 있으며 서로 동일하지 않다.

**해석상 한계**　공식 장의 검색 색인 발췌를 확인했다. 이 배포본에서 본문 전체를 열람하지 못했으므로 본문 대조 보강이 필요하다. MI 개념을 모든 상담기법의 통합 분류로 간주하지 않는다.

**연결 라벨**　[공감/지지](judge_intervention.md#label-sympathy_support) · [명료화/반영](judge_intervention.md#label-clarification_reflection) · [과정 피드백 제공](judge_intervention.md#label-process_feedback) · [변화 동기](judge_intervention.md#label-motivation_for_change) · [행동적 변화](judge_change.md#label-behavioral_change) · [변화 동기 증진](judge_change.md#label-enhancement_of_motivation)

[문헌 목록으로](#index)

<a id="ref-cbt_tip34"></a>

### CBT_TIP34

**[TIP 34, Chapter 4: Brief Cognitive-Behavioral Therapy](https://www.ncbi.nlm.nih.gov/books/NBK64948/)**

SAMHSA　·　검색 발췌 확인 기록　·　2026-10-07

**기록된 위치**　Cognitive-behavioral approaches; session structure; homework

**자료에 수록된 요약**　인지행동 접근은 해석·정서·행동의 연결을 살피며 기능 분석, 대처기술과 과제를 활용한다.

**해석상 한계**　공식 장의 검색 색인 발췌만 확인했다. 물질사용 치료의 개괄이며 상담 운영의 모든 경계 규칙 또는 개입 효과를 입증하는 자료는 아니다.

**연결 라벨**　[인지 재구성](judge_intervention.md#label-cognitive_restructuring) · [정보 제공](judge_intervention.md#label-information_provision) · [목표·계획 수립](judge_intervention.md#label-goal_setting) · [행동적 개입](judge_intervention.md#label-behavioral_intervention) · [과제 부여 및 점검](judge_intervention.md#label-task_assignment) · [대처기술 탐색·교육](judge_intervention.md#label-training_of_coping_skills) · [구조화](judge_intervention.md#label-structuring) · [비합리적 신념](judge_risk.md#label-irrational_beliefs) · [자기관리](judge_risk.md#label-self_management)

[문헌 목록으로](#index)

<a id="ref-act_acbs"></a>

### ACT_ACBS

**[Six Core Processes of ACT](https://contextualscience.org/six_core_processes_act)**

Association for Contextual Behavioral Science　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Acceptance; defusion; values; committed action

**자료에 수록된 요약**　ACT는 심리적 유연성을 다루며 사적 경험에 대한 개방성, 생각과의 관계 변화, 가치와 연결된 행동을 구분한다.

**해석상 한계**　ACT의 수용을 단순 동의·체념 또는 데이터셋의 모든 수용 개념과 동일시하지 않는다. 가치에 따른 행동과 실행 전 계획은 구별해야 한다.

**연결 라벨**　[목표·계획 수립](judge_intervention.md#label-goal_setting) · [행동적 개입](judge_intervention.md#label-behavioral_intervention) · [정서조절 교육/훈련](judge_intervention.md#label-emotional_regulation_education_training) · [인지적 변화](judge_change.md#label-cognitive_change) · [행동적 변화](judge_change.md#label-behavioral_change) · [수용적 변화](judge_change.md#label-acceptance_change) · [정서조절능력](judge_risk.md#label-emotional_regulation) · [자기관리](judge_risk.md#label-self_management) · [수용적 태도](judge_risk.md#label-accepting_attitude)

[문헌 목록으로](#index)

<a id="ref-who_stress"></a>

### WHO_STRESS

**[Doing What Matters in Times of Stress: An Illustrated Guide](https://www.who.int/publications/i/item/9789240003927)**

WHO　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Stress-management guide; grounding and related skills

**자료에 수록된 요약**　스트레스 상황에서 사용할 수 있는 주의 전환, 경험을 알아차리는 연습과 가치에 따른 활동 등 실용적 기술을 제시한다.

**해석상 한계**　자가도움 기술 자료로서 단일 발화의 개입 효과나 개인의 정서조절 능력을 검증하지 않는다.

**연결 라벨**　[대처기술 탐색·교육](judge_intervention.md#label-training_of_coping_skills) · [정서조절 교육/훈련](judge_intervention.md#label-emotional_regulation_education_training) · [정서적 변화](judge_change.md#label-emotional_change) · [정서조절능력](judge_risk.md#label-emotional_regulation) · [대처전략](judge_risk.md#label-coping)

[문헌 목록으로](#index)

<a id="ref-nimh_dep"></a>

### NIMH_DEP

**[Depression](https://www.nimh.nih.gov/health/publications/depression)**

NIMH　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Signs and symptoms

**자료에 수록된 요약**　보조 개념 설명: 우울 관련 경험으로 기분 저하, 흥미 감소, 죄책감·무가치감, 사고·수면·식욕·활동·에너지 변화 및 죽음 관련 생각 등을 설명한다.

**해석상 한계**　증상 표현의 개념 참고이다. 한 발화만으로 질환, 기간, 중증도, 원인 또는 치료 효과를 판단하지 않는다.

**연결 라벨**　[우울한 기분](judge_symptom.md#label-depressive_mood) · [무가치감](judge_symptom.md#label-worthlessness) · [죄책감](judge_symptom.md#label-guilt) · [사고력저하](judge_symptom.md#label-impaired_cognition) · [자살생각](judge_symptom.md#label-suicidal) · [흥미감소](judge_symptom.md#label-anhedonia) · [정신운동변화](judge_symptom.md#label-psychomotor_changes) · [체중/식욕변화](judge_symptom.md#label-weight_appetite) · [수면문제](judge_symptom.md#label-sleep_disturbance) · [피로감](judge_symptom.md#label-fatigue) · [기저질환](judge_risk.md#label-underlying_physical_condition) · [과거정신질환](judge_risk.md#label-history_of_mental_illness)

[문헌 목록으로](#index)

<a id="ref-nimh_gad"></a>

### NIMH_GAD

**[Generalized Anxiety Disorder: What You Need to Know](https://www.nimh.nih.gov/health/publications/generalized-anxiety-disorder-gad)**

NIMH　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Signs and symptoms; causes; psychotherapy; healthy habits

**자료에 수록된 요약**　보조 개념 설명: 지속적 걱정과 조절 어려움, 긴장·과민·집중 어려움 및 신체적 불편을 설명한다. 인지행동치료와 생활 습관, 복합적인 관련 요인도 다룬다.

**해석상 한계**　불안 관련 표현과 GAD 진단은 다르다. 특정 요인의 언급만으로 병인 또는 위험 증가를 입증할 수 없다.

**연결 라벨**　[인지 재구성](judge_intervention.md#label-cognitive_restructuring) · [인지적 변화](judge_change.md#label-cognitive_change) · [불안감](judge_symptom.md#label-anxiety_mood) · [불안조절곤란](judge_symptom.md#label-anxiety_control) · [집중력저하](judge_symptom.md#label-concentration) · [신체증상](judge_symptom.md#label-physical_symptoms) · [과민성](judge_symptom.md#label-irritability) · [비합리적 신념](judge_risk.md#label-irrational_beliefs) · [생활습관](judge_risk.md#label-lifestyle) · [가족력](judge_risk.md#label-family_history) · [기저질환](judge_risk.md#label-underlying_physical_condition) · [과거정신질환](judge_risk.md#label-history_of_mental_illness) · [스트레스 사건](judge_risk.md#label-stressful_event)

[문헌 목록으로](#index)

<a id="ref-nimh_panic"></a>

### NIMH_PANIC

**[Panic Disorder: What You Need to Know](https://www.nimh.nih.gov/health/publications/panic-disorder-when-fear-overwhelms)**

NIMH　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Panic attacks; sense of losing control; physical symptoms

**자료에 수록된 요약**　보조 개념 설명: 급격한 공포와 주관적 통제 상실감, 심박·호흡·떨림 등의 신체 경험을 설명하며 공황발작과 공황장애를 구분한다.

**해석상 한계**　통제 상실에 대한 느낌은 중독행동 조절 실패와 별개이다. 신체 경험의 의학적 원인을 배제하는 자료로 사용하지 않는다.

**연결 라벨**　[통제력상실감](judge_symptom.md#label-perceived_loss_of_control) · [신체증상](judge_symptom.md#label-physical_symptoms) · [가족력](judge_risk.md#label-family_history)

[문헌 목록으로](#index)

<a id="ref-nimh_social"></a>

### NIMH_SOCIAL

**[Social Anxiety Disorder: What You Need to Know](https://www.nimh.nih.gov/health/publications/social-anxiety-disorder-more-than-just-shyness)**

NIMH　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Signs and symptoms; fear of evaluation and avoidance

**자료에 수록된 요약**　보조 개념 설명: 타인의 평가에 대한 두려움과 사회적 상황의 회피를 다룬다.

**해석상 한계**　모임 불참 자체는 불안 때문이라는 근거가 아니다. 사회불안의 진단 조건을 단일 발화에 강제하지 않는다.

**연결 라벨**　[사회적상황회피](judge_symptom.md#label-avoidance)

[문헌 목록으로](#index)

<a id="ref-nimh_ptsd"></a>

### NIMH_PTSD

**[Post-Traumatic Stress Disorder](https://www.nimh.nih.gov/health/publications/post-traumatic-stress-disorder-ptsd)**

NIMH　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Traumatic events; cognition and mood; risk factors

**자료에 수록된 요약**　보조 개념 설명: 위협적 사건 이후의 다양한 반응과 부정적 생각, 관련 환경 요인을 설명한다. 같은 사건 후에도 경과는 다를 수 있다.

**해석상 한계**　사건 경험이 곧 PTSD라는 뜻은 아니다. 일반 생활 스트레스, 충격 경험과 진단상 외상 범위는 구분한다.

**연결 라벨**　[트라우마 경험](judge_risk.md#label-trauma_experience) · [부정적 자아상](judge_risk.md#label-negative_self-image)

[문헌 목록으로](#index)

<a id="ref-niaaa_aud"></a>

### NIAAA_AUD

**[Alcohol Use Disorder: From Risk to Diagnosis to Recovery](https://www.niaaa.nih.gov/health-professionals-communities/core-resource-on-alcohol/alcohol-use-disorder-risk-diagnosis-recovery)**

NIAAA　·　자료 페이지 확인 기록　·　2026-10-12

**기록된 위치**　What are the symptoms of AUD?, 항목 4 및 주변 진단 설명

**자료에 수록된 요약**　보조 개념 설명: 음주 관련 통제 곤란, 시간 투입, 역할·관계 손상, 내성·금단과 해로운 결과에도 지속하는 양상을 설명한다. 알코올의 갈망을 강한 사용 욕구·충동으로 설명하며 진단 중증도는 최근 12개월 증상 수에 따른다.

**해석상 한계**　알코올 이론의 참고 자료이다. 원자료 Gold 1·2·3점 또는 이진 양성의 강도 임계값을 설명하지 않는다. 도박·게임·흡연의 갈망 강도 기준으로 자동 일반화하지 않는다.

**연결 라벨**　[조절실패](judge_symptom.md#label-loss_of_control) · [갈망](judge_symptom.md#label-craving) · [내성](judge_symptom.md#label-tolerance) · [금단](judge_symptom.md#label-withdrawal) · [자원투자](judge_symptom.md#label-resource_investment) · [자기관리(필수)](judge_symptom.md#label-daily_functioning) · [사회적문제발생](judge_symptom.md#label-social_problems) · [부정적 결과](judge_symptom.md#label-negative_consequences) · [보상 민감](judge_risk.md#label-reward_sensitivity)

[문헌 목록으로](#index)

<a id="ref-who_gambling"></a>

### WHO_GAMBLING

**[Gambling](https://www.who.int/news-room/fact-sheets/detail/gambling)**

WHO　·　자료 페이지 확인 기록　·　2026-10-12

**기록된 위치**　Signs and symptoms

**자료에 수록된 요약**　보조 개념 설명: 도박의 통제 어려움, 우선순위 증가, 손해에도 지속하는 양상과 재정·관계 피해, 접근성 및 사회적 환경을 설명한다.

**해석상 한계**　확인한 절은 도박의 통제·우선순위·해로운 결과에도 지속하는 양상을 다룬다. 이 절을 갈망의 강도 임계값에 대한 직접 근거로 사용하지 않는다. 확인한 요약의 범위를 넘어 도박 갈망 문헌 전체가 없다고 판단하지 않는다.

**연결 라벨**　[조절실패](judge_symptom.md#label-loss_of_control) · [현저성](judge_symptom.md#label-salience) · [자원투자](judge_symptom.md#label-resource_investment) · [자기관리(필수)](judge_symptom.md#label-daily_functioning) · [사회적문제발생](judge_symptom.md#label-social_problems) · [부정적 결과](judge_symptom.md#label-negative_consequences) · [사회적 규범](judge_risk.md#label-social_norms) · [중독 기회](judge_risk.md#label-opportunity)

[문헌 목록으로](#index)

<a id="ref-who_determinants"></a>

### WHO_DETERMINANTS

**[Determinants of Health](https://www.who.int/news-room/questions-and-answers/item/determinants-of-health)**

WHO　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Social support; income; access; personal behaviour and coping

**자료에 수록된 요약**　사회적 지지, 자원과 서비스 접근, 생활 조건과 행동이 건강에 관련됨을 설명한다.

**해석상 한계**　집단 수준의 관련성이 해당 내담자의 인과관계를 증명하지 않는다. 자원 부재와 개인 능력 부족은 다르다.

**연결 라벨**　[대처전략](judge_risk.md#label-coping) · [생활습관](judge_risk.md#label-lifestyle) · [사회적지지부족](judge_risk.md#label-social_support) · [자원부족](judge_risk.md#label-social_resources) · [사회적 규범](judge_risk.md#label-social_norms)

[문헌 목록으로](#index)

<a id="ref-bacp_timing_2015"></a>

### BACP_TIMING_2015

**[The contribution of private practice counselling](https://www.bacp.co.uk/media/1945/bacp-private-practice-contribution-of-private-practice-counselling.pdf)**

BACP　·　자료 페이지 확인 기록　·　2026-10-12

**기록된 위치**　PDF p.3, Choice of timing, 첫 문단

**자료에 수록된 요약**　상담의 빈도와 시점은 내담자와 상담사가 협의할 수 있다.

**해석상 한계**　영국 민간상담의 서비스 운영 안내이다. 개별 발화의 구조화 라벨, 가능 시간 답변·단순 동의의 귀속 기준 및 한국 원주석 기준을 직접 검증하지 않는다.

**연결 라벨**　[구조화](judge_intervention.md#label-structuring)

[문헌 목록으로](#index)

<a id="ref-bacp_ethics_2018"></a>

### BACP_ETHICS_2018

**[Ethical Framework for the Counselling Professions (2018)](https://www.bacp.co.uk/events-and-resources/ethics-and-standards/ethical-framework-for-the-counselling-professions/)**

BACP　·　자료 페이지 확인 기록　·　2026-10-12

**기록된 위치**　2018 Framework, Good practice 31a–e, 33, 38–40, 55b/d

**자료에 수록된 요약**　상담 조건의 합의·변경 기록, 전문적 관계 경계, 회기 기간·횟수 제한과 종료·중단 안내, 비밀보장과 정보사용 범위 안내를 다룬다.

**해석상 한계**　2018 영국 상담 윤리 문서의 확인 범위이다. 한국 데이터셋의 발화 단위 라벨 정의나 내담자 응답의 포함 기준을 직접 검증하지 않는다.

**연결 라벨**　[구조화](judge_intervention.md#label-structuring)

[문헌 목록으로](#index)

<a id="ref-kim_interview_2024"></a>

### KIM_INTERVIEW_2024

**[김환, 이장호. (2024). 상담면접의 기초: 마음을 성장시키는 대화 (2판).](https://www.hakjisa.co.kr/subpage.html?bidx=5993&page=book_book_info)**

학지사　·　서지와 목차 확인 기록　·　2026-10-16

**기록된 위치**　제5장 면담기법; 제9장 구조화; 제11장 목표 설정; 제12장 통찰과 행동 변화

**자료에 수록된 요약**　기본 상담면접 참고문헌. 인정·격려, 재진술·반영·명료화, 구조화, 상담 목표, 통찰과 행동 변화의 영역을 다룬다.

**해석상 한계**　서지·목차를 확인한 범위의 연결이다. 세부 포함·배제·문맥 조건은 연구 운영정의이며 교재 본문의 직접 인용이나 저자의 검토·승인을 뜻하지 않는다.

**연결 라벨**　[공감/지지](judge_intervention.md#label-sympathy_support) · [명료화/반영](judge_intervention.md#label-clarification_reflection) · [목표·계획 수립](judge_intervention.md#label-goal_setting) · [구조화](judge_intervention.md#label-structuring) · [인지적 변화](judge_change.md#label-cognitive_change) · [행동적 변화](judge_change.md#label-behavioral_change)

[문헌 목록으로](#index)

<a id="ref-dsm5tr_2022"></a>

### DSM5TR_2022

**[American Psychiatric Association. (2022). Diagnostic and statistical manual of mental disorders (5th ed., text rev.).](https://www.psychiatry.org/psychiatrists/practice/dsm)**

American Psychiatric Association　·　연구자가 확인한 기록　·　2026-10-16

**기록된 위치**　주요우울장애; 불안장애; 물질관련 및 중독장애

**자료에 수록된 요약**　증상 개념의 기본 기준. 구축 가이드의 DSM-5-TR 사용은 사용자 확인에 따른다. 주요우울장애의 9개 증상 기준 중 무가치감과 죄책감은 이 데이터에서 별도 라벨이다. 기존 증상별 공개 자료는 설명을 돕는 보조 근거로 사용한다.

**해석상 한계**　진단기준 전문을 전재하지 않는다. 발화의 증상 개념과 질환 진단을 구분하며, 기간·증상 수 등 진단 조건을 발화에 일괄 강제하지 않는다. 세부 개념은 제공된 요약과 기존 보조 근거의 확인 범위로 제한한다. 중독 종류별 범위를 자동 확장하지 않는다.

**연결 라벨**　[우울한 기분](judge_symptom.md#label-depressive_mood) · [무가치감](judge_symptom.md#label-worthlessness) · [죄책감](judge_symptom.md#label-guilt) · [사고력저하](judge_symptom.md#label-impaired_cognition) · [자살생각](judge_symptom.md#label-suicidal) · [흥미감소](judge_symptom.md#label-anhedonia) · [정신운동변화](judge_symptom.md#label-psychomotor_changes) · [체중/식욕변화](judge_symptom.md#label-weight_appetite) · [수면문제](judge_symptom.md#label-sleep_disturbance) · [피로감](judge_symptom.md#label-fatigue) · [불안감](judge_symptom.md#label-anxiety_mood) · [통제력상실감](judge_symptom.md#label-perceived_loss_of_control) · [불안조절곤란](judge_symptom.md#label-anxiety_control) · [집중력저하](judge_symptom.md#label-concentration) · [사회적상황회피](judge_symptom.md#label-avoidance) · [신체증상](judge_symptom.md#label-physical_symptoms) · [과민성](judge_symptom.md#label-irritability) · [조절실패](judge_symptom.md#label-loss_of_control) · [갈망](judge_symptom.md#label-craving) · [내성](judge_symptom.md#label-tolerance) · [금단](judge_symptom.md#label-withdrawal) · [현저성](judge_symptom.md#label-salience) · [자원투자](judge_symptom.md#label-resource_investment) · [자기관리(필수)](judge_symptom.md#label-daily_functioning) · [사회적문제발생](judge_symptom.md#label-social_problems) · [부정적 결과](judge_symptom.md#label-negative_consequences)

[문헌 목록으로](#index)

## 연구 방법과 자료 배경

<a id="ref-method_geval"></a>

### METHOD_GEVAL

**[G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://aclanthology.org/2023.emnlp-main.153/)**

Liu et al., EMNLP 2023　·　자료 페이지 확인 기록　·　2026-10-07

**기록된 위치**　Evaluation framework; task-specific dimensions

**자료에 수록된 요약**　평가 목적과 항목을 명시한 LLM 평가 프레임을 참고한다. 이 패키지의 네 항목은 상담 Gold 감사용 설계 제안이다.

**해석상 한계**　상담 Gold의 타당성을 검증한 논문이 아니다. 본 프로그램은 G-Eval의 확률 가중 점수나 원래 실험을 재현하지 않는다.

[문헌 목록으로](#index)

<a id="ref-aihub_counseling_guide"></a>

### AIHUB_COUNSELING_GUIDE

**[AI Hub. 심리상담 데이터 구축·활용 가이드.](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&dataSetSn=71806&topMenu=100)**

NIA / AI Hub　·　연구자가 확인한 기록　·　2026-10-16

**기록된 위치**　공식 데이터 페이지의 구축활용가이드

**자료에 수록된 요약**　구축 가이드에 상담은 CBT, 증상은 DSM-5-TR 기준으로 명시되어 있음을 사용자가 확인하였다. 데이터 구축 배경의 출처로 사용한다.

**해석상 한계**　CBT·DSM-5-TR 채택 사실과 개별 발화의 포함·배제 기준은 구분한다. 이 출처만으로 현재 연구 운영정의 전체가 원주석 기준과 같다고 간주하지 않는다.

[문헌 목록으로](#index)
