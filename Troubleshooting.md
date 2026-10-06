# Troubleshooting

## GitHub Actions가 실패하는 경우

Actions에서 실패한 workflow를 열고 빨간색으로 표시된 단계를 확인합니다.

확인할 항목:

- 오류 메시지
- 실패한 명령
- 사용된 파일 경로
- 권한 설정
- 아티팩트 생성 여부

## GitHub Pages 배포가 실패하는 경우

`No artifacts named "github-pages" were found` 오류가 발생하면 Pages 전용 아티팩트가 업로드되었는지 확인합니다.

```yaml
uses: actions/upload-pages-artifact@v3
```

일반 아티팩트 업로드 액션과 Pages 아티팩트 업로드 액션은 서로 다릅니다.

## GitHub API 권한 오류

`401`, `403`, `404` 오류가 발생하면 다음을 확인합니다.

- `GITHUB_TOKEN`이 설정되어 있는지
- workflow 권한에 `contents: read`가 있는지
- `deployments: read` 권한이 있는지
- `issues: read` 권한이 있는지
- 저장소 이름과 API 경로가 올바른지

## 대시보드 값이 null인 경우

필요한 데이터가 없으면 지표가 `null`로 표시될 수 있습니다.

예:

- 배포 기록이 없는 경우
- 장애 이슈가 없는 경우
- 유효한 시작·종료 시간이 없는 경우

이 경우 `metrics.json`의 계산 불가 사유를 확인합니다.

## 배포 후 결과가 갱신되지 않는 경우

1. Actions에서 최신 workflow 실행을 확인합니다.
2. workflow가 성공했는지 확인합니다.
3. 최신 아티팩트를 다운로드합니다.
4. 브라우저에서 새로고침합니다.
5. 필요하면 브라우저 캐시를 비웁니다.

## 관련 문서

- [Getting Started](Getting-Started)
- [Development Guide](Development-Guide)