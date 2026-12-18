# LogScanner

여러 로그 파일에서 정규식에 맞는 줄을 찾아 터미널에 표시합니다. Go 워커가 파일을 나눠 읽으며, 실행 중 새로 추가되는 줄도 확인할 수 있습니다.

## 빌드와 실행

```sh
git clone https://github.com/qqqqdh/LogScanner.git
cd LogScanner
go build -o logscanner ./cmd/logscanner
./logscanner -path="./logs/*.log" -keyword="ERROR"
```

예시의 `./logs/*.log`를 실제 로그 경로로 바꾸세요. 경로를 따옴표로 감싸면 프로그램이 파일 패턴을 직접 처리합니다.

## 검색 옵션

| 옵션 | 기본값 | 역할 |
| --- | --- | --- |
| `-path` | `./logs/*.log` | 읽을 로그 파일 패턴 |
| `-keyword` | `ERROR` | 검색어 또는 정규식 |
| `-concurrent` | CPU 코어 수 | 동시에 처리할 워커 수 |
| `-tail` | 20 | 화면에 유지할 최근 결과 수 |

```sh
./logscanner -path="./logs/*.log" -keyword="WARN|CRITICAL" -concurrent=10
./logscanner -path="./logs/*.log" -keyword="FATAL" -tail=50
```

## 화면 조작

| 키 | 동작 |
| --- | --- |
| Tab | 로그와 파일 목록 사이에서 포커스 이동 |
| ← / → | 페이지 이동 |
| ↑ / ↓ | 현재 페이지에서 행 선택 |
| F | 새 결과가 나타나면 마지막 페이지로 이동 |
| p | 일시정지 또는 재개 |
| q | 종료 |

## 실행 화면

![ERROR 검색 결과](image.png)

<details>
<summary>워커 수와 최근 결과 수를 바꾼 예시</summary>

![경고와 심각한 오류 검색](image-1.png)

![최근 결과 50줄 표시](image-2.png)

</details>
