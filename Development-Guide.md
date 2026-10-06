# Development Guide

## 브랜치 전략

기본 브랜치는 `main`입니다.

기능 개발은 Feature 브랜치에서 진행합니다.

```text
feature/작업-이름
```

예:

```text
feature/improve-dashboard
```

## 커밋 메시지 규칙

Conventional Commits 형식을 사용합니다.

```text
type: description
```

사용 가능한 type:

- `feat`: 새 기능
- `fix`: 버그 수정
- `docs`: 문서 수정
- `test`: 테스트 추가
- `ci`: CI/CD 수정
- `refactor`: 코드 구조 개선
- `chore`: 기타 관리 작업

예:

```text
docs: update development guide
```

## Pull Request 절차

1. Feature 브랜치를 생성합니다.
2. 작업 내용을 커밋합니다.
3. GitHub에 브랜치를 Push합니다.
4. `main`을 대상으로 Pull Request를 생성합니다.
5. 변경 내용과 테스트 결과를 작성합니다.
6. 리뷰 피드백을 반영합니다.
7. 확인 후 `main`에 병합합니다.

## 테스트

Python 코드 변경 후 다음 명령을 실행합니다.

```bash
python -m unittest discover -s tests -v
```

문법 검사는 다음 명령을 사용합니다.

```bash
python -m py_compile metrics.py
```

## 관련 문서

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)