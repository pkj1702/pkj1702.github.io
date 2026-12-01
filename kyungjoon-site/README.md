# Kyungjoon Park: personal homepage

Jon Barron 템플릿 기반의 정적 사이트입니다. 빌드 과정 없이 `index.html` 하나만 수정하면 됩니다.

## 배포 (GitHub Pages)

현재 저장소는 `pkj1702/pkj1702.github.io`를 대상으로 설정되어 있습니다.
사이트 원본은 `kyungjoon-site/`에 두고, 저장소 루트의
`.github/workflows/deploy-pages.yml`이 이 폴더를 웹사이트 루트로 배포합니다.

1. GitHub에서 `pkj1702.github.io` 이름으로 public 저장소를 만듭니다.
2. 저장소의 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 설정합니다.
3. 저장소 루트(`kyungjoon-park-site/`)에서 변경 사항을 커밋하고 올립니다.

   ```bash
   git add .
   git commit -m "Configure GitHub Pages deployment"
   git push -u origin main
   ```
4. **Actions**에서 배포 성공을 확인한 뒤 `https://pkj1702.github.io`에서 확인합니다.
   이후 `main` 브랜치에 푸시하면 자동으로 다시 배포됩니다.

공식 안내: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## 올리기 전에 바꿀 것

| 파일 | 할 일 |
| --- | --- |
| `images/profile.jpg` | 현재 프로필 사진. 변경할 때 같은 파일명으로 덮어쓰기 |
| `images/prompt_search.png`, `popgen.png`, `cope.png` | 각 논문 teaser figure로 교체 |
| `images/berkeley.png` | 현재 UC Berkeley 로고. 변경할 때 같은 파일명으로 덮어쓰기 |
| `assets/Kyungjoon_Park_CV.pdf` | 전화번호가 들어 있습니다. 공개 전에 번호를 뺀 버전으로 교체 권장 |
| `index.html` 상단 링크 | 주석 처리된 GitHub / LinkedIn / Google Scholar 링크에 본인 주소를 넣고 주석 해제 |

## 수정 방법

- 논문 추가: `index.html`의 Publications 표에서 `<tr>...</tr>` 블록 하나를 복사해 맨 위에 붙이고 내용 수정
- 경력, 수상 추가: 해당 섹션의 `<tr>...</tr>` 블록 복사 후 수정
- 색상, 글꼴: `style.css`

## Credit

Design and source code from [Jon Barron's website](https://jonbarron.info).
