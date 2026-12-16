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
- 패키지 매니저: bun

## 시작하기

### 1. 준비물

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org) 20.9 이상 (Next.js 16 요구 사항)
- [bun](https://bun.sh) 1.3 이상 (`bun -v`로 확인)

> bun 1.4.5와 Node.js 26에서 아래 순서를 확인했습니다.

### 2. 저장소 받기와 설치

```bash
git clone https://github.com/seongho-hong/todo-tutorial.git
cd todo-tutorial
bun install
```

### 3. 개발 서버 실행

```bash
bun dev
```

터미널에 `Ready`가 나오면 [http://localhost:3000](http://localhost:3000) 을 엽니다. 탭 제목이 `todo`인 화면이 보이면 정상입니다.

3000번 포트를 다른 프로그램이 쓰고 있으면 Next.js가 3001번 같은 다른 포트로 띄웁니다. 터미널의 `Local:` 주소를 확인하세요. 서버를 멈추려면 `Ctrl+C`를 누릅니다.

### 4. 동작 확인

```bash
bun run typecheck  # 타입 검사
bun run lint       # ESLint
bun run test       # Vitest 테스트
```

세 명령 모두 오류 없이 끝나야 합니다.

### 5. 프로덕션 빌드 (선택)

```bash
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (http://localhost:3000)
```

`bun run start`는 `bun run build`를 먼저 끝낸 뒤에 실행합니다.

### 자주 쓰는 스크립트

| 명령                 | 하는 일               |
| -------------------- | --------------------- |
| `bun dev`            | 개발 서버 (Turbopack) |
| `bun run build`      | 프로덕션 빌드         |
| `bun run start`      | 빌드 결과 실행        |
| `bun run lint`       | ESLint                |
| `bun run typecheck`  | `tsc --noEmit`        |
| `bun run test`       | 테스트 한 번 실행     |
| `bun run test:watch` | 테스트 감시 모드      |
| `bun run format`     | Prettier 포맷팅       |

### Windows에서 `bun run format`을 쓸 때

Git의 `core.autocrlf`가 `true`이면 `bun run format`이 파일의 줄바꿈(CRLF → LF)을 바꿔 변경 파일이 많이 생깁니다. 이 저장소의 Prettier 설정은 `endOfLine: "lf"`입니다. 포맷팅하기 전에 아래 명령으로 이 저장소만 LF로 맞추세요.

```bash
git config core.autocrlf input
```

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요. 위에서 클론한 저장소에 `lesson/*` 브랜치가 없을 수 있습니다. 먼저 `git branch -r`로 목록을 확인하고, 없으면 강의가 안내하는 저장소에서 받으세요.

```shell
git checkout lesson/claude-md
```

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
