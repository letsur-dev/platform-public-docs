# 데이터 처리 위탁 현황

최종 업데이트: 2026년 12월 28일

본 현황은 주식회사 렛서(이하 “회사”)의 [개인정보 처리방침 제5조 및 제6조](https://platform.letsur.ai/privacy)에 따른 부속 고지입니다. 회사는 수탁업체 또는 위탁 내용의 변경을 지체 없이 반영하고 사용자에게 고지합니다. 개별 계약에서 정한 사전 동의 절차는 별도로 따릅니다.

**요청 데이터**는 회사가 수탁업체에 제공하는 입력 자료와 실행 옵션이며, **사용량 데이터**는 본문을 제외한 호출 건수와 토큰 수 등입니다. 입력 또는 보관을 위해 제공한 AI 산출물도 이전 항목에 포함됩니다. 개인을 식별할 수 있는 운영 정보는 개인정보로 처리합니다.

회사의 콘텐츠 이용과 개인정보 처리는 [이용약관 제13조 및 부속서 1](https://platform.letsur.ai/terms)과 [개인정보 처리방침](https://platform.letsur.ai/privacy)에 따릅니다. 보유 기간이 “위탁 계약 종료 시”인 경우에도 자료별 보유 기간과 유효한 삭제 요청이 적용됩니다.

수탁업체의 자료 보관과 삭제, 모델 학습 및 서비스 개선과 평가에는 해당 상품의 정책과 계약 조건이 적용됩니다. 회사의 저장 설정은 수탁업체의 처리 조건을 변경하지 않습니다. 회사는 법령과 계약에 따라 수탁업체를 감독하고 개인정보를 보호합니다.

---

## 인프라 및 운영

| 업체명 | 위탁 업무 | 이전 국가 | 이전 항목 | 보유 기간 |
|---|---|---|---|---|
| Amazon Web Services, Inc. | 클라우드 인프라 운영 및 이메일 발송 | 대한민국(서울). 재해 복구 및 가용성 확보를 위해 일본(도쿄) 등으로 일시 이전 가능 | 계정 정보, 회사가 보관하는 결제수단 정보, 거래 및 운영 기록, 이용 기능에 따른 사용자 자료와 AI 산출물 | 위탁 계약 종료 시 |
| Vercel, Inc. | 프론트엔드 호스팅 | 미국 | 접속 기록, 기술 정보 | 위탁 계약 종료 시 |
| Datadog | 서비스 운영 모니터링 및 장애 분석 | 미국 | 운영 정보(프롬프트 및 출력은 전송하지 않음) | 위탁 계약 종료 시 |

## 결제

| 업체명 | 위탁 업무 | 이전 국가 | 이전 항목 | 보유 기간 |
|---|---|---|---|---|
| 포트원(주) | 전자결제 대행, 빌링키 발급 | 대한민국 | 카드 정보 및 결제 처리 정보 | 위탁 계약 종료 시 |
| (주)KG이니시스 | 전자결제 처리 | 대한민국 | 결제에 필요한 카드 정보 및 승인 정보 | 위탁 계약 종료 시 |
| (주)NHN KCP | 전자결제 처리 | 대한민국 | 결제에 필요한 카드 정보 및 승인 정보 | 위탁 계약 종료 시 |

## AI 모델 제공업체

| 업체명 | 위탁 업무 | 이전 국가 | 이전 항목 | 보유 기간과 정책 |
|---|---|---|---|---|
| Anthropic PBC | AI 추론 (Claude) | [미국 등](https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers) | 요청 데이터, 사용량 데이터 | [처리 약정](https://www.anthropic.com/legal/data-processing-addendum) / [이용 정책](https://www.anthropic.com/legal/aup) |
| OpenAI OpCo, LLC | AI 추론 (GPT) | [미국](https://openai.com/policies/sub-processor-list/) | 요청 데이터, 사용량 데이터 | [처리 약정](https://openai.com/policies/data-processing-addendum/) / [이용 정책](https://openai.com/policies/usage-policies/) |
| Google LLC | AI 추론 및 이미지, 영상, 오디오 생성 | [미국 등](https://ai.google.dev/gemini-api/terms) / [Vertex AI 처리 지역](https://docs.cloud.google.com/gemini/platform/resources/data-residency) | 요청 데이터, 사용량 데이터 (Gemini API) | [Gemini 약관](https://ai.google.dev/gemini-api/terms) / [이용 정책](https://policies.google.com/terms/generative-ai/use-policy) / [Vertex AI 약정](https://cloud.google.com/terms/data-processing-addendum) |
| Amazon Web Services, Inc. | AI 추론 (Bedrock) | [미국 등](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) | 요청 데이터, 사용량 데이터 | [데이터 보호](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html) |
| Microsoft Corporation | AI 추론 (Azure OpenAI, Foundry) | [미국 등](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy) | 요청 데이터, 사용량 데이터 | [데이터 처리](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy) |
| OpenRouter, Inc. | AI 요청 중개 | [미국 등](https://openrouter.ai/docs/guides/features/sovereign-ai) | 요청 데이터, 사용량 데이터 | [데이터 수집](https://openrouter.ai/docs/guides/privacy/data-collection) |
| Vercel, Inc. (AI Gateway) | AI 요청 중개 | [미국 등](https://vercel.com/changelog/regional-inference-now-available-on-ai-gateway) | 요청 데이터, 사용량 데이터 | [AI 상품 약관](https://vercel.com/legal/ai-product-terms) |
| Tencent Cloud | AI 추론과 중개, 이미지 및 영상 생성 | [싱가포르](https://www.tencentcloud.com/document/product/1300/80632) (TokenHub) / [VOD 저장 지역](https://www.tencentcloud.com/document/product/266/9760) | 요청 데이터 | [TokenHub 정책](https://www.tencentcloud.com/document/product/1300/78953) / [VOD 정책](https://www.tencentcloud.com/document/product/301/69463) |
| BytePlus ModelArk | 이미지, 영상, 오디오 생성 및 편집 | [말레이시아](https://docs.byteplus.com/en/docs/modelark/region-availability) (AP) | 요청 데이터 | [데이터 처리 정책](https://docs.byteplus.com/zh-TW/docs/ModelArk/BytePlus_ModelArk_Data_Processing) |
| Z.AI API | AI 추론 | 싱가포르 | 요청 데이터 | [처리 약정](https://chat.z.ai/legal-agreement/privacy-policy) (하단) |
| FriendliAI | AI 추론 | 미국 | 요청 데이터 | [데이터 처리](https://friendli.ai/dpa) |
| Alibaba Cloud Model Studio | AI 추론 및 영상 생성 | [싱가포르 등](https://www.alibabacloud.com/help/en/model-studio/regions) | 요청 데이터 | [데이터 보관](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy) |
| MangoBoost | AI 추론 | [미국](https://inference.mangoboost.io/docs/operations/zero-data-retention/) | 요청 데이터 | [프롬프트 캐시 최대 48시간](https://inference.mangoboost.io/docs/operations/zero-data-retention/) |
| Upstage Co., Ltd. | AI 추론 | [글로벌 리전](https://console.upstage.ai/docs/guides/region-usage) | 요청 데이터 | [API 약관](https://www.upstage.ai/terms-of-service) |
| TypeSafe AI, Inc. | AI 추론 | [요청별 자동 배정](https://help.typesafe.ai/articles/6650083203-where-is-my-data-processed) | 요청 데이터 | [처리 약정](https://typesafe.ai/legal/data-processing) / [보관 정책](https://help.typesafe.ai/articles/5974925716) |
| fal.ai (Features & Labels, Inc.) | 미디어 생성 중개 및 파일 처리 | [미국 등](https://fal.ai/legal/privacy-policy) | 요청 데이터 | [요청 이력 기본 90일](https://fal.ai/docs/documentation/model-apis/media-expiration) (파일 별도) / [처리 약정](https://fal.ai/legal/data-processing-addendum) |
| TimeDomain Inc. (ACE Music) | 오디오 생성, 편집, 분석 및 파일 처리 | [국가 미명시](https://acemusic.ai/privacy/) | 요청 데이터 | [생성 음원 기본 7일](https://acemusic.ai/api-terms/) |
| SandAI Pte. Limited | 영상 생성 및 참조 파일 처리 | [싱가포르 등](https://vidmuse.ai/en/privacy-policy) | 요청 데이터 | [서비스 개선 및 AI 학습에 이용 가능](https://vidmuse.ai/en/privacy-policy) |

## 기타 기술 제공자

| 업체명 | 위탁 업무 | 이전 국가 | 이전 항목 | 보유 기간 |
|---|---|---|---|---|
| Slack Technologies, LLC | 고객 문의 접수 및 내부 알림 | 미국 | 이름, 회사명, 기업 유형, 부서, 직함, 이메일, 연락처, 문의 내용 및 유입 정보 | 위탁 계약 종료 시 |
