# Kyungjoon Park: personal homepage

Jon Barron 템플릿 기반의 정적 사이트입니다. 빌드 과정 없이 `index.html` 하나만 수정하면 됩니다.

## 배포 (GitHub Pages)

1. GitHub에서 `USERNAME.github.io` 이름으로 public 저장소를 만듭니다. (USERNAME = 본인 GitHub 아이디)
2. 이 폴더의 파일을 전부 올립니다.

   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
   git push -u origin main
   ```
3. 1~2분 뒤 `https://USERNAME.github.io` 에서 확인합니다.

## 올리기 전에 바꿀 것

| 파일 | 할 일 |
| --- | --- |
| `images/profile.png` | 본인 사진으로 교체 (같은 파일명으로 덮어쓰기) |
| `images/prompt_search.png`, `popgen.png`, `cope.png` | 각 논문 teaser figure로 교체 |
| `images/berkeley.png` | UC Berkeley 공식 로고로 교체 (지금은 임시 이미지) |
| `assets/Kyungjoon_Park_CV.pdf` | 전화번호가 들어 있습니다. 공개 전에 번호를 뺀 버전으로 교체 권장 |
| `index.html` 상단 링크 | 주석 처리된 GitHub / LinkedIn / Google Scholar 링크에 본인 주소를 넣고 주석 해제 |

## 수정 방법

- 논문 추가: `index.html`의 Publications 표에서 `<tr>...</tr>` 블록 하나를 복사해 맨 위에 붙이고 내용 수정
- 경력, 수상 추가: 해당 섹션의 `<tr>...</tr>` 블록 복사 후 수정
- 색상, 글꼴: `style.css`

## Credit

Design and source code from [Jon Barron's website](https://jonbarron.info).
