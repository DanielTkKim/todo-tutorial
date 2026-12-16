# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 준비물

- [Git](https://git-scm.com)
- [Bun](https://bun.sh) (이 저장소는 1.3.6 기준이며, 1.4.5에서도 동작을 확인했습니다)
- Node.js 20.9 이상 (Next.js 16 요구 사항)

Bun은 설치 후 `bun -v`로 확인하세요.

### 설치와 실행

```bash
git clone https://github.com/DanielTkKim/todo-tutorial.git
cd todo-tutorial
bun install
bun dev
```

개발 서버는 기본적으로 [http://localhost:3000](http://localhost:3000) 에서 열립니다. 3000번 포트가 이미 사용 중이면 3001처럼 비어 있는 다음 포트를 자동으로 쓰니, 터미널에 출력되는 `Local:` 주소를 확인하세요. 종료는 `Ctrl+C`입니다.

### 자주 쓰는 스크립트

```bash
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (먼저 build 필요, 포트 지정: bun run start -- -p 3100)
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # Vitest 1회 실행
bun run format     # Prettier 포맷팅 (파일을 직접 수정함)
```

> 여러 lockfile이 있다는 `Next.js inferred your workspace root` 경고는 git worktree 안에서 실행할 때만 나오며, 동작에는 영향이 없습니다.

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git fetch origin
git checkout lesson/claude-md
```

> 현재 원격에는 `main` 브랜치만 있습니다. 레슨 브랜치가 없다면 `git branch -r`로 목록을 확인하고, 레슨 본문이 안내하는 이름을 쓰세요.

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
