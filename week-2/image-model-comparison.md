# fal 이미지 모델 비교 테스트

가성비 좋은 fal 이미지 모델 3개로 같은 프롬프트를 돌려 비교하고, 그중 한 장을 편집 모델로 고쳐 본 기록 (2026-12-02)

## 한눈에 보기

| 테스트 | 추천 | 이유 |
|---|---|---|
| 1. 스테이크 덮밥 썸네일 | **Seedream 5.5** | 고기·마늘칩·양파가 가장 실제 사진 같음 |
| 2. 식혜·김밥·김치 | **Muse Image** | 세 음식이 고르게 잘 나오고 약 13.3원($0.01)으로 저렴함 |
| 3. 김치 → 백김치 편집 | **GPT Image 2.5 Flare** | 편집 점수가 높고 마스크를 쓸 수 있음 (이 모델만 실행) |

- 한 모델이 항상 이기지는 않았다. Seedream 5.5는 덮밥에서 1순위였지만 식혜에서는 잣을 잘못 그렸다.
- 비용은 이미지 7장에 **약 159원** ($0.12, fal 단가로 계산한 추정, 실제 청구액은 확인하지 않음).
- 원화는 **1달러 = 1,327원** (2026-12-02 환율)으로 환산했다. fal 청구는 달러 기준이고, 카드 수수료와 세금은 빠져 있다.

## 사용한 모델

| 모델 | fal endpoint | 단가/장 (원화) | 단가/장 (달러) | Nano Banana 대비 | Arena 이미지 생성 점수 (순위) |
|---|---|---|---|---|---|
| GPT Image 2.5 Flare (`quality: medium`) | `openai/gpt-image-2.5/flare/text-to-image` | **약 12.6원** | 약 $0.0095 (1920×1072) | 약 24% | 1,397 (3위) |
| Seedream 5.5 (1.5K) | `bytedance/seedream/v5.5/text-to-image` | **약 39.8원** | $0.03 | 약 75% | 1,296 (11위) |
| Muse Image | `meta/muse-image/text-to-image` | **약 13.3원** | $0.01 | 약 25% | 1,265 (14위) |
| 참고: Nano Banana (1주차에 사용) | `fal-ai/nano-banana` | **약 52.8원** | $0.0398 | 기준 | 확인 못 함 |

- Arena 점수는 2026-11-29 기준 일반 이미지 투표 순위로, 음식 사진 순위가 아니다.
- Arena에 적힌 Flare 가격은 약 53.1원($0.04)으로 high 단가에 가까워, medium은 이 점수보다 낮을 수 있다.
- Flare는 기본 품질이 `high`(약 51.8원, $0.039)라서 `medium`을 직접 지정해야 한다.
- Seedream은 기본 크기가 2K(약 69.7원, $0.0525)라서 1.5K 크기를 직접 지정해야 한다.

## 테스트 1. 스테이크 덮밥 썸네일

**기존 썸네일 (Nano Banana, 1344×768)**

![Nano Banana로 만든 기존 덮밥 썸네일](../week-1/class/images/garlic-butter-steak-bowl.jpg)

| GPT Image 2.5 Flare | Seedream 5.5 (추천) | Muse Image |
|---|---|---|
| ![GPT Image 2.5 Flare 덮밥](../week-1/class/images/thumbnails/gpt-image-2.5-flare.jpg) | ![Seedream 5.5 덮밥](../week-1/class/images/thumbnails/seedream-5.5.jpg) | ![Muse Image 덮밥](../week-1/class/images/thumbnails/muse-image.jpg) |

| | GPT Image 2.5 Flare | Seedream 5.5 | Muse Image |
|---|---|---|---|
| **좋은 점** | 고기 굽기와 윤기가 가장 진하고 먹음직스러움 | 고기·마늘칩·양파가 가장 실제 사진 같음 | 그릇 전체가 보이고 부채꼴 배치가 또렷함 |
| **아쉬운 점** | 그릇 위쪽이 살짝 잘림, 쪽파 모양이 부자연스러움 | 그릇 아래쪽이 살짝 잘림, 요청하지 않은 샐러드 접시와 천이 들어감 | 고기가 조금 두껍고 양파가 노른자 주위에 몰림 |
| **크기** | 1920×1072 | 1920×1080 | 2048×1152 |
| **생성 요청 시간** | 12.9초 | 19.1초 | 13.7초 |

<details>
<summary>프롬프트 보기</summary>

```text
Photorealistic food photography, recipe thumbnail, 16:9 landscape. A Japanese-style garlic butter steak rice bowl (steak donburi) in a wide rustic beige ceramic bowl on a dark wooden table. Medium-rare beef steak slices, 1 cm thick, browned crust and pink center, fanned out in a circle over steamed white rice with soy-glazed sauteed onions. One glossy raw egg yolk in the center. Thin golden-brown garlic chips, chopped green scallions and sesame seeds on top, a small dab of wasabi on the side of the rim, glossy soy butter sauce. Wooden chopsticks beside the bowl. Three-quarter high angle, warm soft side light, shallow depth of field, appetizing. No text, no logo, no hands.
```

</details>

## 테스트 2. 식혜·김밥·김치

| GPT Image 2.5 Flare | Seedream 5.5 | Muse Image (추천) |
|---|---|---|
| ![GPT Image 2.5 Flare 한식](../week-1/class/images/korean-table/gpt-image-2.5-flare.jpg) | ![Seedream 5.5 한식](../week-1/class/images/korean-table/seedream-5.5.jpg) | ![Muse Image 한식](../week-1/class/images/korean-table/muse-image.jpg) |

| | GPT Image 2.5 Flare | Seedream 5.5 | Muse Image |
|---|---|---|---|
| **식혜** | 맑은 국물에 밥알과 잣, 가장 식혜다움 | 잣 대신 솔방울 같은 것이 올라가고 죽처럼 보임 | 잣은 정확하지만 조금 걸쭉함 |
| **김밥** | 재료가 또렷함, 밥알이 구슬처럼 보임 | 자연스럽지만 일부는 속이 흐트러짐 | 단면이 선명함, 끝 조각 하나는 속이 튀어나옴 |
| **김치** | 네모나게 썰려 무김치처럼 보임 | 가장 실제 배추김치 같음 | 양념과 색은 좋지만 줄기가 네모남 |
| **구도** | 잘 나뉘어 보임, 김치 그릇 아래가 살짝 잘림 | 김밥 접시 왼쪽이 살짝 잘림, 항아리·천이 추가됨 | 꽉 차게 배치됨, 접시 아래가 살짝 잘리고 천이 추가됨 |
| **크기** | 1920×1072 | 1920×1080 | 2048×1152 |
| **생성 요청 시간** | 13.2초 | 15.5초 | 13.0초 |

<details>
<summary>프롬프트 보기</summary>

```text
Photorealistic food photography, 16:9 landscape. Three Korean foods together on one wooden table: (1) sikhye, a traditional Korean sweet rice drink, pale cloudy beige liquid with soft rice grains floating and a few pine nuts on top, served cold in a clear glass bowl; (2) gimbap, sliced seaweed rice rolls on a ceramic plate, cross-sections showing yellow pickled radish, egg, carrot, spinach, and ham; (3) napa cabbage kimchi, red chili-seasoned, cut into bite-size pieces in a small white bowl. All three dishes fully visible in frame. Three-quarter high angle, soft natural window light, appetizing. No text, no logo, no hands.
```

</details>

## 테스트 3. 김치를 백김치로 편집

테스트 2의 Muse Image 사진에서 김치 영역만 마스크로 지정해 편집했다.

| 편집 전 (Muse Image) | 편집 후 (GPT Image 2.5 Flare) |
|---|---|
| ![편집 전 빨간 김치](../week-1/class/images/korean-table/muse-image.jpg) | ![편집 후 백김치](../week-1/class/images/korean-table/muse-image-baek-kimchi.jpg) |

### 편집 모델 후보

| 모델 | fal endpoint | 예상 가격/장 (원화) | 예상 가격/장 (달러) | Arena 편집 점수 (순위) | 마스크 항목 |
|---|---|---|---|---|---|
| **GPT Image 2.5 Flare** (사용) | `openai/gpt-image-2.5/flare/edit` | **약 26.5원** | medium 약 $0.02 (추정) | 1,484 (2위) | 있음 (`mask_url`) |
| Muse Image | `meta/muse-image/edit` | **약 13.3원** | $0.01 | 1,400 (13위) | 없음 |
| Seedream 5.5 | `bytedance/seedream/v5.5/edit` | **약 55.7원** | 1.5K $0.042 | 1,415 (11위) | 없음 |
| Nano Banana 2.1 | `google/nano-banana-2.1/edit` | **약 55.7원** | 1K 약 $0.042 (추정) | 1,417 (10위) | 없음 |

### 결과

- **백김치:** 빨간 김치가 남지 않았고, 하얀 배추·맑은 국물·실고추·쪽파·무채가 들어갔다.
- **나머지:** 김밥·식혜·접시·천의 위치와 모양이 거의 그대로다.
- **마스크의 한계:** 마스크 밖도 픽셀까지 같지는 않았다. 원본과 평균 차이는 마스크 밖 약 6.7, 마스크 안 약 71 (0~255 기준).
- **아쉬운 점:** 대추 고명이 밤이나 표고버섯처럼 보이고, 잣이 크고 둥글며, 배추가 한입 크기보다 덩어리에 가깝다.

<details>
<summary>프롬프트 보기</summary>

```text
Edit only the bowl of kimchi: replace the red kimchi with baek-kimchi, Korean white napa cabbage kimchi made without any chili powder. Pale white and light yellow-green layered napa cabbage leaves cut into bite-size pieces, in a little clear light brine, with thin slices of Korean radish and pear, jujube slivers, a few pine nuts, chopped scallion and just a few fine red chili threads as garnish. No red sauce, no red broth, no chili flakes anywhere in the bowl. Keep the same white bowl, and keep the sikhye, gimbap, plate, cloth, table, lighting, focus and composition exactly the same.
```

</details>

## 테스트 방식과 한계

- 테스트 1·2는 세 모델에 같은 프롬프트를 쓰고 모델마다 한 장만 만들었다. 다시 만들면 결과가 달라질 수 있다.
- 평가는 Claude가 이미지를 눈으로 보고 정리한 것이다.
- 생성 요청 시간은 요청을 보내고 응답을 받을 때까지 한 번 잰 값이다.

## 출처

- 순위: [Arena 이미지 생성](https://arena.ai/leaderboard/image/text-to-image) · [Arena 이미지 편집](https://arena.ai/leaderboard/image/image-edit)
- 생성 단가: [GPT Image 2.5 Flare](https://fal.ai/models/openai/gpt-image-2.5/flare/text-to-image) · [Seedream 5.5](https://fal.ai/models/bytedance/seedream/v5.5/text-to-image) · [Muse Image](https://fal.ai/models/meta/muse-image/text-to-image) · [Nano Banana](https://fal.ai/models/fal-ai/nano-banana)
- 환율: [open.er-api.com](https://open.er-api.com/v6/latest/USD) (2026-12-02, 1,327.18원을 반올림)
- 편집 단가: [GPT Image 2.5 Flare Edit](https://fal.ai/models/openai/gpt-image-2.5/flare/edit) · [Seedream 5.5 Edit](https://fal.ai/models/bytedance/seedream/v5.5/edit) · [Muse Image Edit](https://fal.ai/models/meta/muse-image/edit) · [Nano Banana 2.1 Edit](https://fal.ai/models/google/nano-banana-2.1/edit)
