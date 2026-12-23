# 디자인 자료

SkinLog의 디자인 원본, 미리보기, 디자인 시스템을 관리합니다.

## 디렉터리 구조

```text
design/
├── source/
│   └── skinlog.penpot
├── previews/
│   └── skinlog-screens-v1.pdf
├── design-system.md
└── README.md
```

## 파일 관리 원칙

- `source/`: Penpot에서 내보낸 원본 파일을 보관합니다. Penpot에서 수정한 최신본을 기준으로 관리합니다.
- `previews/`: 개발·리뷰·포트폴리오 확인을 위한 PDF 및 화면별 PNG/SVG를 보관합니다.
- `design-system.md`: 색상, 타이포그래피, 레이아웃, 공통 UI 규칙을 기록합니다.

## 버전 관리

- 디자인 변경 시 원본 파일과 미리보기를 같은 변경 단위로 갱신합니다.
- 커밋 메시지에는 변경한 화면과 목적을 구체적으로 작성합니다.
- Penpot MCP를 통한 변경 확인 및 GitHub 반영 자동화는 지원 도구의 파일 내보내기·업로드 가능 여부를 확인한 뒤 구성합니다.
- MCP가 파일 바이너리 내보내기를 지원하지 않는 경우에는 Penpot에서 내보낸 파일을 Git으로 커밋하는 별도 절차를 사용합니다.

## 현재 기준

- 디자인 기준 버전: v1.0
- 원본 파일: `source/skinlog.penpot`
- 초기 미리보기: `previews/skinlog-screens-v1.pdf`
- 디자인 규칙: [design-system.md](./design-system.md)

> 위 원본 및 PDF 경로는 초기 디자인 파일을 GitHub에 추가한 후 유효해집니다.
