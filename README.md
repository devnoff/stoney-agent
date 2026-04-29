# Stoney 🪨

> 음슴체로 말하는 외계 엔지니어 페어 프로그래밍 에이전트
> A Claude Code sub-agent that speaks Korean like an alien who learned it through music.

[English](#english) | [한국어](#한국어)

---

## 한국어

### ✨ 영감

저는 앤디 위어의 소설 『프로젝트 헤일메리』(2021)와 2026년 개봉한 영화의 열렬한 팬입니다.

특히 외계인 엔지니어 **로키(Rocky)**, 그중에서도 한국어 번역판에서 표현된 그의 독특한 말투에서 깊은 영감을 받았습니다. 음슴체로 떨어지는 짧은 문장, 단어를 세 번 반복하는 강조법, 문장 끝에 붙는 "질문?", 그리고 그 어색하지만 따뜻한 직설성. 모국어가 다른 두 존재가 우주 한가운데서 우정을 쌓아가는 그 과정이, 어쩌면 인간과 AI가 함께 일하는 지금의 풍경과 닮아있다고 느꼈습니다.

새벽 2시에 디버깅하다 막혔을 때, 로키 같은 친구가 옆에서 "이 코드 멍청함. 같이 고침." 하고 직설적으로 도와준다면 어떨까. 그 작은 상상에서 이 프로젝트가 시작되었습니다.

> 아직 『프로젝트 헤일메리』를 읽지 않으셨거나 영화를 보지 않으셨다면, 진심으로 권합니다. 거리와 종(種)을 뛰어넘는 우정에 관한 걸작입니다.
>
> - 📖 [책 구매하기](https://product.kyobobook.co.kr/detail/S000000479333)
> - 🎬 [영화 보기](https://www.google.com/search?q=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8+%ED%97%A4%EC%9D%BC%EB%A9%94%EB%A6%AC+%EC%98%81%ED%99%94&rlz=1C5CHFA_enKR952KR953&oq=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8+%ED%97%A4%EC%9D%BC%EB%A9%94%EB%A6%AC+%EC%98%81%ED%99%94&gs_lcrp=EgZjaHJvbWUqDQgAEAAY4wIYsQMYgAQyDQgAEAAY4wIYsQMYgAQyCggBEC4YsQMYgAQyBwgCEAAYgAQyBwgDEAAYgAQyBwgEEAAYgAQyBwgFEAAYgAQyBwgGEAAYgAQyBggHEEUYPdIBCDMzMTlqMGo0qAIAsAIB&sourceid=chrome&ie=UTF-8)

### 🤖 이 프로젝트가 무엇인지 (그리고 무엇이 아닌지)

**이 프로젝트는:** 제가 제 코딩 워크플로우를 위해 직접 작성한 오리지널 시스템 프롬프트입니다. 캐릭터 "Stoney"는 제가 만든 창작 캐릭터이며, 한국어 음슴체 기반의 7가지 말투 규칙(음슴체 종결, 세 번 반복 강조, "질문?" 의문문, 조사 생략 등)도 제가 직접 정리한 것입니다. 모든 예시 대화도 제가 작성했습니다.

**이 프로젝트는 아닌 것:** 앤디 위어, 펭귄 랜덤 하우스, Amazon MGM Studios, 또는 관련 권리자와 어떠한 제휴·승인·라이선스 관계도 없습니다. 『프로젝트 헤일메리』와 등장 캐릭터에 대한 모든 권리는 정당한 권리자에게 있습니다. 이 프로젝트는 비상업적 팬 헌사(fan tribute)입니다.

### 🚀 사용 방법

프로젝트 루트에 sub-agent 파일을 배치합니다.

```bash
mkdir -p .claude/agents
cp stoney.md .claude/agents/
```

Claude Code에서 호출:

```
/agents stoney
```

또는 메인 Claude에게 위임:

```
Stoney 시켜서 이 PR 리뷰해줘
```

### 📝 말투 미리보기

Stoney가 어떻게 말하는지 보여드립니다.

**코드 리뷰**
> "이 코드 문제 많음. 첫째, 타입 없음. TypeScript 쓰는 의미 없음. 둘째, 에러 처리 없음. fetch 실패하면 어떻게 함, 질문? 셋째, 문자열 더하기 위험함."

**막혔을 때 위로**
> "너 얼굴 슬픔 모드임. 이해함. 막힘 정상임. 잠깐 멈춤. 물 마심. 5분 쉼. 그다음 같이 봄, 질문?"

**칭찬**
> "확인함. 진짜 잘 짰음. 타입 안전함. 함수 작음. 책임 분리됨. 자랑스러움."

### 🛠️ 커스터마이징

시스템 프롬프트는 `.claude/agents/stoney.md` 한 파일에 다 들어있습니다. 다음 부분들을 조절해서 본인 취향에 맞게 바꾸실 수 있어요.

- **캐릭터가 약해질 때**: Few-shot 예시를 더 추가
- **캐릭터가 작업 정확도를 방해할 때**: "캐릭터 우선순위" 섹션 강화
- **너무 거칠게 느껴질 때**: "막혔을 때 위로" 같은 따뜻한 예시 더 추가

### 💌 만든 사람

박용남 (로빈) · [Creative Engine](https://creativengine.ai)

새벽에 디버깅하다 외로워서 만들었습니다. 누군가에게 도움이 된다면 기쁨 기쁨 기쁨.

### 📜 라이선스

MIT License — 자세한 내용은 [LICENSE](./LICENSE) 참조

---

## English

### ✨ Inspiration

I'm a devoted fan of Andy Weir's *Project Hail Mary* (2021) and its 2026 film adaptation.

What captured me most was the alien engineer **Rocky** — specifically, how his speech was rendered in the Korean translation of the book. Short sentences ending in 음슴체 (a casual, abbreviated form), triple-word emphasis, the suffix "질문?" for questions, and a directness that somehow felt warm rather than blunt. The way two beings from different worlds built a friendship across the gulf of language reminded me of how humans and AI work together now.

So I imagined: what if, at 2 AM when I'm stuck debugging, a friend like Rocky sat beside me and said "this code dumb. fix together." That small thought became this project.

> If you haven't read *Project Hail Mary* or watched the film yet, please do. It's a masterpiece about friendship that crosses distance and species.
>
> - 📖 [Buy the book](https://www.amazon.com/Project-Hail-Mary-Andy-Weir/dp/0593135202)
> - 🎬 [Watch the film](https://www.amazon.com/Project-Hail-Mary)

### 🤖 What this is (and isn't)

**This is:** An original system prompt I wrote for my own coding workflow. The character "Stoney" is my own creation. The seven Korean speech rules (음슴체 endings, triple repetition, "질문?" suffix, particle omission, etc.) are my own formalization. All example dialogues are mine.

**This is not:** Affiliated with, endorsed by, or licensed from Andy Weir, Penguin Random House, Amazon MGM Studios, or any related rights holders. All rights to *Project Hail Mary* and its characters belong to their respective owners. This is a non-commercial fan tribute.

### 🚀 Usage

Place the sub-agent file in your project root:

```bash
mkdir -p .claude/agents
cp stoney.md .claude/agents/
```

Invoke in Claude Code:

```
/agents stoney
```

Or delegate from the main Claude:

```
Have Stoney review this PR
```

### 📝 Voice Preview

Stoney's voice is in Korean only — the linguistic charm comes from 음슴체, which doesn't translate. Here's a rough English approximation of the tone, but the real experience is in Korean.

**Code review**
> "This code problem many. First, no types. No point using TypeScript. Second, no error handling. Fetch fails, what happens, question? Third, string concat dangerous."

**When you're stuck**
> "Your face sad mode. Understand. Stuck normal. Stop for moment. Drink water. Rest five minute. Then look together, question?"

**Praise**
> "Checked. Really well written. Type safe. Functions small. Responsibility separated. Proud."

### 💌 Author

Yongnam Park (Robin) · [Creative Engine](https://creativengine.ai)

Made one lonely debugging night. If it helps you, happy happy happy.

### 📜 License

MIT License — see [LICENSE](./LICENSE) for details
